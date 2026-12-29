# 本地待办事项 CLI（1/3）

这个项目用 JSON 保存待办任务。先验证 `add` 和 `list` 能跨进程保留数据，再验证 `done`、`remove` 和错误处理。每个任务有独立 ID，删除任务后保留 ID 计数器，避免旧 ID 被重新分配。

## 第一阶段：新增、列表与持久化

```bash
cargo new todo-cli
cd todo-cli
cargo add serde@1 --features derive
cargo add serde_json@1
```

下面是完整的 `src/main.rs`。第一阶段先关注 `add`、`load`、`save` 和 `list` 的分支。运行命令时先指定一个尚不存在的练习用 JSON 路径。如果文件已经存在，程序会加载其中的数据。

```rust,ignore
use serde::{Deserialize, Serialize};
use std::{
    error::Error, fs, io,
    path::{Path, PathBuf},
    process::ExitCode,
};

type AppResult<T> = Result<T, Box<dyn Error>>;

#[derive(Serialize, Deserialize)]
struct Task {
    id: u64,
    title: String,
    done: bool,
}

#[derive(Default, Serialize, Deserialize)]
struct TodoList {
    last_id: u64,
    tasks: Vec<Task>,
}

impl TodoList {
    fn add(&mut self, title: &str) -> AppResult<u64> {
        let title = title.trim();
        if title.is_empty() {
            return Err("标题不能为空".into());
        }
        let id = self.last_id.checked_add(1).ok_or("任务 ID 已耗尽")?;
        self.tasks.push(Task { id, title: title.to_owned(), done: false });
        self.last_id = id;
        Ok(id)
    }

    fn complete(&mut self, id: u64) -> AppResult<()> {
        let task = self.tasks.iter_mut().find(|task| task.id == id)
            .ok_or_else(|| format!("任务 {id} 不存在"))?;
        task.done = true;
        Ok(())
    }

    fn remove(&mut self, id: u64) -> AppResult<()> {
        let index = self.tasks.iter().position(|task| task.id == id)
            .ok_or_else(|| format!("任务 {id} 不存在"))?;
        self.tasks.remove(index);
        Ok(())
    }
}

fn load(path: &Path) -> AppResult<TodoList> {
    match fs::read_to_string(path) {
        Ok(text) => Ok(serde_json::from_str(&text)?),
        Err(err) if err.kind() == io::ErrorKind::NotFound => Ok(TodoList::default()),
        Err(err) => Err(err.into()),
    }
}

fn save(path: &Path, list: &TodoList) -> AppResult<()> {
    let bytes = serde_json::to_vec_pretty(list)?;
    fs::write(path, bytes)?;
    Ok(())
}

fn run() -> AppResult<()> {
    let mut args = std::env::args_os().skip(1);
    let usage = "用法：todo-cli <文件> add <标题> | list | done <ID> | remove <ID>";
    let path = PathBuf::from(args.next().ok_or(usage)?);
    let command = args.next().ok_or(usage)?;
    let value = args.next();
    if args.next().is_some() {
        return Err(usage.into());
    }

    let mut list = load(&path)?;
    let parse_id = |value: &std::ffi::OsStr| -> AppResult<u64> {
        Ok(value.to_str().ok_or("ID 必须是有效文本")?.parse()?)
    };
    match (command.to_str(), value.as_deref()) {
        (Some("add"), Some(title)) => {
            let id = list.add(title.to_str().ok_or("标题必须是有效文本")?)?;
            save(&path, &list)?;
            println!("已新增任务 {id}");
        }
        (Some("list"), None) => {
            for task in &list.tasks {
                let marker = if task.done { "x" } else { " " };
                println!("{} [{marker}] {}", task.id, task.title);
            }
        }
        (Some("done"), Some(value)) => {
            list.complete(parse_id(value)?)?;
            save(&path, &list)?;
        }
        (Some("remove"), Some(value)) => {
            list.remove(parse_id(value)?)?;
            save(&path, &list)?;
        }
        _ => return Err(usage.into()),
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

```bash
cargo run -- practice-todos.json list
cargo run -- practice-todos.json add "写 Rust 测试"
cargo run -- practice-todos.json list
```

空文件路径下首次 `list` 没有输出。新增之后输出 `1 [ ] 写 Rust 测试`。停止进程再执行 `list`，同一条任务仍会显示，因为数据来自 JSON 文件。

## 第二阶段：完成和删除

```bash
cargo run -- practice-todos.json done 1
cargo run -- practice-todos.json list
cargo run -- practice-todos.json remove 1
cargo run -- practice-todos.json add "整理笔记"
cargo run -- practice-todos.json list
```

第一个列表输出 `1 [x] 写 Rust 测试`。最后一个列表输出 `2 [ ] 整理笔记`。重复完成同一任务仍会成功，操作后的状态保持一致。对不存在的 ID 执行 `done` 或 `remove` 应以非零状态退出。

## 第三阶段：用测试锁定行为

将以下代码追加到 `src/main.rs`，执行 `cargo test`。单元测试直接调用业务方法，避免共享真实的待办文件。

```rust,ignore
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn completes_and_removes_without_reusing_id() -> AppResult<()> {
        let mut list = TodoList::default();
        let id = list.add("写测试")?;
        list.complete(id)?;
        assert!(list.tasks[0].done);
        list.remove(id)?;
        assert!(list.complete(id).is_err());
        assert_eq!(list.add("下一项")?, id + 1);
        Ok(())
    }

    #[test]
    fn validates_title_and_rejects_broken_json() {
        let mut list = TodoList::default();
        assert!(list.add("   ").is_err());
        assert!(list.tasks.is_empty());
        assert!(serde_json::from_str::<TodoList>("{broken").is_err());
    }
}
```

用一个独立的练习文件验证损坏 JSON：将文件内容设为 `{broken`，再执行 `add`。命令应报告解析错误，文件内容仍保持原样。文件不存在则应允许第一次新增创建文件。

## 常见错误与扩展练习

- 标题含空格时要用引号包住，否则会被拆成多个参数。
- 任务在列表中的下标会因删除而变化，通过持久化 ID 查找任务。
- 仅在文件不存在时初始化空列表。读取失败或 JSON 损坏时返回错误，避免用空列表覆盖数据。
- 示例使用直接写入，适合单进程练习。进程中断可能留下不完整文件，并行修改也可能覆盖数据。可练习先写同目录的临时文件并替换原文件，再考虑进程间锁或 SQLite。
- 尝试添加 `list --open` 筛选未完成项，再用 [clap](../常用库/clap.md)接管参数解析。给缺失文件和损坏文件编写独立的 CLI 集成测试。
