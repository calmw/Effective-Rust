# 本地待办事项 CLI 续篇：用 Clap 解析参数（3/3）

从[模块重构与集成测试续篇](本地待办事项CLI续篇.md)开始。本篇只替换 `src/cli.rs`，保留模型、存储、入口和原有测试。命令仍采用 `todo-cli <文件> <子命令>`，操作仍是 `add <标题>`、`list`、`done <ID>` 和 `remove <ID>`。JSON 继续使用 `last_id`、`tasks` 以及每项任务的 `id`、`title`、`done`。

## 第一步：运行原有测试

在 `todo-cli` 的项目目录执行：

```bash
cargo test
cargo add clap@4 --features derive
```

保留已有的 `serde`、`serde_json` 和测试依赖 `tempfile`。如果没有添加过 `tempfile`，运行 `cargo add --dev tempfile@3`。

## 第二步：把命令写成类型

用下面的完整代码替换 `src/cli.rs`：

```rust,ignore
use crate::{storage::{load, save}, AppResult};
use clap::{error::ErrorKind, Parser, Subcommand};
use std::path::PathBuf;

#[derive(Parser)]
#[command(name = "todo-cli", about = "管理本地待办事项")]
struct Cli {
    #[arg(value_name = "文件")]
    file: PathBuf,

    #[command(subcommand)]
    command: Action,
}

#[derive(Subcommand)]
enum Action {
    /// 新增任务。
    Add {
        #[arg(value_name = "标题", allow_hyphen_values = true)]
        title: String,
    },
    /// 列出任务。
    List,
    /// 将任务标记为完成。
    Done { id: u64 },
    /// 删除任务。
    Remove { id: u64 },
}

pub(crate) fn run() -> AppResult<()> {
    let Cli { file, command } = match Cli::try_parse() {
        Ok(cli) => cli,
        Err(error) if error.kind() == ErrorKind::DisplayHelp => {
            error.print()?;
            return Ok(());
        }
        Err(error) => return Err(error.into()),
    };

    let mut list = load(&file)?;
    match command {
        Action::Add { title } => {
            let id = list.add(&title)?;
            save(&file, &list)?;
            println!("已新增任务 {id}");
        }
        Action::List => {
            for task in list.tasks() {
                let marker = if task.is_done() { "x" } else { " " };
                println!("{} [{marker}] {}", task.id(), task.title());
            }
        }
        Action::Done { id } => {
            list.complete(id)?;
            save(&file, &list)?;
        }
        Action::Remove { id } => {
            list.remove(id)?;
            save(&file, &list)?;
        }
    }
    Ok(())
}
```

`PathBuf` 用于接收操作系统路径，`String` 保存标题，`u64` 让 Clap 验证 ID 的输入格式。空白标题与任务是否存在仍由模型判断。标题允许以连字符开头，例如 `add "- 写测试"`。以连字符开头的相对文件名可写成 `./-todos.json`。

`try_parse()` 让现有入口继续决定退出状态。四个命令的成功输出、数据读写和业务错误保持原样。参数错误仍写到标准错误并退出 1，错误文案由 Clap 生成。解析先于文件读取，因此参数和文件同时有问题时会先报参数错误。新加的 `--help` 输出到标准输出并返回 0。这些是解析层可观察的变化。参见 [Clap Parser 文档](https://docs.rs/clap/latest/clap/trait.Parser.html)。

## 第三步：使用原命令验证

先选一个尚未存在的练习文件名，再运行：

```bash
cargo run -- --help
cargo run -- practice-clap.json add "写 Clap 测试"
cargo run -- practice-clap.json list
cargo run -- practice-clap.json done 1
cargo run -- practice-clap.json list
cargo run -- practice-clap.json remove 1
cargo run -- practice-clap.json list
```

新增输出 `已新增任务 1`。前两次列表分别显示 `1 [ ] 写 Clap 测试` 和 `1 [x] 写 Clap 测试`。最后一次列表为空，JSON 中仍保留 `last_id: 1`。

## 第四步：保留旧测试并加入解析用例

原来的 `tests/cli.rs` 已覆盖旧 JSON 读写、四个命令的输出、文件首次创建，以及业务错误和损坏 JSON 时不写回。追加下面两个测试，复用续篇里的 `run`、`stdout` 和导入：

```rust,ignore
#[test]
fn invalid_arguments_leave_data_unchanged() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("todos.json");
    let old = r#"{"last_id":7,"tasks":[{"id":3,"title":"旧任务","done":false}]}"#;
    fs::write(&file, old).unwrap();

    let cases: &[&[&str]] = &[&["done", "abc"], &["list", "extra"], &["add"], &["unknown"]];
    for args in cases {
        let output = run(&file, args);
        assert_eq!(output.status.code(), Some(1));
        assert!(output.stdout.is_empty());
        assert!(!output.stderr.is_empty());
        assert_eq!(fs::read(&file).unwrap(), old.as_bytes());
    }

    assert_eq!(stdout(run(&file, &["add", "- 写测试"])), "已新增任务 8\n");
    assert_eq!(stdout(run(&file, &["list"])), "3 [ ] 旧任务\n8 [ ] - 写测试\n");
}

#[test]
fn help_has_no_storage_side_effect() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("missing.json");
    let output = Command::new(env!("CARGO_BIN_EXE_todo-cli"))
        .arg("--help")
        .output()
        .unwrap();
    let help = stdout(output);
    assert!(help.contains("add"));
    assert!(help.contains("remove"));
    assert!(stdout(run(&file, &["list", "--help"])).contains("list"));
    assert!(!file.exists());
}
```

运行 `cargo test`。针对参数错误检查退出码、输出通道和文件内容。帮助和参数诊断的排版可能随 Clap 版本变化，只断言用户依赖的内容。

## 常见错误

- 漏开 `derive` feature，导致 `Parser` 或 `Subcommand` 派生宏不可用。
- 把文件字段改成必填的 `--file` 选项，导致原有的 `todos.json list` 命令无法使用。
- 将 `Cli::parse()` 直接放进入口。Clap 默认在解析错误时自行退出，现有程序就无法统一保持错误退出码 1。
- 只测试解析出的类型。能解析 `done 99` 仅表示 99 是合法整数，还要测试文件里没有该 ID 时命令如何失败。
- 把 JSON 字段与 Clap 参数绑定到同一个结构体。让参数结构与持久化结构各自演进，才能独立验证兼容性。

## 练习

1. 为 `done` 和 `remove` 测试负数和超出 `u64` 范围的 ID，检查退出码和旧文件内容。
2. 用 `Cli::try_parse_from(["todo-cli", "todos.json", "done", "3"])` 写解析单测。第一个参数是程序名。
3. 在保留原有 `list` 输出的前提下，增加可选的 `list --open`，测试是否只显示未完成项。
