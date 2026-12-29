# 文件 I/O 与错误处理实战

读取小文本时可以用 `std::fs::read_to_string`。大文件可以用 `BufReader` 逐行处理，避免一次保留整份内容。函数参数通常使用借用的 `&Path`，需要保存或拼接路径时使用 `PathBuf`。

## 读取小文件

将下列代码放入 `src/main.rs`，用 `cargo run -- notes.txt` 读取准备好的 UTF-8 文本。

```rust,no_run
use std::{fs, io, path::PathBuf};

fn main() -> io::Result<()> {
    let path = std::env::args_os().nth(1).map(PathBuf::from)
        .ok_or_else(|| io::Error::new(io::ErrorKind::InvalidInput, "请传入文件路径"))?;
    let text = fs::read_to_string(path)?;
    println!("共 {} 行", text.lines().count());
    Ok(())
}
```

`args_os` 可以接收操作系统路径。`?` 在遇到 `Err` 时提前返回。文件缺失、权限不足以及无效 UTF-8 都可能让读取失败。需要读原始字节时，可以改用 `fs::read`。

## 逐行读取并区分两类失败

下面把读取错误交给调用者处理，将格式有问题的行记下来后继续。示例使用内存数据，可以直接运行。读取真实文件时，把示例的输入换成 `BufReader::new(File::open(path)?)`。

```rust
use std::io::{self, BufRead};

fn read_scores(input: impl BufRead) -> io::Result<(Vec<u8>, Vec<usize>)> {
    let mut scores = Vec::new();
    let mut bad_lines = Vec::new();
    for (index, line) in input.lines().enumerate() {
        let line = line?;
        match line.trim().parse::<u8>() {
            Ok(score) if score <= 100 => scores.push(score),
            _ => bad_lines.push(index + 1),
        }
    }
    Ok((scores, bad_lines))
}

fn main() -> io::Result<()> {
    let (scores, bad_lines) = read_scores(&b"90\nwrong\n101\n60\n"[..])?;
    assert_eq!(scores, [90, 60]);
    assert_eq!(bad_lines, [2, 3]);
    Ok(())
}
```

如果输入要求每行都合法，例如导入账目，可以在遇到格式错误时立即返回，并在错误中附上行号。是否跳过坏行是调用方需要知道的业务规则。

## 常见错误

- 对用户路径调用 `unwrap()`。文件可能被移动或缺少权限，应该传播错误，并在程序入口说明哪个路径失败。
- 用 `lines().filter_map(Result::ok)` 忽略错误。这会悄悄丢掉读取失败的行。先用 `line?` 处理读取失败，再决定如何处理解析失败。
- 对大文件使用 `read_to_string` 后再收集所有行。只统计行数或频率时，可在循环中更新累加器。
- 忽略相对路径的基准。相对路径从程序当前工作目录解析，可用 `std::env::current_dir()` 检查。

## 练习

1. 用 `BufReader` 打开一个成绩文件，输出有效成绩数和坏行行号。
2. 分别传入不存在的文件和包含非法成绩的文件，观察两种失败的区别。
3. 增加严格模式，第一条坏记录就返回包含行号的错误。
