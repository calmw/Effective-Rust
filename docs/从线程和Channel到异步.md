# 从线程和 channel 到 async/await

用后台任务处理工作时，先理解谁执行任务、结果如何返回，以及等待时会发生什么。下面用标准线程和 Tokio 分别演示。

建议先读 [Rust 并发基础](Rust并发基础.md)，并完成[日志分析器多线程续篇](练手项目/CLI日志分析器多线程续篇-2.md)。日志分析器处理本地文件，继续使用有界的线程并发即可。本文的异步示例用计时器模拟等待，便于观察调度行为。

## 线程与消息传递

```rust
use std::{sync::mpsc, thread};

fn main() {
    let numbers = vec![1, 2, 3];
    let (sender, receiver) = mpsc::channel();

    let worker = thread::spawn(move || {
        let total: i32 = numbers.into_iter().sum();
        sender.send(total).expect("主线程应保持接收端打开");
    });

    assert_eq!(receiver.recv().expect("后台任务应发送结果"), 6);
    worker.join().expect("后台线程不应 panic");
}
```

`move` 把示例中的数据和发送端移入闭包。`recv()` 阻塞当前线程直到收到消息，或者所有发送端都被丢弃且消息队列为空。`join()` 等待线程结束，并报告它是否 panic。

## Future、.await 和 spawn

调用 `async fn` 会构造 Future，函数体要等它被轮询才开始执行。运行时轮询任务时，Future 如果暂时无法完成，会返回 `Pending`，并在有进展的可能时通知运行时再次轮询。如果 Future 已经就绪，`.await` 会直接取到结果并继续执行。

- `let job = load_count();` 创建待执行的 Future。
- `job.await` 在当前任务中等待这个 Future，等待期间运行时可以推进其他任务。连续两次写 `load_count().await` 时，第二次调用在第一次完成之后才开始。
- `tokio::join!(a, b)` 在同一任务内并发推进两个 Future，等待两者完成，便于借用当前作用域的数据。
- `tokio::spawn(job)` 把 Future 交给 Tokio 独立调度，返回 `JoinHandle`，可稍后用 `handle.await` 取结果。任务可在单线程运行时交错执行。

新建 Cargo 项目后添加依赖，再将示例放入 `src/main.rs` 并执行 `cargo run`。

```bash
cargo add tokio@1 --features macros,rt,time,sync
```

下面每个 Tokio 示例都可以分别放进 `src/main.rs`。第一个例子用消息验证任务在主任务等待期间已经向前推进，不用比较运行耗时。

```rust,ignore
use tokio::sync::oneshot;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let (started_tx, started_rx) = oneshot::channel();
    let (resume_tx, resume_rx) = oneshot::channel();
    let job = async move {
        started_tx.send(()).unwrap();
        resume_rx.await.unwrap();
        42
    };
    let task = tokio::spawn(job);
    started_rx.await.unwrap();
    resume_tx.send(()).unwrap();
    assert_eq!(task.await.unwrap(), 42);
}
```

## 异步通道与任务返回值

当任务只需返回最终结果时，可以直接返回值并等待句柄。需要单独通知某个阶段结束，可以用 `oneshot` 发送一次消息。需要反复传递工作或进度时，可选有界的 `tokio::sync::mpsc::channel(capacity)`。队列满时 `send().await` 等待容量，给生产者施加背压。

```rust,ignore
use std::time::Duration;
use tokio::{sync::oneshot, time};

async fn load_count() -> usize {
    time::sleep(Duration::from_millis(10)).await;
    3
}

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let (sender, receiver) = oneshot::channel();
    let task = tokio::spawn(async move {
        sender.send(load_count().await).expect("接收端须保持打开");
    });

    let count = time::timeout(Duration::from_secs(2), receiver)
        .await.expect("等待结果超时")
        .expect("任务应发送结果");
    assert_eq!(count, 3);
    task.await.expect("后台任务不应 panic");
}
```

例子在等待计时器期间让出执行权。`timeout(..., receiver).await` 的外层错误表示超时，内层错误表示发送端关闭。接收端可能在超时后离开，所以实际任务应按业务需要处理 `send()` 的失败。通过句柄返回业务结果时，`JoinHandle<Result<T, E>>` 的 `.await` 会产生 `Result<Result<T, E>, JoinError>`，需要区分任务取消或 panic 与业务错误。

## 阻塞操作放在哪里

单线程运行时中，`std::thread::sleep`、标准库通道的阻塞式 `recv` 和长时间计算都会占住唯一的调度线程。多线程运行时里，它们仍会占住一个工作线程。能等待的 I/O 优先使用异步接口。必须调用阻塞 API 时，可以用 `spawn_blocking` 交给阻塞线程池，或使用有界的独立工作线程。大量 CPU 计算还需要限制并发度。

```rust,ignore
use std::sync::mpsc;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let (sender, receiver) = mpsc::channel();
    let blocking = tokio::task::spawn_blocking(move || receiver.recv());
    // 主任务可以在阻塞操作等待消息时继续运行。
    sender.send(21).unwrap();
    assert_eq!(blocking.await.unwrap().unwrap(), 21);
}
```

实际项目中也要避免持有普通 `Mutex` 的守卫跨越 `.await`。通常可以在一个短作用域内读取或更新共享数据，释放锁后再等待 I/O。

## 超时之后，要不要取消任务

超时只约束传给 `timeout` 的等待对象。直接包住一个独立 Future，超时后该 Future 会被丢弃，已执行的外部操作不会因此回滚。包住 channel 接收端时，发送消息的后台任务可能仍在运行。丢弃 Tokio 的 `JoinHandle` 会分离任务，所以若需在超时后取消任务，可以把 `&mut handle` 传给 `timeout`，超时后 `abort` 并等待取消完成。

```rust,ignore
use std::{future, time::Duration};
use tokio::time::timeout;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let mut task = tokio::spawn(future::pending::<()>());
    assert!(timeout(Duration::from_millis(10), &mut task).await.is_err());
    task.abort();
    assert!(task.await.unwrap_err().is_cancelled());
}
```

普通异步任务在让出执行权时才能响应取消。已开始执行的 `spawn_blocking` 工作通常无法通过 `abort` 中止。有收尾要求的服务可设计显式关闭信号，让任务自行完成必要处理。

## 常见错误

- 在线程中借用即将释放的局部变量。通常用 `move` 转移数据的所有权；明确需要借用时可以了解 `thread::scope`。
- 忘记丢弃发送端，导致等待通道关闭的循环迟迟不能结束。包括克隆出来的发送端在内，所有发送端都关闭后才会结束。
- 在异步任务中使用 `std::thread::sleep` 或阻塞版 `recv()`。计时用 `tokio::time::sleep`，等待消息用异步通道。
- 以为等待超时就会停止后台任务。示例的 `timeout` 只包住接收操作。实际应用中，应明确超时后是否取消任务，并按需要使用任务句柄或协作式取消。
- 把 `spawn` 的 `'static` 约束理解成任务必须永远运行。它要求任务不依赖短生命周期的外部借用。可用 `async move` 移入拥有所有权的值，注意移动一个短生命周期的引用仍无法满足约束。Tokio 的 `spawn` 还要求 Future 和返回值满足 `Send`。

## 练习

1. 启动两个标准线程，让它们发送各自的统计结果，验证总数并观察消息顺序。
2. 让 Tokio 示例的发送端提前退出，分别处理通道关闭和超时。
3. 用有界的 Tokio `mpsc` 通道发送多条进度消息，观察消费者慢时发送端如何等待。
4. 把第一个 Tokio 示例改成不用 `spawn`，用 `tokio::join!` 同时推进工作 Future 和负责握手的 Future。
5. 对比 `timeout(duration, &mut task)` 和 `timeout(duration, task)`。前者超时后还持有句柄，可以继续等待或取消。将后台任务改为稍后发出一条消息，通过接收端验证后者超时后任务仍能继续执行。

参考 [Tokio 的任务教程](https://tokio.rs/tokio/tutorial/spawning)、[JoinHandle 文档](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html)和 [timeout 文档](https://docs.rs/tokio/latest/tokio/time/fn.timeout.html)。
