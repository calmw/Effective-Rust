# 从线程和 channel 到 async/await

用后台任务处理工作时，先理解谁执行任务、结果如何返回，以及等待时会发生什么。下面用标准线程和 Tokio 分别演示。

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

## async 函数与运行时

调用 `async fn` 会得到 Future。运行时轮询 Future，遇到尚未就绪的 `.await` 时可以先推进其他任务。单独写 `.await` 不会自动启动一个并发任务。

新建 Cargo 项目后添加依赖，再将示例放入 `src/main.rs` 并执行 `cargo run`。

```bash
cargo add tokio@1 --features macros,rt,time,sync
```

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

这个运行时只使用一个调度线程。示例在计时器等待期间让出执行权。对大量并发 I/O 任务，可以使用异步客户端。CPU 密集型工作或必须调用的阻塞 API 应放到独立线程或 `spawn_blocking`，避免长时间占用异步调度线程。

## 常见错误

- 在线程中借用即将释放的局部变量。通常用 `move` 转移数据的所有权；明确需要借用时可以了解 `thread::scope`。
- 忘记丢弃发送端，导致等待通道关闭的循环迟迟不能结束。包括克隆出来的发送端在内，所有发送端都关闭后才会结束。
- 在异步任务中使用 `std::thread::sleep` 或阻塞版 `recv()`。计时用 `tokio::time::sleep`，等待消息用异步通道。
- 以为等待超时就会停止后台任务。示例的 `timeout` 只包住接收操作。实际应用中，应明确超时后是否取消任务，并按需要使用任务句柄或协作式取消。

## 练习

1. 启动两个标准线程，让它们发送各自的统计结果，验证总数并观察消息顺序。
2. 让 Tokio 示例的发送端提前退出，分别处理通道关闭和超时。
3. 用有界的 Tokio `mpsc` 通道发送多条进度消息，观察消费者慢时发送端如何等待。
