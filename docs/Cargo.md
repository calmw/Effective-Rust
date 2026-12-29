# Cargo 入门

Cargo 管理 Rust 项目的依赖、构建、运行和测试。安装 Rust 工具链后，用 `rustc --version` 和 `cargo --version` 确认工具可用。

## 创建并运行第一个项目

在放练习项目的目录执行：

```bash
cargo new cargo-demo
cd cargo-demo
cargo run
```

把生成的 `src/main.rs` 替换为下面的代码：

```rust
fn sum(values: &[i32]) -> i32 {
    values.iter().sum()
}

fn main() {
    println!("{}", sum(&[2, 3]));
}

#[cfg(test)]
mod tests {
    use super::sum;

    #[test]
    fn adds_values() {
        assert_eq!(sum(&[2, 3]), 5);
        assert_eq!(sum(&[]), 0);
    }
}
```

`cargo run` 输出 `5`，`cargo test` 执行单元测试。想创建库时使用 `cargo new --lib my-lib`，想把已有目录初始化为 package 时用 `cargo init`。

## 认识项目文件

- `Cargo.toml` 声明包名、版本、edition、依赖和构建配置。
- `Cargo.lock` 记录解析出的依赖版本，通常随项目提交，以便团队和 CI 构建时使用同一份解析结果。
- `src/main.rs` 是默认二进制入口，`src/lib.rs` 是默认库入口。一个 package 可以同时包含两者。
- `target/` 默认存放构建产物，通常由 Git 忽略。

## 开发时常用命令

- `cargo check` 快速检查能否通过编译检查，适合频繁执行。
- `cargo run -- input.txt` 构建并运行程序，将 `input.txt` 传给程序。示例程序没有读取参数，自己实现 CLI 后可用这条命令传入文件路径。
- `cargo test` 运行测试，可用 `cargo test adds_values` 按名称过滤。
- `cargo fmt` 格式化代码，`cargo clippy` 检查常见代码问题。需要在当前工具链安装对应组件。
- `cargo build --release` 构建优化后的产物，默认写入 `target/release/`。
- `cargo build --locked` 要求已有锁文件且解析结果无需更新，适合 CI。

## 添加与更新依赖

```bash
cargo add serde@1 --features derive
cargo add --dev proptest@1
cargo tree
```

第一条向 `[dependencies]` 添加 `serde` 并启用 `derive` feature。第二条向 `[dev-dependencies]` 添加测试依赖。版本要求 `"1"` 允许 Cargo 选择兼容的 1.x 版本，实际解析出的版本记录在锁文件中。用 `cargo update -p serde` 有针对性地更新锁文件，更新后运行测试并检查差异。

多个关联包可以放入同一个 workspace，一起运行 `cargo test --workspace`。依赖 `src/main.rs` 和 `src/lib.rs` 就能解决的组织问题，可以先保留单包结构。进一步阅读见 [Rust 模块如何组织](模块如何组织.md)。

## 常见问题

- **找不到 `Cargo.toml`**。切换到练习项目目录，或指定 `--manifest-path path/to/Cargo.toml`。本笔记仓库的 Markdown 示例需要放进单独的练习项目才能使用 `cargo run`。
- **库项目无法直接运行**。库可以用 `cargo test` 验证；需要运行程序时添加二进制入口。有多个二进制时用 `cargo run --bin 名称` 选择。
- **离线时无法解析依赖**。`--offline` 只能使用本地已有的依赖和索引。首次使用第三方依赖通常需要联网。

参考 [Cargo 官方指南](https://doc.rust-lang.org/cargo/guide/) 和 [cargo add 命令文档](https://doc.rust-lang.org/cargo/commands/cargo-add.html)。
