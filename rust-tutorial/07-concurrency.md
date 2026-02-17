# 并发与异步

> Rust 的并发安全是编译时保证的，让你"无畏并发"

## 目录

- [1. 并发基础](#1-并发基础)
- [2. 线程 (Thread)](#2-线程-thread)
- [3. 消息传递 (Channel)](#3-消息传递-channel)
- [4. 共享状态](#4-共享状态)
- [5. Send 和 Sync](#5-send-和-sync)
- [6. 异步基础](#6-异步基础)
- [7. async/await 详解](#7-asyncawait-详解)
- [8. Tokio 入门](#8-tokio-入门)
- [9. 异步模式](#9-异步模式)
- [10. 并行迭代 (Rayon)](#10-并行迭代-rayon)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. 并发基础

### 并发 vs 并行

```
并发 (Concurrency)：
- 多个任务交替执行
- 可以在单核 CPU 上实现
- 关注任务的组织结构

并行 (Parallelism)：
- 多个任务同时执行
- 需要多核 CPU
- 关注性能提升
```

### Rust 的并发优势

```rust
// 编译时防止数据竞争
// 不会有：
// - 数据竞争 (data race)
// - 悬垂指针 (dangling pointer)
// - 空指针 (null pointer)

// TypeScript/JavaScript
// 单线程事件循环，通过异步处理并发

// Rust
// - 真正的多线程
// - 编译时保证内存安全
// - 零成本抽象
```

### 并发模型选择

| 模型 | 适用场景 | Rust 实现 |
|------|----------|-----------|
| 线程 | CPU 密集型 | `std::thread` |
| 消息传递 | 解耦的并发任务 | `std::sync::mpsc` |
| 共享状态 | 需要共享数据 | `Mutex`, `RwLock` |
| 异步 | IO 密集型 | `async/await`, `tokio` |
| 并行迭代 | 数据并行 | `rayon` |

---

## 2. 线程 (Thread)

### 创建线程

```rust
use std::thread;
use std::time::Duration;

// 创建新线程
let handle = thread::spawn(|| {
    for i in 1..10 {
        println!("hi number {} from the spawned thread!", i);
        thread::sleep(Duration::from_millis(1));
    }
});

// 主线程工作
for i in 1..5 {
    println!("hi number {} from the main thread!", i);
    thread::sleep(Duration::from_millis(1));
}

// 等待线程完成
handle.join().unwrap();
```

### move 闭包

```rust
use std::thread;

let v = vec![1, 2, 3];

// ❌ 闭包可能超出 v 的生命周期
// let handle = thread::spawn(|| {
//     println!("Here's a vector: {:?}", v);
// });

// ✅ 使用 move 转移所有权
let handle = thread::spawn(move || {
    println!("Here's a vector: {:?}", v);
});

// v 已经移动到线程中，这里不能再使用
// println!("{:?}", v);  // 错误

handle.join().unwrap();
```

### 线程返回值

```rust
use std::thread;

let handle = thread::spawn(|| {
    // 做一些计算
    let sum: i32 = (1..=100).sum();
    sum  // 返回结果
});

// 获取返回值
let result = handle.join().unwrap();
println!("Sum: {}", result);  // Sum: 5050
```

### 线程 Builder

```rust
use std::thread;

let builder = thread::Builder::new()
    .name("worker-1".into())
    .stack_size(32 * 1024);  // 32KB 栈

let handle = builder.spawn(|| {
    println!("Thread name: {:?}", thread::current().name());
}).unwrap();

handle.join().unwrap();
```

### 作用域线程 (Scoped Threads)

```rust
use std::thread;

let mut data = vec![1, 2, 3, 4, 5];

// 作用域线程可以借用局部变量
thread::scope(|s| {
    s.spawn(|| {
        println!("First three: {:?}", &data[..3]);
    });

    s.spawn(|| {
        println!("Last two: {:?}", &data[3..]);
    });
});  // 所有线程在这里完成

// data 仍然有效
println!("All data: {:?}", data);
```

---

## 3. 消息传递 (Channel)

### 基本用法

```rust
use std::sync::mpsc;  // multiple producer, single consumer
use std::thread;

// 创建通道
let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    let val = String::from("hi");
    tx.send(val).unwrap();
    // val 已经移动，不能再使用
});

// 接收消息
let received = rx.recv().unwrap();
println!("Got: {}", received);
```

### 多个生产者

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

// 克隆发送端
let tx1 = tx.clone();
thread::spawn(move || {
    tx1.send("from thread 1").unwrap();
});

let tx2 = tx.clone();
thread::spawn(move || {
    tx2.send("from thread 2").unwrap();
});

// 原始发送端
thread::spawn(move || {
    tx.send("from thread 3").unwrap();
});

// 接收所有消息
for _ in 0..3 {
    println!("{}", rx.recv().unwrap());
}
```

### 迭代接收

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    let vals = vec!["hi", "from", "the", "thread"];

    for val in vals {
        tx.send(val).unwrap();
        thread::sleep(Duration::from_millis(200));
    }
    // tx 离开作用域，通道关闭
});

// 迭代接收直到通道关闭
for received in rx {
    println!("Got: {}", received);
}
```

### 同步通道

```rust
use std::sync::mpsc;
use std::thread;

// 同步通道：有界缓冲区
let (tx, rx) = mpsc::sync_channel(2);  // 缓冲区大小为 2

thread::spawn(move || {
    tx.send(1).unwrap();
    tx.send(2).unwrap();
    // 第三次发送会阻塞，直到接收者取走一个
    tx.send(3).unwrap();
});

println!("{}", rx.recv().unwrap());
println!("{}", rx.recv().unwrap());
println!("{}", rx.recv().unwrap());
```

### try_recv 非阻塞接收

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    thread::sleep(Duration::from_secs(1));
    tx.send("delayed message").unwrap();
});

// 非阻塞尝试接收
loop {
    match rx.try_recv() {
        Ok(msg) => {
            println!("Got: {}", msg);
            break;
        }
        Err(mpsc::TryRecvError::Empty) => {
            println!("No message yet...");
            thread::sleep(Duration::from_millis(200));
        }
        Err(mpsc::TryRecvError::Disconnected) => {
            println!("Channel closed");
            break;
        }
    }
}
```

---

## 4. 共享状态

### Mutex

```rust
use std::sync::Mutex;

let m = Mutex::new(5);

{
    let mut num = m.lock().unwrap();
    *num = 6;
}  // lock 自动释放

println!("m = {:?}", m);  // m = Mutex { data: 6, poisoned: false }
```

### Arc + Mutex 跨线程共享

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("Result: {}", *counter.lock().unwrap());  // Result: 10
```

### RwLock 读写锁

```rust
use std::sync::{Arc, RwLock};
use std::thread;

let data = Arc::new(RwLock::new(vec![1, 2, 3]));

// 多个读取者可以同时持有读锁
let readers: Vec<_> = (0..3).map(|_| {
    let data = Arc::clone(&data);
    thread::spawn(move || {
        let r = data.read().unwrap();
        println!("Read: {:?}", *r);
    })
}).collect();

// 等待读取完成
for r in readers {
    r.join().unwrap();
}

// 写入需要独占锁
{
    let mut w = data.write().unwrap();
    w.push(4);
}

println!("Final: {:?}", *data.read().unwrap());
```

### Atomic 原子类型

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

let counter = Arc::new(AtomicUsize::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        for _ in 0..1000 {
            counter.fetch_add(1, Ordering::SeqCst);
        }
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("Result: {}", counter.load(Ordering::SeqCst));  // 10000
```

### Barrier 屏障

```rust
use std::sync::{Arc, Barrier};
use std::thread;

let barrier = Arc::new(Barrier::new(3));

let handles: Vec<_> = (0..3).map(|i| {
    let barrier = Arc::clone(&barrier);
    thread::spawn(move || {
        println!("Thread {} before barrier", i);
        barrier.wait();
        println!("Thread {} after barrier", i);
    })
}).collect();

for handle in handles {
    handle.join().unwrap();
}

// 输出：
// Thread 0 before barrier
// Thread 1 before barrier
// Thread 2 before barrier
// (所有线程同时继续)
// Thread 0 after barrier
// Thread 1 after barrier
// Thread 2 after barrier
```

### Condvar 条件变量

```rust
use std::sync::{Arc, Mutex, Condvar};
use std::thread;

let pair = Arc::new((Mutex::new(false), Condvar::new()));

// 等待者
let pair2 = Arc::clone(&pair);
let waiter = thread::spawn(move || {
    let (lock, cvar) = &*pair2;
    let mut started = lock.lock().unwrap();
    while !*started {
        started = cvar.wait(started).unwrap();
    }
    println!("Waiter: condition is true!");
});

// 通知者
thread::sleep(std::time::Duration::from_secs(1));
let (lock, cvar) = &*pair;
{
    let mut started = lock.lock().unwrap();
    *started = true;
}
cvar.notify_one();

waiter.join().unwrap();
```

---

## 5. Send 和 Sync

### Send Trait

```rust
// Send：类型可以在线程间转移所有权

// 大多数类型都是 Send
// ✅ i32, String, Vec<T>, Box<T>

// ❌ 不是 Send 的类型
// - Rc<T>: 非原子引用计数
// - *const T, *mut T: 裸指针

use std::rc::Rc;
use std::thread;

let rc = Rc::new(5);
// thread::spawn(move || {
//     println!("{}", rc);  // 编译错误：Rc<i32> cannot be sent between threads
// });

// ✅ 使用 Arc 替代
use std::sync::Arc;
let arc = Arc::new(5);
thread::spawn(move || {
    println!("{}", arc);  // ✅
});
```

### Sync Trait

```rust
// Sync：类型可以在线程间共享引用
// T 是 Sync 意味着 &T 是 Send

// 大多数类型都是 Sync
// ✅ i32, String, Vec<T>, Mutex<T>

// ❌ 不是 Sync 的类型
// - Rc<T>: 非原子引用计数
// - RefCell<T>: 非线程安全的运行时借用检查
// - Cell<T>: 非线程安全的内部可变性

use std::cell::RefCell;
use std::sync::Arc;
use std::thread;

// ❌ RefCell 不是 Sync
// let data = Arc::new(RefCell::new(5));
// thread::spawn(move || {
//     *data.borrow_mut() = 6;  // 编译错误
// });

// ✅ 使用 Mutex 替代
use std::sync::Mutex;
let data = Arc::new(Mutex::new(5));
thread::spawn(move || {
    *data.lock().unwrap() = 6;  // ✅
});
```

### 手动实现 Send/Sync

```rust
// 通常不需要手动实现，编译器会自动派生

// 如果确实需要（通常是 FFI 或底层代码）：
struct MyType {
    data: *mut i32,  // 裸指针默认不是 Send/Sync
}

// ⚠️ 危险！只有在你确保安全时才这样做
unsafe impl Send for MyType {}
unsafe impl Sync for MyType {}
```

---

## 6. 异步基础

### 为什么需要异步

```rust
// 同步 IO：线程阻塞等待
fn sync_fetch(url: &str) -> String {
    // 线程在这里等待网络响应
    // 不能做其他事情
    reqwest::blocking::get(url).unwrap().text().unwrap()
}

// 异步 IO：非阻塞等待
async fn async_fetch(url: &str) -> String {
    // 等待时可以让出控制权
    // 运行时可以执行其他任务
    reqwest::get(url).await.unwrap().text().await.unwrap()
}

// 异步的优势：
// - 单线程可以处理大量 IO 操作
// - 避免线程创建和切换的开销
// - 适合 IO 密集型应用（网络、文件）
```

### Future Trait

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// Future 是异步计算的核心抽象
pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),    // 完成
    Pending,     // 未完成，稍后再试
}

// async fn 会被编译成实现 Future 的类型
async fn hello() -> String {
    String::from("hello")
}

// 等价于
fn hello_expanded() -> impl Future<Output = String> {
    async { String::from("hello") }
}
```

### 执行器 (Executor)

```rust
// Future 本身不做任何事情
// 需要执行器来驱动它

// 最简单的执行器：block_on
use futures::executor::block_on;

async fn hello() -> String {
    String::from("Hello, async!")
}

fn main() {
    let future = hello();
    let result = block_on(future);  // 阻塞当前线程直到完成
    println!("{}", result);
}
```

---

## 7. async/await 详解

### 基本语法

```rust
// 定义异步函数
async fn fetch_data() -> String {
    // 异步操作
    String::from("data")
}

// 等待异步结果
async fn process() {
    let data = fetch_data().await;  // .await 等待结果
    println!("{}", data);
}

// 异步块
async fn example() {
    let future = async {
        // 异步代码
        42
    };
    let result = future.await;
}
```

### 顺序执行 vs 并发执行

```rust
use tokio::time::{sleep, Duration};

async fn task(name: &str, duration: u64) -> String {
    sleep(Duration::from_secs(duration)).await;
    format!("{} done", name)
}

// 顺序执行：总时间 = 3秒
async fn sequential() {
    let a = task("A", 1).await;  // 等待 1 秒
    let b = task("B", 2).await;  // 再等待 2 秒
    println!("{}, {}", a, b);
}

// 并发执行：总时间 = 2秒（最长的那个）
async fn concurrent() {
    let (a, b) = tokio::join!(
        task("A", 1),
        task("B", 2),
    );
    println!("{}, {}", a, b);
}
```

### select! 竞争执行

```rust
use tokio::select;
use tokio::time::{sleep, Duration};

async fn race() {
    select! {
        _ = sleep(Duration::from_secs(1)) => {
            println!("1 second elapsed");
        }
        _ = sleep(Duration::from_secs(2)) => {
            println!("2 seconds elapsed");  // 不会执行
        }
    }
    // 第一个完成的分支被执行，其他被取消
}
```

### 异步循环

```rust
async fn process_items(items: Vec<String>) {
    for item in items {
        process_item(&item).await;
    }
}

// 并发处理
async fn process_items_concurrent(items: Vec<String>) {
    let futures: Vec<_> = items
        .iter()
        .map(|item| process_item(item))
        .collect();

    futures::future::join_all(futures).await;
}
```

---

## 8. Tokio 入门

### 设置 Tokio

```toml
# Cargo.toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

### Tokio Runtime

```rust
// 方法 1：宏
#[tokio::main]
async fn main() {
    println!("Hello, Tokio!");
}

// 等价于
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        println!("Hello, Tokio!");
    });
}

// 方法 2：手动创建运行时
fn main() {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    rt.block_on(async {
        // 异步代码
    });
}
```

### spawn 创建任务

```rust
use tokio::task;

#[tokio::main]
async fn main() {
    // 创建并发任务
    let handle = task::spawn(async {
        // 在后台执行
        expensive_computation().await
    });

    // 做其他事情...

    // 等待结果
    let result = handle.await.unwrap();
}
```

### Tokio Channel

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // 创建通道
    let (tx, mut rx) = mpsc::channel(32);

    // 发送任务
    tokio::spawn(async move {
        tx.send("hello").await.unwrap();
        tx.send("world").await.unwrap();
    });

    // 接收
    while let Some(message) = rx.recv().await {
        println!("Got: {}", message);
    }
}

// 其他通道类型
// - tokio::sync::oneshot: 一次性发送
// - tokio::sync::broadcast: 多生产者多消费者
// - tokio::sync::watch: 单生产者多消费者，只保留最新值
```

### Tokio Mutex

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

#[tokio::main]
async fn main() {
    let data = Arc::new(Mutex::new(0));

    let mut handles = vec![];

    for _ in 0..10 {
        let data = Arc::clone(&data);
        handles.push(tokio::spawn(async move {
            let mut guard = data.lock().await;  // 异步锁
            *guard += 1;
        }));
    }

    for handle in handles {
        handle.await.unwrap();
    }

    println!("Result: {}", *data.lock().await);
}
```

### Tokio IO

```rust
use tokio::fs::File;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // 异步写文件
    let mut file = File::create("foo.txt").await?;
    file.write_all(b"Hello, Tokio!").await?;

    // 异步读文件
    let mut file = File::open("foo.txt").await?;
    let mut contents = String::new();
    file.read_to_string(&mut contents).await?;
    println!("{}", contents);

    Ok(())
}
```

---

## 9. 异步模式

### 超时

```rust
use tokio::time::{timeout, Duration};

async fn fetch_with_timeout() -> Result<String, &'static str> {
    let result = timeout(Duration::from_secs(5), fetch_data()).await;

    match result {
        Ok(data) => Ok(data),
        Err(_) => Err("Request timed out"),
    }
}
```

### 重试

```rust
async fn fetch_with_retry(max_retries: usize) -> Result<String, &'static str> {
    let mut retries = 0;

    loop {
        match fetch_data().await {
            Ok(data) => return Ok(data),
            Err(e) if retries < max_retries => {
                retries += 1;
                println!("Retry {} of {}", retries, max_retries);
                tokio::time::sleep(Duration::from_secs(1)).await;
            }
            Err(e) => return Err(e),
        }
    }
}
```

### 并发限制

```rust
use tokio::sync::Semaphore;
use std::sync::Arc;

async fn limited_concurrent_requests(urls: Vec<String>) {
    let semaphore = Arc::new(Semaphore::new(10));  // 最多 10 个并发

    let mut handles = vec![];

    for url in urls {
        let permit = semaphore.clone().acquire_owned().await.unwrap();
        handles.push(tokio::spawn(async move {
            let result = fetch(&url).await;
            drop(permit);  // 释放许可
            result
        }));
    }

    for handle in handles {
        handle.await.unwrap();
    }
}
```

### 优雅关闭

```rust
use tokio::signal;

#[tokio::main]
async fn main() {
    let (shutdown_tx, mut shutdown_rx) = tokio::sync::broadcast::channel(1);

    // 启动工作任务
    let worker_handle = tokio::spawn(async move {
        loop {
            tokio::select! {
                _ = shutdown_rx.recv() => {
                    println!("Worker shutting down...");
                    break;
                }
                _ = do_work() => {
                    // 继续工作
                }
            }
        }
    });

    // 等待 Ctrl+C
    signal::ctrl_c().await.unwrap();
    println!("Shutdown signal received");

    // 发送关闭信号
    let _ = shutdown_tx.send(());

    // 等待工作完成
    worker_handle.await.unwrap();
    println!("Shutdown complete");
}
```

---

## 10. 并行迭代 (Rayon)

### 设置 Rayon

```toml
# Cargo.toml
[dependencies]
rayon = "1.8"
```

### 并行迭代器

```rust
use rayon::prelude::*;

fn main() {
    let numbers: Vec<i32> = (0..1000).collect();

    // 并行 map
    let squares: Vec<i32> = numbers
        .par_iter()  // 并行迭代器
        .map(|x| x * x)
        .collect();

    // 并行 filter
    let evens: Vec<i32> = numbers
        .par_iter()
        .filter(|&&x| x % 2 == 0)
        .cloned()
        .collect();

    // 并行 reduce
    let sum: i32 = numbers
        .par_iter()
        .sum();

    println!("Sum: {}", sum);
}
```

### 并行排序

```rust
use rayon::prelude::*;

fn main() {
    let mut data: Vec<i32> = (0..10000).rev().collect();

    // 并行排序
    data.par_sort();

    // 并行不稳定排序（更快）
    data.par_sort_unstable();
}
```

### 并行 for_each

```rust
use rayon::prelude::*;

fn main() {
    let items = vec!["a", "b", "c", "d", "e"];

    items.par_iter().for_each(|item| {
        println!("Processing: {}", item);
        // 每个项目在不同线程处理
    });
}
```

### 自定义线程池

```rust
use rayon::ThreadPoolBuilder;

fn main() {
    let pool = ThreadPoolBuilder::new()
        .num_threads(4)
        .build()
        .unwrap();

    pool.install(|| {
        // 在这个闭包内的 Rayon 操作使用自定义线程池
        let sum: i32 = (0..1000)
            .into_par_iter()
            .sum();
        println!("Sum: {}", sum);
    });
}
```

---

## Pitfalls 陷阱

### 陷阱 1：async 函数中的阻塞操作

```rust
// ❌ 在 async 中调用阻塞操作
async fn bad() {
    std::thread::sleep(Duration::from_secs(1));  // 阻塞整个线程！
    std::fs::read_to_string("file.txt").unwrap();  // 阻塞！
}

// ✅ 使用异步版本
async fn good() {
    tokio::time::sleep(Duration::from_secs(1)).await;
    tokio::fs::read_to_string("file.txt").await.unwrap();
}

// ✅ 或者用 spawn_blocking 处理 CPU 密集型
async fn cpu_intensive() {
    let result = tokio::task::spawn_blocking(|| {
        // CPU 密集型计算
        heavy_computation()
    }).await.unwrap();
}
```

### 陷阱 2：忘记 .await

```rust
// ❌ 忘记 await，Future 不会执行
async fn example() {
    let future = fetch_data();  // Future 创建了但没执行
    // future 在这里被丢弃，什么都没发生
}

// ✅ 记得 await
async fn example() {
    let data = fetch_data().await;  // 执行并等待结果
}
```

### 陷阱 3：Mutex guard 跨 await

```rust
use std::sync::Mutex;

// ❌ 标准 Mutex guard 不能跨 await
async fn bad(data: &Mutex<i32>) {
    let guard = data.lock().unwrap();
    some_async_operation().await;  // 编译错误！
    *guard += 1;
}

// ✅ 使用 tokio::sync::Mutex
use tokio::sync::Mutex;

async fn good(data: &Mutex<i32>) {
    let mut guard = data.lock().await;
    some_async_operation().await;
    *guard += 1;
}

// ✅ 或者在 await 前释放 guard
async fn also_good(data: &std::sync::Mutex<i32>) {
    {
        let mut guard = data.lock().unwrap();
        *guard += 1;
    }  // guard 在这里释放
    some_async_operation().await;
}
```

### 陷阱 4：死锁

```rust
use std::sync::Mutex;

// ❌ 同一线程重复获取锁
fn deadlock() {
    let m = Mutex::new(5);
    let _a = m.lock().unwrap();
    let _b = m.lock().unwrap();  // 死锁！
}

// ❌ 多个锁的顺序不一致
fn cross_deadlock() {
    let m1 = Mutex::new(1);
    let m2 = Mutex::new(2);

    // 线程 1
    let a = m1.lock().unwrap();
    let b = m2.lock().unwrap();

    // 线程 2（顺序相反）
    let b = m2.lock().unwrap();
    let a = m1.lock().unwrap();  // 可能死锁！
}

// ✅ 总是按相同顺序获取锁
// ✅ 使用 try_lock 避免死锁
// ✅ 使用消息传递代替共享状态
```

### 陷阱 5：Future 未 Send

```rust
use std::rc::Rc;

// ❌ 使用了 !Send 类型
async fn bad() {
    let rc = Rc::new(5);
    some_async_op().await;
    println!("{}", rc);  // rc 跨越了 await 点
}

// 这个 Future 不能用于多线程运行时
// tokio::spawn(bad());  // 编译错误！

// ✅ 使用 Send 类型
async fn good() {
    let arc = Arc::new(5);
    some_async_op().await;
    println!("{}", arc);
}
```

### 陷阱 6：忘记 join 线程

```rust
use std::thread;

// ❌ 主线程可能在子线程完成前退出
fn bad() {
    thread::spawn(|| {
        println!("Hello from thread");
    });
    // 程序可能在这里退出
}

// ✅ 等待线程完成
fn good() {
    let handle = thread::spawn(|| {
        println!("Hello from thread");
    });
    handle.join().unwrap();  // 等待完成
}
```

### 陷阱 7：过度使用 Arc<Mutex<T>>

```rust
// ❌ 到处使用 Arc<Mutex<T>>
struct BadDesign {
    data1: Arc<Mutex<Vec<i32>>>,
    data2: Arc<Mutex<String>>,
    data3: Arc<Mutex<HashMap<String, i32>>>,
}

// 问题：
// - 每次访问都需要获取锁
// - 容易死锁
// - 性能差

// ✅ 考虑其他设计
// - 消息传递
// - 无锁数据结构
// - 减少共享状态
// - 使用 RwLock（读多写少）
// - 使用原子类型（简单计数器）
```

### 陷阱 8：并行不一定更快

```rust
use rayon::prelude::*;

// ❌ 小数据集使用并行可能更慢
fn bad() {
    let data: Vec<i32> = (0..10).collect();
    let sum: i32 = data.par_iter().sum();  // 开销大于收益
}

// ✅ 小数据集用顺序处理
fn good() {
    let data: Vec<i32> = (0..10).collect();
    let sum: i32 = data.iter().sum();
}

// 经验法则：
// - 数据量小于 1000：顺序处理
// - 计算简单：顺序处理
// - 大量数据 + 复杂计算：并行处理
```

---

## Best Practices 最佳实践

### 1. 选择正确的并发模型

```rust
// CPU 密集型 → 多线程/Rayon
fn cpu_bound() {
    let result: i32 = (0..1000000)
        .into_par_iter()
        .map(|x| expensive_computation(x))
        .sum();
}

// IO 密集型 → async/await
async fn io_bound() {
    let results = futures::future::join_all(
        urls.iter().map(|url| fetch(url))
    ).await;
}

// 简单并发 → 标准线程
fn simple_concurrent() {
    let handles: Vec<_> = (0..4)
        .map(|i| thread::spawn(move || process(i)))
        .collect();
}
```

### 2. 优先使用消息传递

```rust
use tokio::sync::mpsc;

// ✅ 消息传递避免共享状态复杂性
async fn message_passing_design() {
    let (tx, mut rx) = mpsc::channel(100);

    // 生产者
    tokio::spawn(async move {
        for i in 0..10 {
            tx.send(i).await.unwrap();
        }
    });

    // 消费者
    while let Some(item) = rx.recv().await {
        process(item);
    }
}
```

### 3. 限制并发数量

```rust
use tokio::sync::Semaphore;

// ✅ 使用 Semaphore 限制并发
async fn bounded_concurrency(items: Vec<Item>) {
    let semaphore = Arc::new(Semaphore::new(10));

    let tasks: Vec<_> = items
        .into_iter()
        .map(|item| {
            let permit = semaphore.clone();
            async move {
                let _permit = permit.acquire().await.unwrap();
                process(item).await
            }
        })
        .collect();

    futures::future::join_all(tasks).await;
}
```

### 4. 处理任务取消

```rust
use tokio_util::sync::CancellationToken;

async fn cancellable_task(cancel: CancellationToken) {
    loop {
        tokio::select! {
            _ = cancel.cancelled() => {
                println!("Task cancelled, cleaning up...");
                cleanup().await;
                break;
            }
            result = do_work() => {
                // 处理结果
            }
        }
    }
}
```

### 5. 结构化并发

```rust
// ✅ 使用 TaskGroup 确保所有任务完成
async fn structured_concurrency() {
    let mut set = tokio::task::JoinSet::new();

    for i in 0..10 {
        set.spawn(async move {
            do_work(i).await
        });
    }

    // 等待所有任务完成
    while let Some(result) = set.join_next().await {
        match result {
            Ok(value) => println!("Task completed: {:?}", value),
            Err(e) => println!("Task failed: {:?}", e),
        }
    }
}
```

### 6. 避免过度同步

```rust
// ❌ 过度使用锁
async fn over_synchronized() {
    let data = Arc::new(Mutex::new(Data::new()));

    for item in items {
        let mut guard = data.lock().await;
        guard.process(item);  // 每次都锁
    }
}

// ✅ 批量处理减少锁竞争
async fn better() {
    let data = Arc::new(Mutex::new(Data::new()));

    let batch: Vec<_> = items.into_iter().take(100).collect();
    {
        let mut guard = data.lock().await;
        for item in batch {
            guard.process(item);
        }
    }  // 一次锁处理多个
}
```

---

## Case Studies 案例研究

### 案例 1：并发 Web 爬虫

```rust
use reqwest::Client;
use tokio::sync::{mpsc, Semaphore};
use std::sync::Arc;
use std::collections::HashSet;

pub struct Crawler {
    client: Client,
    semaphore: Arc<Semaphore>,
    max_depth: usize,
}

impl Crawler {
    pub fn new(max_concurrent: usize, max_depth: usize) -> Self {
        Crawler {
            client: Client::new(),
            semaphore: Arc::new(Semaphore::new(max_concurrent)),
            max_depth,
        }
    }

    pub async fn crawl(&self, start_url: &str) -> Vec<String> {
        let (tx, mut rx) = mpsc::channel(1000);
        let mut visited = HashSet::new();
        let mut results = Vec::new();

        // 初始 URL
        tx.send((start_url.to_string(), 0)).await.unwrap();
        visited.insert(start_url.to_string());

        // 处理队列
        let mut pending = 1;

        while pending > 0 {
            if let Some((url, depth)) = rx.recv().await {
                pending -= 1;

                if depth > self.max_depth {
                    continue;
                }

                let permit = self.semaphore.clone().acquire_owned().await.unwrap();
                let client = self.client.clone();
                let tx = tx.clone();

                let links = self.fetch_and_extract(&url).await;

                for link in links {
                    if !visited.contains(&link) {
                        visited.insert(link.clone());
                        pending += 1;
                        tx.send((link, depth + 1)).await.unwrap();
                    }
                }

                results.push(url);
                drop(permit);
            }
        }

        results
    }

    async fn fetch_and_extract(&self, url: &str) -> Vec<String> {
        match self.client.get(url).send().await {
            Ok(response) => {
                if let Ok(body) = response.text().await {
                    extract_links(&body)
                } else {
                    vec![]
                }
            }
            Err(_) => vec![],
        }
    }
}
```

### 案例 2：工作池模式

```rust
use tokio::sync::mpsc;
use std::sync::Arc;

pub struct WorkerPool<T, R> {
    sender: mpsc::Sender<Job<T, R>>,
}

struct Job<T, R> {
    input: T,
    respond_to: tokio::sync::oneshot::Sender<R>,
}

impl<T, R> WorkerPool<T, R>
where
    T: Send + 'static,
    R: Send + 'static,
{
    pub fn new<F>(num_workers: usize, handler: F) -> Self
    where
        F: Fn(T) -> R + Send + Sync + 'static + Clone,
    {
        let (sender, receiver) = mpsc::channel(num_workers * 2);
        let receiver = Arc::new(tokio::sync::Mutex::new(receiver));

        for _ in 0..num_workers {
            let receiver = Arc::clone(&receiver);
            let handler = handler.clone();

            tokio::spawn(async move {
                loop {
                    let job = {
                        let mut rx = receiver.lock().await;
                        rx.recv().await
                    };

                    match job {
                        Some(Job { input, respond_to }) => {
                            let result = handler(input);
                            let _ = respond_to.send(result);
                        }
                        None => break,
                    }
                }
            });
        }

        WorkerPool { sender }
    }

    pub async fn submit(&self, input: T) -> R {
        let (tx, rx) = tokio::sync::oneshot::channel();
        self.sender
            .send(Job { input, respond_to: tx })
            .await
            .unwrap();
        rx.await.unwrap()
    }
}

// 使用
#[tokio::main]
async fn main() {
    let pool = WorkerPool::new(4, |x: i32| x * x);

    let mut handles = vec![];
    for i in 0..10 {
        let pool = &pool;
        handles.push(async move { pool.submit(i).await });
    }

    let results: Vec<i32> = futures::future::join_all(handles).await;
    println!("{:?}", results);
}
```

### 案例 3：生产者-消费者模式

```rust
use tokio::sync::mpsc;

#[derive(Debug)]
enum Message {
    Task(String),
    Shutdown,
}

pub struct ProducerConsumer {
    producer_count: usize,
    consumer_count: usize,
}

impl ProducerConsumer {
    pub async fn run(&self) {
        let (tx, rx) = mpsc::channel(100);
        let rx = Arc::new(tokio::sync::Mutex::new(rx));

        // 启动消费者
        let mut consumer_handles = vec![];
        for i in 0..self.consumer_count {
            let rx = Arc::clone(&rx);
            consumer_handles.push(tokio::spawn(async move {
                loop {
                    let msg = {
                        let mut rx = rx.lock().await;
                        rx.recv().await
                    };

                    match msg {
                        Some(Message::Task(task)) => {
                            println!("Consumer {} processing: {}", i, task);
                            process_task(&task).await;
                        }
                        Some(Message::Shutdown) | None => {
                            println!("Consumer {} shutting down", i);
                            break;
                        }
                    }
                }
            }));
        }

        // 启动生产者
        let mut producer_handles = vec![];
        for i in 0..self.producer_count {
            let tx = tx.clone();
            producer_handles.push(tokio::spawn(async move {
                for j in 0..10 {
                    let task = format!("Task from producer {} item {}", i, j);
                    tx.send(Message::Task(task)).await.unwrap();
                }
            }));
        }

        // 等待生产者完成
        for handle in producer_handles {
            handle.await.unwrap();
        }

        // 发送关闭信号
        for _ in 0..self.consumer_count {
            tx.send(Message::Shutdown).await.unwrap();
        }

        // 等待消费者完成
        for handle in consumer_handles {
            handle.await.unwrap();
        }
    }
}
```

### 案例 4：缓存与并发访问

```rust
use std::collections::HashMap;
use std::hash::Hash;
use std::sync::Arc;
use tokio::sync::RwLock;

pub struct AsyncCache<K, V> {
    cache: Arc<RwLock<HashMap<K, V>>>,
}

impl<K, V> AsyncCache<K, V>
where
    K: Eq + Hash + Clone,
    V: Clone,
{
    pub fn new() -> Self {
        AsyncCache {
            cache: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    pub async fn get(&self, key: &K) -> Option<V> {
        let cache = self.cache.read().await;
        cache.get(key).cloned()
    }

    pub async fn insert(&self, key: K, value: V) {
        let mut cache = self.cache.write().await;
        cache.insert(key, value);
    }

    pub async fn get_or_insert_with<F, Fut>(&self, key: K, f: F) -> V
    where
        F: FnOnce() -> Fut,
        Fut: std::future::Future<Output = V>,
    {
        // 先尝试读取
        {
            let cache = self.cache.read().await;
            if let Some(value) = cache.get(&key) {
                return value.clone();
            }
        }

        // 不存在，获取写锁
        let mut cache = self.cache.write().await;

        // 双重检查
        if let Some(value) = cache.get(&key) {
            return value.clone();
        }

        // 计算并插入
        let value = f().await;
        cache.insert(key, value.clone());
        value
    }

    pub async fn remove(&self, key: &K) -> Option<V> {
        let mut cache = self.cache.write().await;
        cache.remove(key)
    }
}

// 使用
#[tokio::main]
async fn main() {
    let cache: AsyncCache<String, i32> = AsyncCache::new();

    // 并发访问
    let mut handles = vec![];
    for i in 0..10 {
        let cache = cache.clone();
        handles.push(tokio::spawn(async move {
            let key = format!("key-{}", i % 3);
            let value = cache
                .get_or_insert_with(key.clone(), || async move {
                    println!("Computing for {}", key);
                    tokio::time::sleep(Duration::from_millis(100)).await;
                    i
                })
                .await;
            println!("Got value: {}", value);
        }));
    }

    for handle in handles {
        handle.await.unwrap();
    }
}
```

---

## 总结

### 并发模型选择

| 场景 | 推荐方案 |
|------|----------|
| CPU 密集型计算 | `rayon` 并行迭代 |
| IO 密集型操作 | `tokio` async/await |
| 简单并发任务 | `std::thread` |
| 需要共享状态 | `Arc<Mutex<T>>` 或消息传递 |
| 高并发网络服务 | `tokio` + 消息传递 |

### 核心原则

1. **编译时保证安全**：Rust 在编译时防止数据竞争
2. **优先消息传递**：减少共享状态的复杂性
3. **选择合适的工具**：CPU 密集用线程，IO 密集用异步
4. **限制并发数量**：使用 Semaphore 等机制
5. **处理错误和取消**：优雅处理失败和关闭

### 下一步

学习完并发后，继续学习：
- [08-common-patterns.md](08-common-patterns.md) - 常见模式
- [09-pitfalls.md](09-pitfalls.md) - 陷阱汇总

---

*上一章：[06-traits-generics.md](06-traits-generics.md) | 下一章：[08-common-patterns.md](08-common-patterns.md)*
