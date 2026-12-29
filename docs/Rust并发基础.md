# Rust 并发基础

并发指多个任务的执行可以交错推进。并行指多个任务在同一时刻执行。线程可以用来组织并发，实际是否并行及能否提速还取决于硬件、调度和任务。以下示例只用标准库，可分别放到练习项目的 `src/main.rs` 后执行 `cargo run`。

## 线程、所有权与等待

```rust
use std::thread;

fn main() {
    let numbers = vec![1_u32, 2, 3];
    let worker = thread::spawn(move || numbers.into_iter().sum::<u32>());
    assert_eq!(worker.join().expect("工作线程不应 panic"), 6);

    let numbers = [4, 5, 6];
    thread::scope(|scope| {
        let worker = scope.spawn(|| numbers.iter().sum::<u32>());
        assert_eq!(worker.join().expect("工作线程不应 panic"), 15);
    });
    assert_eq!(numbers[0], 4);
}
```

对普通 `spawn`，闭包和返回值须满足线程间传递的约束，捕获的数据也不能含有生命周期过短的引用。上面用 `move` 将拥有所有权的 `Vec` 移到后台线程。`thread::scope` 保证作用域退出前等待其中的线程，允许线程借用在整个作用域内有效的数据。`join` 会阻塞调用者，并在工作线程 panic 时返回错误。

## Channel：发送结果给数据的所有者

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::channel();
    let mut workers = Vec::new();
    for batch in [[1, 2], [3, 4]] {
        let tx = tx.clone();
        workers.push(thread::spawn(move || {
            let subtotal: i32 = batch.into_iter().sum();
            tx.send(subtotal).expect("主线程保留了接收端");
        }));
    }
    drop(tx);

    let total: i32 = rx.into_iter().sum();
    for worker in workers {
        worker.join().expect("工作线程不应 panic");
    }
    assert_eq!(total, 10);
}
```

`mpsc` 支持多个发送者、一个接收者。`recv` 和上面的迭代接收都会等待消息。所有发送端关闭并且队列排空后，接收迭代结束。多个线程的结果到达顺序可能变化，所以示例只断言合计。需要限制积压时，可了解 `sync_channel(capacity)`，它在达到容量时会阻塞发送者。

## 共享状态：Arc 与 Mutex 各负责什么

```rust
use std::{sync::{Arc, Mutex}, thread};

fn main() {
    let total = Arc::new(Mutex::new(0));
    let workers: Vec<_> = (1..=3).map(|value| {
        let total = Arc::clone(&total);
        thread::spawn(move || {
            let mut guard = total.lock().expect("互斥锁中毒");
            *guard += value;
        })
    }).collect();

    for worker in workers {
        worker.join().expect("工作线程不应 panic");
    }
    assert_eq!(*total.lock().unwrap(), 6);
}
```

`Arc` 用原子引用计数让多个线程共同拥有同一个值。`Mutex` 保护访问，锁守卫离开作用域时释放锁。锁内只做必要的共享状态更新，读取文件等耗时工作尽量在锁外完成。若线程只需返回最终结果，可以让各线程独立计算，再由调用者通过 `join` 或 channel 合并。

## Send 和 Sync

- `T: Send` 表示 `T` 可以安全地转移到另一线程。
- `T: Sync` 表示可以在线程间共享对 `T` 的共享引用，等价于 `&T: Send`。

通常由编译器根据类型的组成自动推导这两种能力。`Arc<T>` 跨线程使用仍有对 `T` 的约束。仅把 `RefCell<T>` 套进 `Arc` 并不能让跨线程借用变安全，共享可变状态可以选择合适的锁。

```rust
use std::sync::{Arc, Mutex};

fn needs_send<T: Send>() {}
fn needs_sync<T: Sync>() {}

fn main() {
    needs_send::<Vec<u32>>();
    needs_sync::<Vec<u32>>();
    needs_send::<Arc<Mutex<Vec<u32>>>>();
    needs_sync::<Arc<Mutex<Vec<u32>>>>();
}
```

## 常见错误

`Rc` 的引用计数面向单线程，以下代码会被编译器拒绝。

```compile_fail
use std::{rc::Rc, thread};

let shared = Rc::new(5);
thread::spawn(move || println!("{shared}"));
```

- 只给闭包添加 `move`，但捕获的仍是局部引用。可移动拥有所有权的值，或在满足借用规则时使用 `thread::scope`。
- 忘记关闭主线程保留的发送端，使接收循环一直等待。
- 持锁等待另一个也需要同一把锁的线程完成。应缩短锁作用域，在等待前释放锁。
- 只处理 `join` 的外层结果。若工作线程返回 `Result`，还要处理内层业务错误，如文件读取失败。

## 练习

1. 将 channel 示例扩展到三个工作线程，验证合计，不依赖消息到达顺序。
2. 将累加例子分别改成 `join` 合并和 `Arc<Mutex<_>>` 累加，对比状态由谁持有。
3. 让线程返回 `std::fs::read_to_string` 的结果。传入不存在的路径，区分工作线程 panic 与正常返回的读取错误。
