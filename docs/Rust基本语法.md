# Rust 基本语法

用 `cargo new syntax-demo` 创建练习项目。将每段正常示例分别放入 `src/main.rs`，在项目目录执行 `cargo run`。

## 变量、类型与可变性

```rust
fn main() {
    let score: u32 = 85;
    let mut bonus = 0;
    bonus += 5;
    let passed: bool = score + bonus >= 60;
    let label: &str = "期末成绩";
    let mark: char = '优';
    let record = (label, score + bonus, mark);
    assert!(passed);
    assert_eq!(record.1, 90);
}
```

`let` 绑定变量，`mut` 允许重新赋值。`u32` 是无符号整数，`f64` 是浮点数，`bool` 表示真假，单引号中的 `char` 表示一个 Unicode 标量值。元组按位置存放不同类型。数组 `[T; N]` 的长度固定，`Vec<T>` 可以增减元素。

## 函数、表达式与循环

```rust
fn average(scores: &[u32]) -> Option<f64> {
    if scores.is_empty() {
        return None;
    }
    let mut total = 0.0;
    for &score in scores {
        total += f64::from(score);
    }
    Some(total / scores.len() as f64)
}

fn main() {
    let mut scores = vec![70, 80];
    scores.push(90);
    assert_eq!(average(&scores), Some(80.0));
    assert_eq!(average(&[]), None);

    let label = if scores.len() >= 3 { "已收齐" } else { "待补充" };
    assert_eq!(label, "已收齐");
}
```

`&[u32]` 借用一段连续的成绩数据。函数体末尾的表达式提供返回值，`return` 可以提前返回。这里用 `Option` 表示空列表没有平均值。需要重复直到某个条件成立时，可使用 `while`；未知循环次数且由内部条件退出时，可用 `loop` 和 `break`。

## 常见错误

变量默认不可变。需要累加时用 `let mut total`。

```compile_fail
let total = 0;
total += 1;
```

返回表达式后多写了分号，函数体就无法返回声明的类型。

```compile_fail
fn double(n: i32) -> i32 {
    n * 2;
}
```

两个 `if` 分支用于产生一个值时，需要兼容的结果类型。整数除法会丢掉小数部分，算平均分时应先转换为浮点数。

## 练习

1. 用循环统计及格人数，测试空列表和恰好 60 分的情况。
2. 写一个返回最高分的函数，用 `Option<u32>` 表达空列表。
3. 分别计算 `5 / 2` 和 `5.0 / 2.0`，用断言确认结果。
