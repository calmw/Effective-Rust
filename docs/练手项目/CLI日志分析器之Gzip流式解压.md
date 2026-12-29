# CLI 日志分析器续篇：流式读取 .log.gz（4/5）

从[正则过滤续篇](CLI日志分析器之正则过滤.md)继续。目标是让同一个命令同时接收 `.log` 和 `.log.gz`，并继续使用 `--pattern`。gzip 只改变文件如何读入，解压后的每行仍按上一版的规则匹配和分类。

## 第一步：替换文件读取入口

在 `log-analyzer` 项目目录执行 `cargo add flate2@1`。在 `src/lib.rs` 添加导入 `use flate2::read::MultiGzDecoder;`，然后替换原来的 `summarize_file`。其他库函数、CLI 和测试都保留。

```rust,ignore
fn summarize_file(path: &Path, pattern: Option<&Regex>) -> io::Result<Counts> {
    let result = File::open(path).and_then(|file| {
        if path.extension().is_some_and(|ext| ext == "gz") {
            let decoder = MultiGzDecoder::new(file);
            summarize_filtered(BufReader::new(decoder), pattern)
        } else {
            summarize_filtered(BufReader::new(file), pattern)
        }
    });
    result.map_err(|error| {
        io::Error::new(error.kind(), format!("{}：{error}", path.display()))
    })
}
```

普通分支给 `BufReader` 传入 `File`，gzip 分支则传入实现了 `Read` 的解压器。两者都得到 `BufRead`，因此可以使用同一个 `summarize_filtered`。解压器按读取需求产生数据，统计时只保留缓冲区、当前行和计数表。单行极长时仍可能占用大量内存。

示例根据最后一个扩展名 `.gz` 选择解压，区分大小写。`MultiGzDecoder` 可以读完拼接在同一文件中的多个 gzip 成员，避免只统计第一个。例如将两份独立压缩的日志按字节拼接，仍应统计两段内容。参见 [MultiGzDecoder 文档](https://docs.rs/flate2/latest/flate2/read/struct.MultiGzDecoder.html)。

## 第二步：运行普通文件和压缩文件

以下命令生成独立样本，避免覆盖已有的日志。若系统没有 `gzip` 命令，可直接运行第三步的 Rust 集成测试，它会自行生成压缩样本。

```bash
sample_dir=$(mktemp -d)
printf 'INFO up\nERROR down\n' > "$sample_dir/sample.log"
gzip -c "$sample_dir/sample.log" > "$sample_dir/sample.log.gz"
cargo run -- "$sample_dir/sample.log" --pattern '^ERROR\s'
cargo run -- "$sample_dir/sample.log.gz" --pattern '^ERROR\s'
cargo run -- "$sample_dir/sample.log" "$sample_dir/sample.log.gz" --pattern '^ERROR\s'
```

前两个命令均输出 `ERROR 1`，第三个输出 `ERROR 2`。正则仍由 CLI 在启动工作线程前编译一次，工作线程只是借用它。

## 第三步：验证错误可以穿过线程边界

解压、gzip 校验和 UTF-8 解码的错误都可能在成功读出若干行之后才出现。沿着下面三步，可以确认错误最终在哪里被处理。

1. `summarize_filtered` 中的 `line?` 结束当前文件的统计，`summarize_file` 给错误附上路径。
2. 工作线程正常返回读取错误时，`join()` 得到 `Ok(Err(error))`。外层表示线程正常结束，内层表示文件统计失败。
3. 合并逻辑等待所有线程，返回按输入顺序遇到的第一个错误。CLI 以状态 1 退出，标准输出为空。

保留之前的测试，将以下代码放到 `tests/gzip.rs`，执行 `cargo test`。如尚未添加过 `tempfile`，在项目目录执行 `cargo add --dev tempfile@3`。

```rust,ignore
use flate2::{write::GzEncoder, Compression};
use std::{fs, io::{self, Write}, path::Path, process::{Command, Output}};

const LOG: &[u8] = b"INFO up\nERROR down\nWARN retry\nERROR again\n";

fn compress(data: &[u8]) -> io::Result<Vec<u8>> {
    let mut encoder = GzEncoder::new(Vec::new(), Compression::default());
    encoder.write_all(data)?;
    encoder.finish()
}

fn run(paths: &[&Path], pattern: Option<&str>) -> Output {
    let mut command = Command::new(env!("CARGO_BIN_EXE_log-analyzer"));
    command.args(paths);
    if let Some(pattern) = pattern {
        command.args(["--pattern", pattern]);
    }
    command.output().unwrap()
}

#[test]
fn plain_and_gzip_have_identical_counts() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let plain = dir.path().join("sample.log");
    let gzip = dir.path().join("sample.log.gz");
    fs::write(&plain, LOG)?;
    fs::write(&gzip, compress(LOG)?)?;
    for (pattern, expected) in [
        (None, &b"ERROR 2\nINFO 1\nWARN 1\n"[..]),
        (Some(r"^ERROR\s"), &b"ERROR 2\n"[..]),
    ] {
        for path in [&plain, &gzip] {
            let output = run(&[path], pattern);
            assert!(output.status.success(), "{:?}", output.stderr);
            assert_eq!(output.stdout, expected);
            assert!(output.stderr.is_empty());
        }
    }
    let mixed = run(&[&plain, &gzip], Some(r"^ERROR\s"));
    assert!(mixed.status.success());
    assert_eq!(mixed.stdout, b"ERROR 4\n");
    Ok(())
}

#[test]
fn reads_all_gzip_members() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let path = dir.path().join("combined.log.gz");
    let mut bytes = compress(b"INFO up\n")?;
    bytes.extend(compress(b"ERROR down\n")?);
    fs::write(&path, bytes)?;
    let output = run(&[&path], None);
    assert!(output.status.success());
    assert_eq!(output.stdout, b"ERROR 1\nINFO 1\n");
    Ok(())
}

#[test]
fn corrupt_gzip_is_reported_without_partial_output() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let plain = dir.path().join("ok.log");
    let broken = dir.path().join("broken.log.gz");
    fs::write(&plain, LOG)?;
    let mut bytes = compress(LOG)?;
    // 改坏 gzip 尾部的 CRC32，保留头部和压缩内容。
    let crc_index = bytes.len() - 8;
    bytes[crc_index] ^= 1;
    fs::write(&broken, bytes)?;

    let pattern = regex::Regex::new(r"^ERROR\s").unwrap();
    let error = log_analyzer::summarize_files_filtered(
        &[plain.clone(), broken.clone()], Some(&pattern),
    ).unwrap_err();
    assert!(error.to_string().contains("broken.log.gz"));

    let output = run(&[&plain, &broken], Some(r"^ERROR\s"));
    assert_eq!(output.status.code(), Some(1));
    assert!(output.stdout.is_empty());
    assert!(String::from_utf8(output.stderr).unwrap().contains("broken.log.gz"));
    Ok(())
}
```

## 常见错误

- 用 `read_to_string` 读取整个解压流。那会把解压后的全文留在内存里。将解压器包装成 `BufReader` 后继续使用原来的逐行逻辑。
- 使用只读取一个成员的解压器，拼接的 gzip 文件可能只得到第一段计数。测试时准备两个成员，分别写入不同级别的日志。
- 在找到首条匹配时提前结束读取。gzip 尾部校验要读到对应位置才会触发，完整统计需要读到文件结束。
- 用 `filter_map(Result::ok)` 丢掉读取错误。损坏文件可能看起来只是不匹配，保留 `line?` 才能让错误回到主线程。
- 创建 gzip 测试数据后忘记调用 `finish()`。测试辅助函数应显式完成编码，确保尾部被写入并传播写入错误。

## 练习

1. 将 gzip 尾部截短，增加一个集成测试，验证命令报错且没有部分输出。
2. 用 `--pattern '^DEBUG\s'` 分别检查正常 gzip 和损坏 gzip，验证无匹配与读取失败的区别。
3. 给大量 gzip 文件做批处理时限制线程数，并比较不同并发度的耗时。将同一批文件的统计结果与串行版本核对。
