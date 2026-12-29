# Rust 测试入门

先用 `cargo new --lib score_card` 创建一个练习项目，再进入项目目录。下面三个示例组成同一个项目，完成后执行 `cargo test`。

## 单元测试

单元测试可以与被测函数放在同一个模块，覆盖小范围行为。将以下代码放入 `src/lib.rs`：

```rust
/// 判断分数是否达到及格线。
pub fn passed(score: u32) -> Result<bool, &'static str> {
    if score > 100 {
        return Err("分数必须在 0 到 100 之间");
    }
    Ok(score >= 60)
}

#[cfg(test)]
mod tests {
    use super::passed;

    #[test]
    fn checks_the_pass_boundary() {
        assert_eq!(passed(59), Ok(false));
        assert_eq!(passed(60), Ok(true));
    }

    #[test]
    fn rejects_scores_above_100() {
        assert_eq!(passed(101), Err("分数必须在 0 到 100 之间"));
    }
}
```

`#[test]` 标记测试函数。`#[cfg(test)]` 让测试模块只在测试配置下编译。用 `assert!(condition)` 验证布尔条件，用 `assert_eq!(actual, expected)` 检查具体结果。检查完整的 `Err` 可以区分不同的失败原因。

## 集成测试

在项目根目录下创建 `tests/scoring.rs`。集成测试像外部调用者一样使用库的公共接口，适合验证多个模块组合后的行为。

```rust
use score_card::passed;

#[test]
fn accepts_a_perfect_score() -> Result<(), &'static str> {
    assert!(passed(100)?);
    Ok(())
}
```

这个测试返回 `Result`，所以可以用 `?` 传播意外错误。返回 `Err` 会让测试失败。

## 文档测试

在 `src/lib.rs` 中，把以下片段附加在现有的 `/// 判断分数是否达到及格线。` 后面，紧接在 `pub fn passed` 前。这样读者看到的用法也会随库代码一起验证。

````text
///
/// ```
/// use score_card::passed;
///
/// assert_eq!(passed(60), Ok(true));
/// ```
````

项目完成后有两个单元测试、一个集成测试和一个文档测试。可用以下命令按范围运行：

```bash
cargo test
cargo test --lib
cargo test --test scoring
cargo test --doc
cargo test checks_the_pass_boundary
```

## 常见错误

- 忘记 `#[test]`。普通函数不会被自动执行，怀疑某个用例未运行时可用 `cargo test -- --list` 查看。
- 集成测试尝试导入私有函数。私有逻辑可在所在模块的单元测试中验证，集成测试通过公共 API 断言结果。
- 对预期错误调用 `unwrap()`，导致测试提前 panic。用 `assert_eq!` 或 `matches!` 直接验证 `Err`。只有当 panic 本身是约定行为时才用 `#[should_panic]`。
- 依赖测试顺序或共用同一个临时文件。测试可能并行执行，让每个用例建立自己的输入，并隔离路径和状态。

## 练习

1. 增加 `0`、`100` 和 `u32::MAX` 三个边界用例，解释它们分别应该返回什么。
2. 故意把及格条件改成 `score > 60`，执行 `cargo test`，观察哪个断言失败后恢复原实现。
3. 为错误输入添加文档示例，并用一个集成测试验证多笔分数里有多少人及格。
