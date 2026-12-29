# 用 Rust 写 CLI 日志分析器（1/5）

这个项目读取本地 UTF-8 日志。每行以日志级别开头，识别 `INFO`、`WARN` 和 `ERROR`，空行跳过，未知级别归入 `INVALID`。全程只需要标准库。

用 `cargo new log-analyzer` 创建并进入项目，在项目根目录保存 `sample.log`：

```text
INFO service started
WARN retrying
ERROR request failed
INFO service stopped
unknown line
```

## 第一阶段：从文件数出错误行

将下面代码放入 `src/main.rs`：

```rust,no_run
fn main() -> std::io::Result<()> {
    let text = std::fs::read_to_string("sample.log")?;
    let errors = text.lines()
        .filter(|line| line.split_whitespace().next() == Some("ERROR"))
        .count();
    println!("ERROR {errors}");
    Ok(())
}
```

执行 `cargo run`，预期输出 `ERROR 1`。这里比较的是第一个字段，`ERRORS` 或消息正文里出现的 `ERROR` 都不会计入。

## 第二阶段：逐行统计并拆分库与命令入口

新建 `src/lib.rs`。使用 `BTreeMap` 让输出按键排序，便于比较结果。也可以练习用 `HashMap` 累加后再显式排序。

```rust
use std::{collections::BTreeMap, io::{self, BufRead}};

pub fn summarize(reader: impl BufRead) -> io::Result<BTreeMap<&'static str, usize>> {
    let mut counts = BTreeMap::new();
    for line in reader.lines() {
        let line = line?;
        let key = match line.split_whitespace().next() {
            Some("INFO") => "INFO",
            Some("WARN") => "WARN",
            Some("ERROR") => "ERROR",
            Some(_) => "INVALID",
            None => continue,
        };
        *counts.entry(key).or_insert(0) += 1;
    }
    Ok(counts)
}

#[cfg(test)]
mod tests {
    use super::summarize;

    #[test]
    fn counts_levels_and_ignores_empty_lines() {
        let report = summarize(&b"INFO up\n\n WARN retry\nERROR down\nINFO done\nERRORS typo\n"[..])
            .expect("读取内存数据");
        assert_eq!(report.get("INFO"), Some(&2));
        assert_eq!(report.get("WARN"), Some(&1));
        assert_eq!(report.get("ERROR"), Some(&1));
        assert_eq!(report.get("INVALID"), Some(&1));
    }

    #[test]
    fn empty_input_produces_no_counts() {
        assert!(summarize(&b""[..]).unwrap().is_empty());
    }
}
```

先运行 `cargo test --lib` 验证两个测试。内存字节切片实现了 `BufRead`，所以测试无需建立临时日志文件。

## 第三阶段：接收路径并报告失败

替换 `src/main.rs`，让 CLI 接收用户指定的路径，并通过退出码报告成功或失败。

```rust,ignore
use std::{
    fs::File,
    io::{self, BufReader},
    path::PathBuf,
    process::ExitCode,
};

fn run() -> io::Result<()> {
    let mut args = std::env::args_os().skip(1);
    let path = match (args.next(), args.next()) {
        (Some(path), None) => PathBuf::from(path),
        _ => return Err(io::Error::new(io::ErrorKind::InvalidInput, "用法：log-analyzer <日志文件>")),
    };

    let counts = File::open(&path)
        .and_then(|file| log_analyzer::summarize(BufReader::new(file)))
        .map_err(|error| io::Error::new(error.kind(), format!("{}：{error}", path.display())))?;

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

执行 `cargo run -- sample.log`，预期输出：

```text
ERROR 1
INFO 2
INVALID 1
WARN 1
```

执行 `cargo run -- missing.log` 验证错误写入标准错误且退出码非零。再执行 `cargo run`，确认缺少路径会显示用法。

## 常见错误与扩展练习

- `use log_analyzer` 找不到库时，检查项目名是否为 `log-analyzer`、文件是否在 `src/lib.rs`，并留意 Rust 代码里的下划线。
- 不要用 `contains("ERROR")` 统计级别，否则正文和 `ERRORS` 都可能被误计。
- 增加一个无效 UTF-8 输入测试，确认读取失败会返回 `Err`。
- 用 [clap](../常用库/clap.md)加入 `--level ERROR` 过滤选项，再用 [serde_json](../常用库/serde_json.md)实现 `--json` 输出。保留原有的文本输出并分别测试两种格式。
