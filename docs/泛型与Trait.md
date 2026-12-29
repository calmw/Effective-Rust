# 泛型与 Trait

泛型用类型参数表达一段逻辑可以处理多种类型。Trait 描述类型提供的能力，例如比较大小、格式化显示或转换成另一种类型。以下正常示例可分别复制到 `src/main.rs` 后用 `cargo run` 运行。

## 泛型函数与泛型结构体

```rust
fn first<T>(items: &[T]) -> Option<&T> {
    items.first()
}

struct Pair<T> {
    left: T,
    right: T,
}

impl<T> Pair<T> {
    fn as_refs(&self) -> (&T, &T) {
        (&self.left, &self.right)
    }
}

fn main() {
    assert_eq!(first(&[10, 20]), Some(&10));
    assert_eq!(first(&["Rust", "Cargo"]), Some(&"Rust"));
    let pair = Pair { left: String::from("a"), right: String::from("b") };
    let (left, right) = pair.as_refs();
    assert_eq!((left.as_str(), right.as_str()), ("a", "b"));
}
```

`first` 只借用元素，所以无须给 `T` 添加约束。`Pair<T>` 两个字段共享同一个类型参数，想让它们类型不同可以声明 `Pair<L, R>`。在 `impl<T> Pair<T>` 中，前一个 `<T>` 声明参数，后一个把它用于结构体类型。

## 定义、实现与约束 Trait

```rust
use std::fmt::Display;

trait Summary {
    fn title(&self) -> &str;

    fn summary(&self) -> String {
        format!("标题：{}", self.title())
    }
}

struct Note(String);

impl Summary for Note {
    fn title(&self) -> &str {
        &self.0
    }
}

fn render<T, N>(item: &T, number: N) -> String
where
    T: Summary,
    N: Display,
{
    format!("{number}. {}", item.summary())
}

fn main() {
    let note = Note(String::from("Rust 笔记"));
    assert_eq!(render(&note, 1), "1. 标题：Rust 笔记");
}
```

`Note` 提供必需的 `title` 方法，并继承默认的 `summary` 实现。`where` 把约束列在签名后面，`T: Summary` 也可以直接写在类型参数列表里。一种类型需要同时满足两个约束时，可以写 `T: Display + Clone`。

## `impl Trait` 和 `dyn Trait`

```rust
use std::fmt::Display;

fn show(value: &impl Display) -> String {
    value.to_string()
}

fn numbers() -> impl Iterator<Item = i32> {
    [1, 2, 3].into_iter().map(|n| n * 2)
}

fn main() {
    assert_eq!(show(&42), "42");
    assert_eq!(numbers().collect::<Vec<_>>(), [2, 4, 6]);
    let items: Vec<&dyn Display> = vec![&42, &"Rust"];
    assert_eq!(items[1].to_string(), "Rust");
}
```

参数位置的 `impl Display` 允许调用者传入任意满足约束的具体类型。返回位置的 `impl Iterator` 由函数选定一个具体类型并隐藏其名称，所有返回路径都需要产生同一种具体类型。`&dyn Display` 可借用不同具体类型的值，方法在运行时动态分派，并要求该 Trait 支持这种用法。

## 常见错误

缺少约束时，编译器不能假设 `T` 支持比较：

```compile_fail
fn is_equal<T>(a: &T, b: &T) -> bool {
    a == b
}
```

给函数添加 `T: PartialEq`。选择实现逻辑所需的最小约束，调用者就能传入更多类型。

只读借用元素时，直接返回 `T` 会试图从借用的切片移出值：

```compile_fail
fn take_first<T>(items: &[T]) -> T {
    items[0]
}
```

通常返回 `Option<&T>`。如果确实要得到独立的值，可以要求 `T: Clone` 并使用 `items.first().cloned()`。

## 练习

1. 实现 `max_ref<T: Ord>(items: &[T]) -> Option<&T>`，分别用整数、字符串和空切片测试。
2. 为 `Note` 以外的类型实现 `Summary`，覆盖默认方法，并用同一个 `render` 函数验证两个类型。
3. 写一个接收 `&[&dyn Display]` 的函数，将不同种类的值转换成字符串后用逗号连接。
