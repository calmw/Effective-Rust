# HTTP 健康检查器

用 Clap 接收参数，用 Reqwest 发送请求，用 Tokio 驱动异步任务。第一版检查一个 URL，第二版读取批量目标，第三版限制同时运行的检查数。下面的本地集成测试覆盖正常响应、非 2xx、超时和并发上限。

## 第一阶段：检查一个 URL

创建项目后，将下面的依赖加入 `Cargo.toml`。示例使用 Rustls 支持 HTTPS。

```bash
cargo new http-health
cd http-health
```

```toml
[dependencies]
clap = { version = "4", features = ["derive"] }
reqwest = { version = "0.12", default-features = false, features = ["rustls-tls"] }
tokio = { version = "1", features = ["macros", "rt", "time", "net", "io-util"] }
```

先将下面的代码放入 `src/main.rs`，用 `cargo run -- http://127.0.0.1:8080/` 检查你自己的本地服务。稍后的测试会启动独立服务，无需提前启动该端口。

```rust,ignore
use clap::Parser;
use reqwest::{redirect::Policy, Client, Url};
use std::{num::NonZeroU64, process::ExitCode, time::{Duration, Instant}};

#[derive(Parser)]
struct Args {
    url: Url,
    #[arg(long, default_value = "2000")]
    timeout_ms: NonZeroU64,
}

#[tokio::main(flavor = "current_thread")]
async fn main() -> Result<ExitCode, reqwest::Error> {
    let args = Args::parse();
    let client = Client::builder()
        .timeout(Duration::from_millis(args.timeout_ms.get()))
        .redirect(Policy::none())
        .build()?;
    let started = Instant::now();
    match client.get(args.url).send().await {
        Ok(response) => {
            let status = response.status();
            println!("HTTP {}，耗时 {} ms", status.as_u16(), started.elapsed().as_millis());
            Ok(if status.is_success() { ExitCode::SUCCESS } else { ExitCode::FAILURE })
        }
        Err(error) => {
            let category = if error.is_timeout() { "超时" } else { "请求失败" };
            eprintln!("{category}");
            Ok(ExitCode::FAILURE)
        }
    }
}
```

一次检查发出一个 GET，以响应状态行和头部到达为完成点。这里将 2xx 视为健康，3xx 保留原状态，避免重定向后把另一个站点的 200 当作原地址健康。网络错误与 HTTP 503 是两个结果，后者表示已经收到了服务端响应。耗时也只覆盖等到响应头的过程。

## 第二、三阶段：先批量输入，再限制并发

最终版保留单个位置参数，同时增加 `--file`，两种输入互斥。文件每行一个 URL，支持空行和整行 `#` 注释，请求开始前会验证所有目标。可以先用 `--concurrency 1` 验证各行的结果，再提高并发数观察差异。

用下面的完整代码替换 `src/main.rs`：

```rust,ignore
use clap::Parser;
use reqwest::{redirect::Policy, Client, Url};
use std::{
    error::Error, fs, io,
    num::{NonZeroU64, NonZeroUsize},
    path::PathBuf,
    process::ExitCode,
    time::{Duration, Instant},
};
use tokio::task::JoinSet;

#[derive(Parser)]
struct Args {
    #[arg(required_unless_present = "file", conflicts_with = "file")]
    url: Option<String>,
    #[arg(long, value_name = "路径")]
    file: Option<PathBuf>,
    #[arg(long, default_value = "2000")]
    timeout_ms: NonZeroU64,
    #[arg(long, default_value = "4")]
    concurrency: NonZeroUsize,
}

fn parse_target(raw: &str) -> Result<Url, String> {
    let url = Url::parse(raw).map_err(|error| format!("无效 URL：{error}"))?;
    if !matches!(url.scheme(), "http" | "https") {
        return Err("URL 必须使用 http 或 https".to_owned());
    }
    Ok(url)
}

fn load_targets(args: &Args) -> io::Result<Vec<Url>> {
    let invalid = |message: String| io::Error::new(io::ErrorKind::InvalidInput, message);
    if let Some(path) = &args.file {
        let text = fs::read_to_string(path)?;
        let mut urls = Vec::new();
        for (index, line) in text.lines().enumerate() {
            let line = line.trim();
            if line.is_empty() || line.starts_with('#') {
                continue;
            }
            let url = parse_target(line).map_err(|error| invalid(format!(
                "{} 第 {} 行：{error}", path.display(), index + 1
            )))?;
            urls.push(url);
        }
        if urls.is_empty() {
            return Err(invalid("目标文件没有 URL".to_owned()));
        }
        return Ok(urls);
    }
    let raw = args.url.as_deref().ok_or_else(|| invalid("请指定 URL".to_owned()))?;
    Ok(vec![parse_target(raw).map_err(invalid)?])
}

#[derive(Debug)]
enum Outcome {
    Http(reqwest::StatusCode),
    Timeout,
    RequestFailed,
}

async fn check(client: Client, url: Url) -> (Url, Outcome, u128) {
    let started = Instant::now();
    let outcome = match client.get(url.clone()).send().await {
        Ok(response) => Outcome::Http(response.status()),
        Err(error) if error.is_timeout() => Outcome::Timeout,
        Err(_) => Outcome::RequestFailed,
    };
    (url, outcome, started.elapsed().as_millis())
}

async fn run(args: Args) -> Result<ExitCode, Box<dyn Error>> {
    // 在启动请求前读取配置文件。
    let mut targets = load_targets(&args)?.into_iter().enumerate();
    let client = Client::builder()
        .timeout(Duration::from_millis(args.timeout_ms.get()))
        .redirect(Policy::none())
        .build()?;
    let mut tasks = JoinSet::new();
    let mut results = Vec::new();
    loop {
        while tasks.len() < args.concurrency.get() {
            let Some((index, url)) = targets.next() else { break };
            let client = client.clone();
            tasks.spawn(async move { (index, check(client, url).await) });
        }
        match tasks.join_next().await {
            Some(result) => results.push(result?),
            None => break,
        }
    }

    results.sort_unstable_by_key(|(index, _)| *index);
    let mut healthy = true;
    for (_, (url, outcome, elapsed)) in results {
        let label = match outcome {
            Outcome::Http(status) => {
                healthy &= status.is_success();
                format!("HTTP {}", status.as_u16())
            }
            Outcome::Timeout => { healthy = false; "TIMEOUT".to_owned() }
            Outcome::RequestFailed => { healthy = false; "REQUEST_ERROR".to_owned() }
        };
        // 输出目标地址时隐藏查询参数和用户信息。
        let mut display_url = url;
        let _ = display_url.set_username("");
        let _ = display_url.set_password(None);
        display_url.set_query(None);
        display_url.set_fragment(None);
        println!("{display_url} {label} {elapsed}ms");
    }
    Ok(if healthy { ExitCode::SUCCESS } else { ExitCode::FAILURE })
}

#[tokio::main(flavor = "current_thread")]
async fn main() -> ExitCode {
    match run(Args::parse()).await {
        Ok(code) => code,
        Err(error) => {
            eprintln!("{error}");
            ExitCode::FAILURE
        }
    }
}
```

同一个 `Client` 的克隆共享内部资源。循环最多填满 `concurrency` 个任务，每取回一个结果再补位。请求超时从开始检查该地址起计算，排队时间不在其中。用输入下标恢复输出顺序。`JoinSet` 按完成顺序取回任务结果。参见 [Tokio JoinSet 文档](https://docs.rs/tokio/latest/tokio/task/struct.JoinSet.html)。

```bash
cargo run -- http://127.0.0.1:8080/ --timeout-ms 500
cargo run -- --file targets.txt --timeout-ms 1000 --concurrency 1
cargo run -- --file targets.txt --timeout-ms 1000 --concurrency 4
```

退出码 `0` 表示全部健康，`1` 表示检查失败或运行错误，Clap 参数解析错误使用其默认退出状态。

## 第四阶段：用本地服务写集成测试

将以下代码保存为 `tests/cli.rs`，运行 `cargo test`。服务只绑定回环地址，端口由系统分配。测试用通道确认两个请求确实同时进入服务，再检查第三个连接仍在等待并发名额。请求超时由一个始终不发送响应的连接触发。

```rust,ignore
use std::{
    fs,
    process::{Command, Output},
    time::Duration,
};
use tokio::{
    io::{AsyncReadExt, AsyncWriteExt},
    net::{TcpListener, TcpStream},
    sync::mpsc,
    time::timeout,
};

async fn run(args: Vec<String>) -> Output {
    tokio::task::spawn_blocking(move || {
        Command::new(env!("CARGO_BIN_EXE_http-health"))
            .env("NO_PROXY", "*")
            .args(args)
            .output()
            .unwrap()
    }).await.unwrap()
}

async fn read_headers(socket: &mut TcpStream) {
    let mut bytes = Vec::new();
    while !bytes.ends_with(b"\r\n\r\n") {
        bytes.push(socket.read_u8().await.unwrap());
    }
}

async fn reply(socket: &mut TcpStream, status: &str) {
    let response = format!(
        "HTTP/1.1 {status}\r\nContent-Length: 0\r\nConnection: close\r\n\r\n"
    );
    socket.write_all(response.as_bytes()).await.unwrap();
}

#[tokio::test]
async fn reports_success_failure_and_timeout() {
    for (status, expected, exit) in [
        (Some("200 OK"), "HTTP 200", 0),
        (Some("503 Service Unavailable"), "HTTP 503", 1),
        (None, "TIMEOUT", 1),
    ] {
        let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
        let url = format!("http://{}/", listener.local_addr().unwrap());
        let server = tokio::spawn(async move {
            let (mut socket, _) = listener.accept().await.unwrap();
            read_headers(&mut socket).await;
            if let Some(status) = status {
                reply(&mut socket, status).await;
            } else {
                std::future::pending::<()>().await;
            }
        });
        let output = run(vec![url, "--timeout-ms".into(), "500".into()]).await;
        server.abort();
        assert_eq!(output.status.code(), Some(exit));
        assert!(String::from_utf8(output.stdout).unwrap().contains(expected));
    }
}

#[tokio::test]
async fn bounds_concurrency_and_preserves_order() {
    let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
    let base = format!("http://{}", listener.local_addr().unwrap());
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("targets.txt");
    fs::write(&file, format!("# 本地测试\n{base}/a\n\n{base}/b\n{base}/c\n")).unwrap();

    let (tx, mut rx) = mpsc::channel(3);
    let acceptor = tokio::spawn(async move {
        for _ in 0..3 {
            let (mut socket, _) = listener.accept().await.unwrap();
            read_headers(&mut socket).await;
            tx.send(socket).await.unwrap();
        }
    });
    let child = tokio::spawn(run(vec![
        "--file".into(), file.to_str().unwrap().into(),
        "--concurrency".into(), "2".into(),
        "--timeout-ms".into(), "5000".into(),
    ]));
    let mut first = timeout(Duration::from_secs(3), rx.recv()).await.unwrap().unwrap();
    let mut second = timeout(Duration::from_secs(3), rx.recv()).await.unwrap().unwrap();
    assert!(timeout(Duration::from_millis(100), rx.recv()).await.is_err());
    reply(&mut second, "200 OK").await;
    let mut third = timeout(Duration::from_secs(3), rx.recv()).await.unwrap().unwrap();
    reply(&mut third, "200 OK").await;
    reply(&mut first, "200 OK").await;
    acceptor.await.unwrap();

    let output = child.await.unwrap();
    assert!(output.status.success());
    let text = String::from_utf8(output.stdout).unwrap();
    let lines: Vec<_> = text.lines().collect();
    assert_eq!(lines.len(), 3);
    for (line, suffix) in lines.into_iter().zip(["a", "b", "c"]) {
        assert!(line.starts_with(&format!("{base}/{suffix} HTTP 200 ")));
    }
}
```

测试代码需要临时文件依赖：

```bash
cargo add --dev tempfile@3
cargo test
```

## 常见错误

- 在循环里直接 `check(...).await`，实际会逐个完成。按本教程的方式先填满有限的任务槽，再等待一个结果补位。
- 为每个 URL 创建新客户端。复用客户端才能共享连接池等资源。
- 只检查 `send().await.is_ok()`。503 也能成功收到响应，需要另查状态码。
- 用整个批次的超时当成每个请求的超时。本文每次检查单独计时，整个批次可耗时更久。
- 断言请求总耗时精确到毫秒。测试用受控响应和消息交接验证并发和行为，计时只给等待设宽限。

## 练习

1. 给本地测试服务增加 302 响应，验证输出保留 302 且进程返回 1。
2. 增加 `--expected-status`，让某些检查只接受指定状态码，并测试自定义规则。
3. 给输出增加一个区分排队时间与请求耗时的字段。用 `--concurrency 1` 观察后续请求的排队时间。
