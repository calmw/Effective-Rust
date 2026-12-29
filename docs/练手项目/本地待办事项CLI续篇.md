# 本地待办事项 CLI 续篇：模块重构与集成测试（2/3）

从[上一篇的完整项目](本地待办事项CLI.md)开始，保留包名 `todo-cli`、原有依赖和命令格式。四个命令仍是 `todo-cli <文件> add <标题>`、`list`、`done <ID>` 和 `remove <ID>`，其中后三个也都需要在命令名之前传入文件路径。

旧文件的根对象仍包含 `last_id` 和 `tasks`，每项任务仍包含 `id`、`title`、`done`。例如 `{"last_id":7,"tasks":[{"id":3,"title":"旧任务","done":false}]}` 表示下一次新增分配 ID 8。任务列表为空时也要保留 `last_id`。

## 第一步：先给单文件版本加集成测试

执行 `cargo add --dev tempfile@3`，然后创建 `tests/cli.rs`。下面的代码可直接使用。先在重构前运行 `cargo test`，记录已有行为，每搬完一块代码就再运行一次。

```rust,ignore
use std::{fs, path::Path, process::{Command, Output}};

fn run(file: &Path, args: &[&str]) -> Output {
    Command::new(env!("CARGO_BIN_EXE_todo-cli"))
        .arg(file)
        .args(args)
        .output()
        .expect("启动 todo-cli")
}

fn stdout(output: Output) -> String {
    assert!(output.status.success(), "{}", String::from_utf8_lossy(&output.stderr));
    assert!(output.stderr.is_empty());
    String::from_utf8(output.stdout).unwrap()
}

#[test]
fn reads_and_updates_an_existing_file() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("todos.json");
    let old = r#"{"last_id":7,"tasks":[{"id":3,"title":"旧任务","done":false}]}"#;
    fs::write(&file, old).unwrap();

    assert_eq!(stdout(run(&file, &["list"])), "3 [ ] 旧任务\n");
    assert_eq!(fs::read(&file).unwrap(), old.as_bytes());
    assert_eq!(stdout(run(&file, &["done", "3"])), "");
    assert_eq!(stdout(run(&file, &["list"])), "3 [x] 旧任务\n");
    assert_eq!(stdout(run(&file, &["remove", "3"])), "");
    assert_eq!(stdout(run(&file, &["add", "新任务"])), "已新增任务 8\n");
    assert_eq!(stdout(run(&file, &["list"])), "8 [ ] 新任务\n");

    let saved: serde_json::Value = serde_json::from_slice(&fs::read(&file).unwrap()).unwrap();
    assert_eq!(saved, serde_json::json!({
        "last_id": 8,
        "tasks": [{"id": 8, "title": "新任务", "done": false}]
    }));
}

#[test]
fn starts_from_a_missing_file() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("fresh.json");
    assert_eq!(stdout(run(&file, &["list"])), "");
    assert!(!file.exists());
    assert_eq!(stdout(run(&file, &["add", "第一项"])), "已新增任务 1\n");
}

#[test]
fn errors_leave_existing_files_untouched() {
    let dir = tempfile::tempdir().unwrap();
    let file = dir.path().join("todos.json");
    let cases: [(&str, &[&str]); 2] = [
        ("{broken", &["add", "新任务"]),
        (r#"{"last_id":0,"tasks":[]}"#, &["done", "99"]),
    ];
    for (original, args) in cases {
        fs::write(&file, original).unwrap();
        let output = run(&file, args);
        assert_eq!(output.status.code(), Some(1));
        assert!(output.stdout.is_empty());
        assert!(!output.stderr.is_empty());
        assert_eq!(fs::read(&file).unwrap(), original.as_bytes());
    }
}
```

Cargo 在集成测试中提供 `CARGO_BIN_EXE_todo-cli` 指向构建好的二进制。每次 `run` 都启动新进程，因此新增后再执行列表能够验证磁盘持久化。每个测试持有独立的临时目录，测试可以并行运行。

## 第二步：搬出任务状态与操作

在 `main.rs` 声明 `mod model;`。将上一版的 `Task`、`TodoList`、`impl TodoList` 和原有单元测试搬到 `src/model.rs`。在模块头部加入：

```rust,ignore
use crate::AppResult;
use serde::{Deserialize, Serialize};
```

把 `Task`、`TodoList` 与 `add`、`complete`、`remove` 标记为 `pub(crate)`，字段继续保持私有。在原来的 `impl TodoList` 里加入只读访问，在同文件加入 `impl Task`：

```rust,ignore
impl TodoList {
    pub(crate) fn tasks(&self) -> &[Task] {
        &self.tasks
    }
}

impl Task {
    pub(crate) fn id(&self) -> u64 { self.id }
    pub(crate) fn title(&self) -> &str { &self.title }
    pub(crate) fn is_done(&self) -> bool { self.done }
}
```

此时 `main.rs` 暂时用 `use model::TodoList;` 保持旧存储函数可用，并删除已搬走的 Serde 导入。将 `list` 分支的循环替换成以下版本。对外输出保持一致：

```rust,ignore
for task in list.tasks() {
    let marker = if task.is_done() { "x" } else { " " };
    println!("{} [{marker}] {}", task.id(), task.title());
}
```

Rust 字段的可见性与 Serde 的 JSON 字段名是两回事。保留原有字段和派生声明，已有 JSON 就能继续反序列化。此时先运行测试。

## 第三步：搬出存储，再搬出 CLI

把原版 `load` 和 `save` 搬到 `src/storage.rs`，为两者加上 `pub(crate)`，函数体原样保留。添加以下导入，并在 `main.rs` 声明 `mod storage;`。这一步可暂时用 `use storage::{load, save};` 让 `run` 继续调用它们。

```rust,ignore
use crate::{model::TodoList, AppResult};
use std::{fs, io, path::Path};
```

接着将 `run` 移到 `src/cli.rs`，标记为 `pub(crate)`。保留参数检查、加载、分支处理和输出顺序。文件顶部加入：

```rust,ignore
use crate::{storage::{load, save}, AppResult};
use std::path::PathBuf;
```

最终用下面这段完整代码替换 `src/main.rs`，其他模块由上面的搬移步骤得到。

```rust,ignore
mod cli;
mod model;
mod storage;

use std::{error::Error, process::ExitCode};

type AppResult<T> = Result<T, Box<dyn Error>>;

fn main() -> ExitCode {
    match cli::run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            eprintln!("{error}");
            ExitCode::FAILURE
        }
    }
}
```

运行 `cargo test`，只跑端到端用例时用 `cargo test --test cli`。模块重构完成后，仍可直接对上一版的练习文件运行 `cargo run -- practice-todos.json list`。

## 常见错误

- 新建文件却漏写 `mod`。文件存在后还需要声明模块，`use` 只负责引入模块里的名字。
- 在 `tests/cli.rs` 中尝试访问 `pub(crate)` 类型。集成测试属于独立 crate，这里的测试入口是 Cargo 构建的命令行程序。
- 用一个固定的全局文件做测试。并行用例容易覆盖彼此的数据，传入每个测试自己的路径。
- 为重构顺手改名或给 `last_id` 重算默认值。这会破坏旧 JSON 或重用 ID。把格式迁移留给单独的变更，并先用旧文件验证。
- 将读取出错的文件当作空列表。沿用原来的判断，仅对 `NotFound` 返回空列表，解析失败应原样报错。

## 练习

1. 增加集成测试，断言重复执行 `done` 都成功，且最终列表保持已完成。
2. 用已经删除全部任务的旧文件 `{"last_id":12,"tasks":[]}` 测试新增，断言新 ID 是 13。
3. 测试空标题、非法 ID 和额外参数，分别检查退出码、标准错误及文件内容。
