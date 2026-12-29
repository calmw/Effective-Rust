# CLI 日志分析器续篇：递归扫描日志目录（5/5）

沿用 [gzip 流式解压续篇](CLI日志分析器之Gzip流式解压.md)的 `log-analyzer` 项目。原来可以逐个传入文件，现在也可以传入目录，递归发现以 `.log` 或 `.log.gz` 结尾的普通文件。目录和显式文件可混合传入，`--pattern` 仍用于筛选日志内容。

改动只在 `src/main.rs`。先在现有项目中运行 `cargo test`，再依次完成下面的路径展开和测试。完成后，用同一批样本分别走目录入口和显式文件入口，输出应该逐字一致。

## 第一步：分清文件名匹配与内容匹配

在项目目录执行 `cargo add walkdir@2 globset@0.4`。

- `walkdir` 递归遍历目录，返回目录项或遍历错误。
- `globset` 将 `*.log` 和 `*.log.gz` 编译成一个匹配器，用于检查每个文件的**文件名**。递归由 `walkdir` 负责，因此同一个文件名规则适用于每一层目录。
- 现有的 `regex` 匹配器用于检查日志的**每一行**。先找到文件，再读取、解压、匹配并统计。

本篇默认区分大小写、跳过递归过程中发现的符号链接。直接指定的文件仍按以前的规则处理，包括没有标准日志后缀的文件。参见 [WalkDir 文档](https://docs.rs/walkdir/latest/walkdir/struct.WalkDir.html)和 [globset 文档](https://docs.rs/globset/latest/globset/)。

## 第二步：展开输入路径，再交给现有分析器

用下列完整代码替换 `src/main.rs`，`src/lib.rs` 沿用 gzip 续篇版本。

```rust,ignore
use clap::Parser;
use globset::{Glob, GlobSetBuilder};
use regex::Regex;
use std::{error::Error, fs, io, path::PathBuf, process::ExitCode};
use walkdir::WalkDir;

#[derive(Parser)]
struct Args {
    #[arg(required = true, value_name = "文件或目录")]
    paths: Vec<PathBuf>,
    #[arg(long, value_name = "正则")]
    pattern: Option<String>,
}

fn discover_logs(inputs: &[PathBuf]) -> Result<Vec<PathBuf>, Box<dyn Error>> {
    let mut builder = GlobSetBuilder::new();
    builder.add(Glob::new("*.log")?);
    builder.add(Glob::new("*.log.gz")?);
    let logs = builder.build()?;

    let mut files = Vec::new();
    for input in inputs {
        let metadata = fs::metadata(input).map_err(|error| {
            io::Error::new(error.kind(), format!("{}：{error}", input.display()))
        })?;
        if metadata.is_file() {
            files.push(input.clone());
            continue;
        }
        if !metadata.is_dir() {
            return Err(io::Error::new(
                io::ErrorKind::InvalidInput,
                format!("{}：需要普通文件或目录", input.display()),
            ).into());
        }
        let mut found = Vec::new();
        for entry in WalkDir::new(input).follow_links(false) {
            let entry = entry?;
            if entry.file_type().is_file() && logs.is_match(entry.file_name()) {
                found.push(entry.into_path());
            }
        }
        found.sort_unstable();
        files.extend(found);
    }
    Ok(files)
}

fn run() -> Result<(), Box<dyn Error>> {
    let args = Args::parse();
    let pattern = args.pattern.as_deref().map(Regex::new).transpose().map_err(|error| {
        io::Error::new(io::ErrorKind::InvalidInput, format!("无效正则：{error}"))
    })?;
    let files = discover_logs(&args.paths)?;
    let counts = log_analyzer::summarize_files_filtered(&files, pattern.as_ref())?;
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

两个 glob 和可选的内容正则都只在命令入口编译。遍历结束后，再把路径列表传给上一版的多线程统计函数。每个目录内的结果先排序，以稳定提交给统计器的路径顺序。整体仍按用户传入的路径顺序展开，重复输入同一个文件会重复计数。

- 空目录或没有匹配文件时，退出码为 0，标准输出为空。输入不存在或遍历中发生错误时，退出码为 1，并向标准错误报告原因。
- 显式输入的链接会解析到目标，扫描目录内部发现的链接会跳过。
- 同一文件既从目录发现又被显式传入时，会统计两次。后续加入去重前，先决定以路径、规范化路径还是实际文件身份为准。

## 第三步：运行目录和显式文件两种模式

下面的 shell 命令创建一个临时样本目录，包含嵌套的 gzip 日志和一个会被排除的文本文件。

```bash
sample_dir=$(mktemp -d)
mkdir -p "$sample_dir/nested"
printf 'INFO up\nERROR down\n' > "$sample_dir/app.log"
printf 'ERROR retry\n' | gzip -c > "$sample_dir/nested/old.log.gz"
printf 'ERROR ignore me\n' > "$sample_dir/nested/notes.txt"
cargo run -- "$sample_dir" --pattern '^ERROR\s'
cargo run -- "$sample_dir/app.log" "$sample_dir/nested/old.log.gz" --pattern '^ERROR\s'
```

两条命令均输出 `ERROR 2`。若省略 `--pattern`，还会看到 `INFO 1`。

## 第四步：用集成测试验证目录输入

保留之前的测试。在 `tests/directory.rs` 写入下面的代码后执行 `cargo test`。测试通过 `flate2` 生成样本，运行时不需要系统的 `gzip` 命令。若尚未添加过测试依赖，执行 `cargo add --dev tempfile@3`。

```rust,ignore
use flate2::{write::GzEncoder, Compression};
use std::{fs, io::{self, Write}, path::Path, process::{Command, Output}};

fn run(paths: &[&Path], pattern: Option<&str>) -> Output {
    let mut command = Command::new(env!("CARGO_BIN_EXE_log-analyzer"));
    command.args(paths);
    if let Some(pattern) = pattern {
        command.args(["--pattern", pattern]);
    }
    command.output().unwrap()
}

#[test]
fn directory_counts_match_explicit_files() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let nested = dir.path().join("nested");
    fs::create_dir(&nested)?;
    let plain = dir.path().join("app.log");
    let gzip = nested.join("old.log.gz");
    fs::write(&plain, "INFO up\nERROR down\n")?;
    let mut encoder = GzEncoder::new(fs::File::create(&gzip)?, Compression::default());
    encoder.write_all(b"ERROR retry\n")?;
    encoder.finish()?;
    fs::write(nested.join("notes.txt"), "ERROR ignore me\n")?;
    fs::write(nested.join("app.log.bak"), "ERROR ignore the backup\n")?;
    fs::write(nested.join("archive.gz"), "ERROR ignore unrelated gzip names\n")?;
    let log_named_directory = nested.join("archive.log");
    fs::create_dir(&log_named_directory)?;
    fs::write(log_named_directory.join("notes.txt"), "ERROR also ignored\n")?;

    for (pattern, expected) in [
        (None, &b"ERROR 2\nINFO 1\n"[..]),
        (Some(r"^ERROR\s"), &b"ERROR 2\n"[..]),
    ] {
        for paths in [&[dir.path()][..], &[plain.as_path(), gzip.as_path()][..]] {
            let output = run(paths, pattern);
            assert!(output.status.success(), "{:?}", output.stderr);
            assert_eq!(output.stdout, expected);
            assert!(output.stderr.is_empty());
        }
    }
    Ok(())
}

#[test]
fn no_matching_files_is_success() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    fs::write(dir.path().join("notes.txt"), "ERROR ignored\n")?;
    let output = run(&[dir.path()], None);
    assert!(output.status.success());
    assert!(output.stdout.is_empty());
    assert!(output.stderr.is_empty());
    Ok(())
}

#[test]
fn missing_input_is_an_error() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let missing = dir.path().join("missing");
    let output = run(&[&missing], None);
    assert_eq!(output.status.code(), Some(1));
    assert!(output.stdout.is_empty());
    assert!(String::from_utf8_lossy(&output.stderr).contains("missing"));
    Ok(())
}
```

## 常见错误

- 把 glob 直接用在日志内容上，或者把正则当作文件名规则。`*.log` 是 glob，`^ERROR\s` 是内容正则。
- 把 `entry?` 改成 `filter_map(Result::ok)`。权限和遍历错误可能被吞掉，统计结果会缺少一部分文件。
- 只按扩展名匹配，忘了检查 `file_type().is_file()`。名为 `archive.log` 的目录本身不能作为日志读取，但仍应遍历它的子项。
- 以为递归扫描也限制了处理线程数。本项目仍沿用一文件一线程的练习实现，大目录应先实现有界并发。

## 练习

1. 增加 `--max-depth`。用根目录和嵌套目录的样本，验证深度 1 只统计直接子文件。
2. 增加可重复的 `--glob` 参数，测试合法覆盖规则和非法 glob。继续把它与 `--pattern` 分开。
3. 添加混合输入测试，让一个文件既从目录扫描发现又被显式指定，先锁定当前的重复计数行为，再尝试加入去重选项。
