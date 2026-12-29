# Rust 调试与排错实战

待办 CLI 的 `remove <ID>` 会删除具有指定 ID 的任务。任务 ID 会随数据持久化，`Vec` 下标从零开始，并且会随着删除而改变。本篇在独立项目中故意把两者混用，练习从错误结果定位到代码，再用测试保护修复。已有的[待办 CLI](练手项目/本地待办事项CLI-1.md)使用的是正确实现。

## 1. 复现：命令成功了，删掉的却是另一条

执行 `cargo new todo-debug-demo`，进入项目目录，把下面的程序放到 `src/main.rs`。示例只保留删除相关的状态，省去了参数解析和 JSON 文件。

```rust
#[derive(Debug, PartialEq, Eq)]
struct Task {
    id: u64,
}

fn remove_task(tasks: &mut Vec<Task>, id: u64) -> Result<(), String> {
    let index = usize::try_from(id).map_err(|_| format!("任务 {id} 不存在"))?;
    if index >= tasks.len() {
        return Err(format!("任务 {id} 不存在"));
    }
    tasks.remove(index);
    Ok(())
}

fn main() {
    let mut tasks = vec![Task { id: 1 }, Task { id: 3 }, Task { id: 7 }];
    remove_task(&mut tasks, 1).expect("此示例中目标任务存在");
    let ids: Vec<_> = tasks.iter().map(|task| task.id).collect();
    println!("剩余任务 ID：{ids:?}");
}
```

执行 `cargo run`。预期留下 `[3, 7]`，实际留下 `[1, 7]`。这对应 CLI 从三条任务中执行 `remove 1` 时误删 ID 3 的情况。样本保留了存在间隔的 ID，能模拟用户曾经删除过任务的状态。

## 2. 观察：用 dbg! 对照 ID、下标与候选任务

在错误版的 `remove_task` 中，把下面的代码插到 `tasks.remove(index)` 前面：

```rust,ignore
dbg!(id, index, tasks.get(index).map(|task| task.id));
```

重新运行后，标准错误会显示请求的 `id` 为 1，计算出的 `index` 也为 1，但那个位置的任务 ID 是 `Some(3)`。问题出在查找阶段。数值转换只把 `u64` 转成了 `usize`，没有按任务 ID 搜索。

`dbg!` 会打印文件位置、表达式和值，并返回传入的值。它按值接收表达式。如果后续还要使用整个任务列表，用 `dbg!(&tasks)` 借用，避免 `dbg!(tasks)` 移走列表。调试输出写到标准错误，release 构建也会保留。定位后应移除临时探针。

## 3. 先写失败测试，固定预期行为

把以下测试追加到 `src/main.rs`，暂时保留错误实现：

```rust,ignore
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn removes_the_requested_id() {
        let mut tasks = vec![Task { id: 1 }, Task { id: 3 }, Task { id: 7 }];
        assert_eq!(remove_task(&mut tasks, 1), Ok(()));
        let ids: Vec<_> = tasks.iter().map(|task| task.id).collect();
        assert_eq!(ids, [3, 7]);
    }

    #[test]
    fn missing_id_leaves_list_unchanged() {
        let mut tasks = vec![Task { id: 1 }, Task { id: 3 }, Task { id: 7 }];
        assert_eq!(remove_task(&mut tasks, 2), Err("任务 2 不存在".into()));
        let ids: Vec<_> = tasks.iter().map(|task| task.id).collect();
        assert_eq!(ids, [1, 3, 7]);
    }
}
```

运行 `cargo test removes_the_requested_id -- --nocapture`。错误版返回了 `Ok(())`，但结果断言会失败。`--nocapture` 会直接显示测试中的调试输出。再运行 `cargo test`，第二个测试也应失败，因为 ID 2 虽然不存在，却恰好是合法下标。

## 4. 修复：先按 ID 找位置，再用下标删除

用以下代码替换整个 `remove_task`，同时去掉临时的 `dbg!`：

```rust,ignore
fn remove_task(tasks: &mut Vec<Task>, id: u64) -> Result<(), String> {
    let index = tasks
        .iter()
        .position(|task| task.id == id)
        .ok_or_else(|| format!("任务 {id} 不存在"))?;
    tasks.remove(index);
    Ok(())
}
```

`position` 返回满足条件的第一个元素下标。找不到时，`?` 会在修改列表之前返回错误。修复后执行 `cargo test`，两个用例都应通过；执行 `cargo run` 应输出 `剩余任务 ID：[3, 7]`。

真实 CLI 还需验证持久化结果。参照[待办 CLI 续篇](练手项目/本地待办事项CLI续篇-2.md)，在独立临时目录写入包含 ID 1、3、7 的 JSON，执行 `remove 1` 后读取文件，断言只剩 ID 3 和 7，且 `last_id` 仍为 7。

## 常见错误

- 只断言返回 `Ok` 或退出码为零。误删也可能报告成功，还要断言被删的是谁、剩下的是谁。
- 把修复写成 `id - 1`。只要 ID 出现空洞，或者任务顺序变化，计算结果就可能指向其他任务。
- 边改代码边改预期结果。先用失败测试记录期望，修复后让同一条断言通过。
- 在业务代码里长期留着 `dbg!`。应移除临时输出，尤其避免把真实任务标题或配置打印到日志里。

## 练习

1. 把初始列表顺序改成 ID 7、1、3，删除 ID 1，断言剩余顺序为 7、3。
2. 增加空列表用例，验证删除返回错误，并且列表仍为空。
3. 在真实 CLI 中给缺失 ID 增加回归测试。除了非零退出码，还要断言 JSON 内容逐字节保持一致。
