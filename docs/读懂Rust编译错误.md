# 读懂 Rust 编译错误

做练习时用 `cargo check` 快速检查。优先读第一条有明确位置的错误，修正后再检查。后面的诊断有时会随着第一处修复一起消失。

1. 看 `error[E...]` 和 `文件:行:列`，定位编译器发现问题的位置。
2. 读代码下方的标注。遇到借用错误时，找出借用开始、冲突和最后使用的位置。
3. 用 `rustc --explain E0382` 查阅错误的完整解释，再按程序本来要做的事选修法。

下面的正常示例可分别复制到 `src/main.rs` 运行。标记为 `compile_fail` 的例子可单独复制后用 `cargo check` 观察诊断。

## E0308：类型不匹配

```compile_fail,E0308
fn accepts_port(port: u16) { let _ = port; }
accepts_port("8080");
```

看 `expected u16, found &str`。如果数据来自文本输入，要先解析并处理失败。

```rust
use std::num::ParseIntError;

fn port(input: &str) -> Result<u16, ParseIntError> {
    input.trim().parse()
}

fn main() {
    assert_eq!(port(" 8080 "), Ok(8080));
    assert!(port("70000").is_err());
}
```

## E0382：值移动后又被使用

```compile_fail,E0382
let title = String::from("Rust");
let saved = title;
println!("{title} {saved}");
```

如果只需要读取，用借用。如果需要交出所有权，后续使用接手这个值的新绑定。如果两处都要独立拥有内容，再显式调用 `clone()`。

```rust
fn length(title: &str) -> usize { title.len() }

fn main() {
    let title = String::from("Rust");
    assert_eq!(length(&title), 4);
    assert_eq!(title, "Rust");
}
```

## E0502：共享借用与可变借用冲突

```compile_fail,E0502
let mut text = String::from("Rust");
let prefix = &text[..2];
text.push('!');
println!("{prefix}");
```

如果只需要先读取再修改，把读取提前，让借用在修改前结束。如果需要保留修改前的快照，可以把切片转成独立的 `String`。

```rust
fn main() {
    let mut text = String::from("Rust");
    let prefix = &text[..2];
    assert_eq!(prefix, "Ru");
    text.push('!');
    assert_eq!(text, "Rust!");
}
```

## 常见错误：缺少类型线索

```compile_fail
let values = (1..4).collect();
```

`collect` 可以构造不同的集合。通过 `let values: Vec<_> = (1..4).collect();` 指明目标，也可以写 `collect::<Vec<_>>()`。

## 练习

1. 将端口解析改成接收 `String`，分别实现借用和转移所有权的版本，预测调用者何时还能读原变量。
2. 写一个先借用列表首项、再向列表追加元素的失败示例。分别通过提前读取和复制所需数据修复它。
3. 用同一个区间分别收集到 `Vec<_>` 和 `HashSet<_>`，检查两者的用途。
