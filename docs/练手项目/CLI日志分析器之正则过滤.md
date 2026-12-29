# CLI 日志分析器续篇：用 regex 按行过滤（3/5）

沿用[多线程日志分析器](CLI日志分析器多线程续篇.md)的 `log-analyzer` 项目。新增可选的 `--pattern <正则>`。每行先匹配正则，再按首字段统计 `INFO`、`WARN`、`ERROR` 或 `INVALID`，空行照旧跳过。没传正则时统计所有非空行。合法正则没有匹配时返回成功，标准输出为空。

## 第一步：先练习编译和匹配

在项目目录添加依赖：

```bash
cargo add regex@1
cargo add clap@4 --features derive
```

将下例保存为 `examples/match_line.rs`，执行 `cargo run --example match_line`。

```rust,ignore
use regex::Regex;

fn main() -> Result<(), regex::Error> {
    let pattern = Regex::new(r"^ERROR\s")?;
    let lines = ["INFO mentions ERROR", "ERROR request failed", "ERRORS typo"];
    let matched: Vec<_> = lines.into_iter().filter(|line| pattern.is_match(line)).collect();
    assert_eq!(matched, ["ERROR request failed"]);
    Ok(())
}
```

`Regex::new` 检查语法并编译匹配器，放在循环外只做一次。`is_match` 只回答当前行能否匹配。需要限制行首时加 `^`，限制行尾时加 `$`，否则表达式可以匹配行中的子串。参见 [regex 性能指南](https://docs.rs/regex/latest/regex/#avoid-re-compiling-regexes-especially-in-a-loop)。

## 第二步：把匹配器借给逐行统计

用下面的完整代码替换练习项目的 `src/lib.rs`，并保留原文件中的 `#[cfg(test)] mod tests`。旧函数保留原签名，未传过滤条件时走同一套实现。并发线程共享借用编译好的 `Regex`，各自维护计数表。

```rust,ignore
use regex::Regex;
use std::{
    collections::BTreeMap,
    fs::File,
    io::{self, BufRead, BufReader},
    path::{Path, PathBuf},
    thread,
};

pub type Counts = BTreeMap<&'static str, usize>;

pub fn summarize(reader: impl BufRead) -> io::Result<Counts> {
    summarize_filtered(reader, None)
}

pub fn summarize_filtered(reader: impl BufRead, pattern: Option<&Regex>) -> io::Result<Counts> {
    let mut counts = Counts::new();
    for line in reader.lines() {
        let line = line?;
        if let Some(pattern) = pattern {
            if !pattern.is_match(&line) {
                continue;
            }
        }
        let level = match line.split_whitespace().next() {
            Some("INFO") => "INFO",
            Some("WARN") => "WARN",
            Some("ERROR") => "ERROR",
            Some(_) => "INVALID",
            None => continue,
        };
        *counts.entry(level).or_default() += 1;
    }
    Ok(counts)
}

fn summarize_file(path: &Path, pattern: Option<&Regex>) -> io::Result<Counts> {
    File::open(path)
        .and_then(|file| summarize_filtered(BufReader::new(file), pattern))
        .map_err(|error| io::Error::new(error.kind(), format!("{}：{error}", path.display())))
}

fn merge(total: &mut Counts, counts: Counts) {
    for (level, count) in counts {
        *total.entry(level).or_default() += count;
    }
}

pub fn summarize_files_serial(paths: &[PathBuf]) -> io::Result<Counts> {
    let mut total = Counts::new();
    for path in paths {
        merge(&mut total, summarize_file(path, None)?);
    }
    Ok(total)
}

pub fn summarize_files_parallel(paths: &[PathBuf]) -> io::Result<Counts> {
    summarize_files_filtered(paths, None)
}

pub fn summarize_files_filtered(paths: &[PathBuf], pattern: Option<&Regex>) -> io::Result<Counts> {
    thread::scope(|scope| {
        let workers: Vec<_> = paths.iter()
            .map(|path| scope.spawn(move || summarize_file(path, pattern)))
            .collect();
        let mut total = Counts::new();
        let mut first_error = None;
        for (worker, path) in workers.into_iter().zip(paths) {
            match worker.join().unwrap_or_else(|_| {
                Err(io::Error::other(format!("{}：工作线程 panic", path.display())))
            }) {
                Ok(counts) => merge(&mut total, counts),
                Err(error) => { first_error.get_or_insert(error); }
            }
        }
        first_error.map_or(Ok(total), Err)
    })
}
```

先用 `line?` 传播读取错误，然后才有可以匹配的文本。匹配发生在整条原始日志上，匹配之后才提取级别，所以正文也可作为筛选条件。合并仍使用 `BTreeMap`，输出顺序固定。

## 第三步：接入 --pattern

将 `src/main.rs` 替换为以下代码。非法正则在打开任何日志文件前报错，进程退出码为 1。其他命令行格式错误由 Clap 处理。

```rust,ignore
use clap::Parser;
use regex::Regex;
use std::{error::Error, io, path::PathBuf, process::ExitCode};

#[derive(Parser)]
struct Args {
    #[arg(required = true, value_name = "日志文件")]
    paths: Vec<PathBuf>,
    #[arg(long, value_name = "正则")]
    pattern: Option<String>,
}

fn run() -> Result<(), Box<dyn Error>> {
    let args = Args::parse();
    let pattern = args.pattern.as_deref().map(Regex::new).transpose()
        .map_err(|error| io::Error::new(io::ErrorKind::InvalidInput, format!("无效正则：{error}")))?;
    let counts = log_analyzer::summarize_files_filtered(&args.paths, pattern.as_ref())?;
    for (level, count) in counts {
        println!("{level} {count}");
    }
    Ok(())
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            eprintln!("{error}");
            ExitCode::FAILURE
        }
    }
}
```

`map(Regex::new)` 得到 `Option<Result<Regex, regex::Error>>`，`transpose()` 将它转成 `Result<Option<Regex>, regex::Error>`，于是一次 `?` 就能传回语法错误。路径在 `--pattern` 前后均可传入。正则值以连字符开头时，可用 `--pattern='-foo'`。

用原教程的 `sample.log` 试运行：

```bash
cargo run -- sample.log --pattern '^ERROR\s'
cargo run -- sample.log --pattern '^DEBUG\s'
cargo run -- sample.log --pattern '['
cargo run -- sample.log
```

第一条输出 `ERROR 1`，第二条没有输出且成功退出，第三条向标准错误报告正则语法错误，最后一条仍打印原有的完整统计。

## 第四步：加 CLI 集成测试

保留原有的 `tests/multifile.rs`。如尚未添加过临时目录依赖，执行 `cargo add --dev tempfile@3`。把以下代码放入 `tests/pattern.rs`，执行 `cargo test`。

```rust,ignore
use std::{fs, path::Path, process::{Command, Output}};

fn run(paths: &[&Path], pattern: Option<&str>) -> Output {
    let mut command = Command::new(env!("CARGO_BIN_EXE_log-analyzer"));
    command.args(paths);
    if let Some(pattern) = pattern {
        command.args(["--pattern", pattern]);
    }
    command.output().unwrap()
}

#[test]
fn filters_multiple_files_and_preserves_unfiltered_counts() {
    let dir = tempfile::tempdir().unwrap();
    let a = dir.path().join("a.log");
    let b = dir.path().join("b.log");
    fs::write(&a, "INFO mentions ERROR\nERROR down\n").unwrap();
    fs::write(&b, "ERROR retry\nWARN slow\nERRORS typo\n").unwrap();

    let output = run(&[&a, &b], Some(r"^ERROR\s"));
    assert!(output.status.success());
    assert_eq!(output.stdout, b"ERROR 2\n");
    assert!(output.stderr.is_empty());

    let output = run(&[&a, &b], None);
    assert!(output.status.success());
    assert_eq!(output.stdout, b"ERROR 2\nINFO 1\nINVALID 1\nWARN 1\n");
}

#[test]
fn accepts_a_pattern_with_no_matches() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("sample.log");
    fs::write(&file, "INFO started\n").unwrap();
    let output = run(&[&file], Some(r"^DEBUG\s"));
    assert!(output.status.success());
    assert!(output.stdout.is_empty());
    assert!(output.stderr.is_empty());
}

#[test]
fn rejects_invalid_regex_before_opening_files() {
    let dir = tempfile::tempdir().unwrap();
    let missing = dir.path().join("missing.log");
    let output = run(&[&missing], Some("["));
    assert_eq!(output.status.code(), Some(1));
    assert!(output.stdout.is_empty());
    assert!(String::from_utf8(output.stderr).unwrap().contains("无效正则"));
}
```

## 常见错误

- 在读取每一行时重新调用 `Regex::new`。把编译留在 CLI 边界，库函数只借用编译后的匹配器。
- 在 shell 中不引用表达式。使用单引号保护空格、反斜杠和 `|` 等字符。Rust 代码里可以用 `r"…"` 保留反斜杠。
- 用 `ERROR` 表示严格的错误级别。它也会匹配正文和 `ERRORS`。使用 `^ERROR\s` 匹配以 `ERROR` 和空白开头的行。如需接受只有级别的行，可以用 `^ERROR(?:\s|$)`。
- 把没有匹配当成非法正则。前者得到空统计，后者在编译时返回错误。

## 练习

1. 用 `^(WARN|ERROR)(?:\s|$)` 筛选两种级别，加测试覆盖 `ERROR` 独占一行的情况。
2. 试用 `(?i)timeout` 忽略大小写搜索正文，确认分类仍然按原日志的首字段进行。
3. 给「合法正则但文件不存在」增加集成测试，验证读取错误没有被当成零匹配。
