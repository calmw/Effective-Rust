# Rust 代码风格与惯用写法

写完日志分析器和待办 CLI 后，可以用已有测试保护行为，再改进命名、布局和代码表达。本文的 Rust 代码块可以分别复制到练习项目的 `src/main.rs` 后用 `cargo run` 运行。每个改写示例都用断言比较前后行为。

## 1. 命名让读者看懂值的用途

- 函数、变量、字段和模块使用 `snake_case`，例如 `count_errors`、`last_id` 和 `storage`。
- 结构体、枚举、枚举变体和 Trait 使用 `UpperCamelCase`，例如 `TodoList`、`TaskStatus::Done` 和 `Display`。
- 常量和静态变量使用 `SCREAMING_SNAKE_CASE`，例如 `DEFAULT_LOG_LEVEL`。
- 用名称表达实际操作。读取任务时用 `load_tasks`，筛选任务时用 `open_tasks`，返回布尔值的查询可用 `is_done`。短闭包里的 `line`、`task` 足够明确，贯穿整个函数的计数器可以叫 `error_count`。

命名也是兼容性的一部分。待办 CLI 的 `last_id` 和 `done` 已写入 JSON，重命名 Rust 字段时必须考虑序列化。如果把内部字段 `done` 改名为 `completed`，可以用 `#[serde(rename = "done")]` 保留旧文件字段名，并用旧 JSON 测试读写。

## 2. 用 rustfmt 统一布局，用 Clippy 检查写法

在练习项目的 `Cargo.toml` 所在目录运行下面的命令。如果 Rust 通过 rustup 安装且缺少组件，可先运行 `rustup component add rustfmt clippy`。

```bash
cargo fmt
cargo fmt --check
cargo clippy --all-targets
cargo test
```

- `cargo fmt` 重排源码，包括缩进、换行和部分导入布局。`cargo fmt --check` 只检查格式，适合提交前或 CI 使用。新项目通常从默认格式开始，已有项目沿用仓库配置。
- `cargo clippy --all-targets` 检查程序和测试等目标里的常见问题。先看触发位置、lint 名称和建议，再核对修改是否符合业务语义。例如，只读函数接收 `&Vec<T>` 时，`clippy::ptr_arg` 会提示考虑 `&[T]`。
- `cargo test` 验证可观察行为。待办 CLI 还应保留对输出、退出码和旧 JSON 的集成测试。

如需让警告阻止构建，可使用 `cargo clippy --all-targets -- -D warnings`。这会同时把 rustc 警告提升为错误。采用自动修复时应检查 diff，并重新运行测试。团队确实需要保留某处写法时，可以局部允许具体 lint，并用注释记录原因。

## 3. 日志分析器：按字段筛选

下面两个函数都只统计首字段为 `ERROR` 的行。循环版将计数过程逐句写出，迭代器版把筛选和计数直接连在一起。统计过程还需要记录行号、处理 I/O 错误或执行多个动作时，保留循环往往更便于理解。

```rust
fn count_before(text: &str) -> usize {
    let mut error_count = 0;
    for line in text.lines() {
        if line.split_whitespace().next() == Some("ERROR") {
            error_count += 1;
        }
    }
    error_count
}

fn count_after(text: &str) -> usize {
    text.lines()
        .filter(|line| line.split_whitespace().next() == Some("ERROR"))
        .count()
}

fn main() {
    let log = "INFO mentions ERROR\nERROR request failed\n\nERRORS typo\n ERROR retry";
    for count_errors in [count_before as fn(&str) -> usize, count_after] {
        assert_eq!(count_errors(log), 2);
        assert_eq!(count_errors(""), 0);
    }
}
```

在逐行读取的完整版里，应保留 `let line = line?;`。如果需要按级别累加，用 `*counts.entry(level).or_insert(0) += 1;` 表达「缺少条目时从零开始」。原教程使用 `BTreeMap` 保持输出排序，改写时也要保留这一行为。

## 4. 待办 CLI：按需要借用，按 ID 修改

更新任务需要可变访问任务元素。切片 `&mut [Task]` 已经具备这个能力，调用方可以传数组或 `Vec<Task>`。查找唯一的任务时，`iter_mut().find(...)` 表达了寻找第一个匹配项的意图，`ok_or_else` 在找不到时才构造错误消息。

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
struct Task {
    id: u64,
    done: bool,
}

fn complete_before(tasks: &mut Vec<Task>, id: u64) -> Result<(), String> {
    for task in tasks {
        if task.id == id {
            task.done = true;
            return Ok(());
        }
    }
    Err(format!("任务 {id} 不存在"))
}

fn complete_after(tasks: &mut [Task], id: u64) -> Result<(), String> {
    let task = tasks
        .iter_mut()
        .find(|task| task.id == id)
        .ok_or_else(|| format!("任务 {id} 不存在"))?;
    task.done = true;
    Ok(())
}

fn main() {
    let mut before = vec![Task { id: 7, done: false }];
    let mut after = before.clone();
    for id in [7, 7, 99] {
        assert_eq!(complete_before(&mut before, id), complete_after(&mut after, id));
        assert_eq!(before, after);
    }
    assert!(after[0].done);
    assert_eq!(complete_after(&mut after, 99), Err("任务 99 不存在".into()));
}
```

示例中的克隆用于让改写前后从相同状态出发。真正更新任务时只需可变借用。删除操作需要改变列表长度，继续在拥有 `Vec<Task>` 的模型里用 `position` 找下标，再调用 `remove`。同样，存储函数只在调用期间读取路径时可接收 `&Path`，需要保存路径的对象可以拥有 `PathBuf`。

## 5. 常见错误

- 为了让 Clippy 安静而随手调用 `clone()`。先判断函数究竟需要拥有值、只读借用还是可变借用。
- 把读取行中的 `Err` 通过 `filter_map(Result::ok)` 丢掉。这会改变日志分析器的失败行为。保留错误传播，再决定哪些业务数据可以跳过。
- 把每个循环都改成迭代器链。多种分支、提前返回或多步骤更新放在循环里通常更直观。
- 将可恢复的输入错误改成 `unwrap()`。CLI 应通过 `Result` 把错误交给入口，保留预期的标准错误和退出码。
- 把全项目格式调整和行为改动混在一起。分开检查两类改动，更容易发现命令参数、输出或 JSON 格式是否发生变化。

## 6. 练习

1. 用上面的日志样本测试 `contains("ERROR")`，解释它为何会多计两行，再恢复首字段比较。
2. 给待办 CLI 提取一个接收 `&[Task]` 的只读统计函数，断言空列表、全部完成、部分完成三种情况。
3. 在待办项目中运行格式检查、Clippy 和集成测试。挑一条实际诊断做小改写，复测四个命令，并确认旧 JSON 仍然可读。
4. 尝试把序列化结构体的 `done` 改名为 `completed`，通过 Serde 保留原字段名，验证写出的 JSON 仍含有 `done`。

参考 [Rust Style Guide](https://doc.rust-lang.org/style-guide/) 和 [Clippy 使用指南](https://doc.rust-lang.org/clippy/usage.html)。
