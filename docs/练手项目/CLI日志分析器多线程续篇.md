# CLI 日志分析器多线程续篇（2/5）

沿用[单文件日志分析器](CLI日志分析器.md)的 `summarize(reader)`。每个线程负责一个文件，返回自己的计数，由主线程合并。级别识别、空行处理、无效 UTF-8 的读取错误和按键排序的输出都沿用原实现。

## 第一步：建立串行基准

沿用包名 `log-analyzer`。把下面整段代码追加到原项目的 `src/lib.rs`，不要重复定义原有的 `summarize`。先读到 `summarize_files_serial` 为止，理解「打开 → 统计 → 合并」三个步骤。

```rust,ignore
use std::{
    fs::File,
    io::BufReader,
    path::PathBuf,
    thread,
};

type Counts = BTreeMap<&'static str, usize>;

fn summarize_file(path: &std::path::Path) -> io::Result<Counts> {
    File::open(path)
        .and_then(|file| summarize(BufReader::new(file)))
        .map_err(|error| io::Error::new(
            error.kind(),
            format!("{}：{error}", path.display()),
        ))
}

fn merge(total: &mut Counts, counts: Counts) {
    for (level, count) in counts {
        *total.entry(level).or_default() += count;
    }
}

pub fn summarize_files_serial(paths: &[PathBuf]) -> io::Result<Counts> {
    let mut total = Counts::new();
    for path in paths {
        merge(&mut total, summarize_file(path)?);
    }
    Ok(total)
}

pub fn summarize_files_parallel(paths: &[PathBuf]) -> io::Result<Counts> {
    thread::scope(|scope| {
        let workers: Vec<_> = paths.iter()
            .map(|path| scope.spawn(move || summarize_file(path)))
            .collect();

        let mut total = Counts::new();
        let mut first_error = None;
        for (worker, path) in workers.into_iter().zip(paths) {
            let result = worker.join().unwrap_or_else(|_| {
                Err(io::Error::other(format!("{}：工作线程 panic", path.display())))
            });
            match result {
                Ok(counts) => merge(&mut total, counts),
                Err(error) => {
                    first_error.get_or_insert(error);
                }
            }
        }
        match first_error {
            Some(error) => Err(error),
            None => Ok(total),
        }
    })
}
```

## 第二步：并发读取，串行合并

上面的 `scope.spawn` 借用每个路径并启动线程，收集完句柄后才逐个 `join`。按输入顺序等待句柄不影响已经启动的线程执行。每个线程使用独立的计数表，因此无需加锁。主线程等待所有句柄，保留输入顺序中第一个错误。任何文件失败时，最终返回错误，不输出部分统计。

这里一个文件对应一个线程，适合少量文件练习。文件很多时可以限制并发度，再度量串行和并发版本。单机械盘随机访问或非常小的文件可能使并发开销超过收益。

## 第三步：验证等价性和错误传播

执行 `cargo add --dev tempfile@3`。把下面代码保存为 `tests/multifile.rs`，运行 `cargo test`。

```rust,ignore
use log_analyzer::{summarize_files_parallel, summarize_files_serial};
use std::{collections::BTreeMap, fs, io};

#[test]
fn parallel_matches_serial() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let a = dir.path().join("a.log");
    let b = dir.path().join("b.log");
    fs::write(&a, "INFO start\nERROR failure\n\nWARN retry\n")?;
    fs::write(&b, "INFO end\nERROR again\nDEBUG details\n")?;
    let paths = [a, b];

    let serial = summarize_files_serial(&paths)?;
    assert_eq!(serial, BTreeMap::from([
        ("ERROR", 2), ("INFO", 2), ("INVALID", 1), ("WARN", 1),
    ]));
    assert_eq!(summarize_files_parallel(&paths)?, serial);
    assert!(summarize_files_parallel(&[])?.is_empty());
    Ok(())
}

#[test]
fn reports_open_and_read_errors() -> io::Result<()> {
    let dir = tempfile::tempdir()?;
    let good = dir.path().join("good.log");
    let missing = dir.path().join("missing.log");
    let invalid = dir.path().join("invalid.log");
    fs::write(&good, "INFO start\n")?;
    fs::write(&invalid, [0xff])?;

    for (bad, kind) in [
        (missing, io::ErrorKind::NotFound),
        (invalid, io::ErrorKind::InvalidData),
    ] {
        let paths = [good.clone(), bad.clone()];
        let serial = summarize_files_serial(&paths).unwrap_err();
        let parallel = summarize_files_parallel(&paths).unwrap_err();
        assert_eq!(serial.kind(), kind);
        assert_eq!(parallel.kind(), kind);
        assert!(parallel.to_string().contains(&*bad.to_string_lossy()));
    }
    Ok(())
}
```

## 第四步：接入 CLI

将原项目的 `run()` 替换为以下版本，保留原来的 `main()`，并将文件顶部的标准库导入整理为 `use std::{io, path::PathBuf, process::ExitCode};`。

```rust,ignore
fn run() -> io::Result<()> {
    let paths: Vec<PathBuf> = std::env::args_os().skip(1).map(PathBuf::from).collect();
    if paths.is_empty() {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "用法：log-analyzer <日志文件>..."));
    }

    for (level, count) in log_analyzer::summarize_files_parallel(&paths)? {
        println!("{level} {count}");
    }
    Ok(())
}
```

用测试中的内容创建 `a.log` 和 `b.log`，执行 `cargo run -- a.log b.log`，应得到 `ERROR 2`、`INFO 2`、`INVALID 1` 和 `WARN 1` 四行。执行 `cargo run -- a.log missing.log` 应以非零状态退出，标准错误指出失败的路径，标准输出为空。只传一个路径时，统计格式与原教程相同。

## 常见错误与练习

- 每启动一个线程就立即等待它完成，会逐个处理文件。先启动工作线程，再在合适的地方等待。
- 将 `Ok(Err(error))` 当成统计成功。`join` 的外层表示线程是否 panic，内层才是文件统计结果。
- 只比较串行与并发的结果，而不断言预期计数。两个版本复用了分类逻辑，可能共享同一个错误。
- 练习给 CLI 增加集成测试，断言缺失路径时退出码非零且不打印部分结果。
- 练习给两个不存在的文件调换参数顺序，验证返回的第一个错误随输入顺序变化。再尝试分批处理路径，把并发线程数限制在固定上限。
