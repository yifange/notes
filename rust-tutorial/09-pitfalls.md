# 常见陷阱汇总

> 本章汇总 Rust 编程中最常见的陷阱，帮助你避免踩坑

## 目录

- [所有权与借用陷阱](#所有权与借用陷阱)
- [类型系统陷阱](#类型系统陷阱)
- [错误处理陷阱](#错误处理陷阱)
- [智能指针陷阱](#智能指针陷阱)
- [并发陷阱](#并发陷阱)
- [性能陷阱](#性能陷阱)
- [API 设计陷阱](#api-设计陷阱)
- [生命周期陷阱](#生命周期陷阱)
- [宏和语法陷阱](#宏和语法陷阱)

---

## 所有权与借用陷阱

### 1. Move 后使用

```rust
// ❌ 错误
let s = String::from("hello");
let s2 = s;
println!("{}", s);  // 编译错误：value borrowed after move

// ✅ 解决方案 1：Clone
let s2 = s.clone();
println!("{}", s);

// ✅ 解决方案 2：借用
let s2 = &s;
println!("{}", s);
```

### 2. 循环中的借用

```rust
let mut vec = vec![1, 2, 3];

// ❌ 错误：在迭代时修改
for item in &vec {
    vec.push(*item);  // 编译错误
}

// ✅ 解决方案 1：先收集
let items: Vec<_> = vec.iter().cloned().collect();
for item in items {
    vec.push(item);
}

// ✅ 解决方案 2：使用索引
let len = vec.len();
for i in 0..len {
    vec.push(vec[i]);
}
```

### 3. 返回局部变量的引用

```rust
// ❌ 错误
fn get_string() -> &str {
    let s = String::from("hello");
    &s  // s 在函数结束时被释放
}

// ✅ 解决方案 1：返回所有权
fn get_string() -> String {
    String::from("hello")
}

// ✅ 解决方案 2：返回静态引用
fn get_string() -> &'static str {
    "hello"
}
```

### 4. 结构体更新语法的所有权转移

```rust
struct User {
    name: String,
    email: String,
    age: u32,
}

let user1 = User {
    name: String::from("Alice"),
    email: String::from("alice@example.com"),
    age: 30,
};

let user2 = User {
    name: String::from("Bob"),
    ..user1  // email 被 move！
};

// ❌ user1.email 不能再使用
// println!("{}", user1.email);

// ✅ user1.age 可以使用（Copy 类型）
println!("{}", user1.age);
```

### 5. 可变借用冲突

```rust
let mut data = vec![1, 2, 3];

// ❌ 错误：不能同时有不可变和可变借用
let first = &data[0];
data.push(4);  // 需要 &mut data
println!("{}", first);  // first 仍在使用

// ✅ 解决：先用完不可变借用
let first = &data[0];
println!("{}", first);  // 使用完毕
data.push(4);  // 现在可以了
```

---

## 类型系统陷阱

### 6. 忘记 Option 是枚举

```rust
let x: Option<i32> = Some(5);

// ❌ 错误：不能直接使用
// let y = x + 1;

// ✅ 正确
let y = x.map(|n| n + 1);
let y = x.unwrap_or(0) + 1;
```

### 7. 过度使用 unwrap

```rust
// ❌ 危险：生产代码中可能 panic
let value = some_option.unwrap();
let result = some_result.unwrap();

// ✅ 更安全的处理
let value = some_option.unwrap_or(default);
let value = some_option.unwrap_or_else(|| compute_default());
let value = some_option.ok_or(Error::NotFound)?;

// ✅ 或者明确处理
match some_option {
    Some(v) => process(v),
    None => handle_missing(),
}
```

### 8. match 穷尽性

```rust
enum Status {
    Active,
    Inactive,
    Pending,
}

// ❌ 编译错误：non-exhaustive patterns
// match status {
//     Status::Active => {},
// }

// ✅ 处理所有情况
match status {
    Status::Active => {},
    Status::Inactive => {},
    Status::Pending => {},
}

// ✅ 或使用通配符（但可能遗漏新变体）
match status {
    Status::Active => {},
    _ => {},
}
```

### 9. 字符串索引

```rust
let s = "hello";

// ❌ 编译错误：字符串不支持索引
// let c = s[0];

// ✅ 正确方式
let c = s.chars().nth(0);
let c = &s[0..1];  // 注意 UTF-8 边界

// ⚠️ 中文字符
let s = "你好";
// let c = &s[0..1];  // panic：不是字符边界
let c = &s[0..3];  // "你"
```

### 10. 类型推断失败

```rust
// ❌ 编译器无法推断类型
// let result = "42".parse();

// ✅ 方法 1：类型标注
let result: i32 = "42".parse().unwrap();

// ✅ 方法 2：turbofish
let result = "42".parse::<i32>().unwrap();
```

---

## 错误处理陷阱

### 11. 忽略 Result

```rust
// ⚠️ 编译器警告：unused Result
std::fs::remove_file("temp.txt");

// ✅ 显式忽略
let _ = std::fs::remove_file("temp.txt");

// ✅ 或者处理
if let Err(e) = std::fs::remove_file("temp.txt") {
    eprintln!("Warning: {}", e);
}
```

### 12. ? 操作符类型不匹配

```rust
use std::io;
use std::num::ParseIntError;

// ❌ 错误：不同的错误类型
// fn process() -> Result<i32, io::Error> {
//     let s = std::fs::read_to_string("file.txt")?;  // io::Error
//     let n: i32 = s.parse()?;  // ParseIntError
//     Ok(n)
// }

// ✅ 解决方案 1：统一错误类型
fn process() -> Result<i32, Box<dyn std::error::Error>> {
    let s = std::fs::read_to_string("file.txt")?;
    let n: i32 = s.parse()?;
    Ok(n)
}

// ✅ 解决方案 2：自定义错误
#[derive(Debug, thiserror::Error)]
enum MyError {
    #[error("IO error: {0}")]
    Io(#[from] io::Error),
    #[error("Parse error: {0}")]
    Parse(#[from] ParseIntError),
}
```

### 13. 丢失错误链

```rust
// ❌ 丢失原始错误
fn load_user(id: u64) -> Result<User, String> {
    get_from_db(id).map_err(|_| "Failed to load user".to_string())
}

// ✅ 保留错误链
fn load_user(id: u64) -> Result<User, anyhow::Error> {
    get_from_db(id).context("Failed to load user")
}
```

### 14. expect 消息方向错误

```rust
// ❌ 描述失败情况
let file = File::open("config.txt")
    .expect("File not found");

// ✅ 描述期望的状态
let file = File::open("config.txt")
    .expect("config.txt should exist and be readable");
```

---

## 智能指针陷阱

### 15. RefCell 运行时 panic

```rust
use std::cell::RefCell;

let data = RefCell::new(5);

// ❌ 运行时 panic
let r1 = data.borrow();
let r2 = data.borrow_mut();  // panic!

// ✅ 使用 try_borrow
let r1 = data.borrow();
if let Ok(mut r2) = data.try_borrow_mut() {
    *r2 = 10;
} else {
    println!("Cannot borrow mutably");
}
```

### 16. Rc 循环引用

```rust
use std::rc::Rc;
use std::cell::RefCell;

// ❌ 循环引用导致内存泄漏
struct Node {
    next: RefCell<Option<Rc<Node>>>,
}

let a = Rc::new(Node { next: RefCell::new(None) });
let b = Rc::new(Node { next: RefCell::new(Some(Rc::clone(&a))) });
*a.next.borrow_mut() = Some(Rc::clone(&b));
// a 和 b 永远不会被释放！

// ✅ 使用 Weak 打破循环
use std::rc::Weak;

struct SafeNode {
    next: RefCell<Option<Weak<SafeNode>>>,
}
```

### 17. Arc::clone 误解

```rust
use std::sync::Arc;

let a = Arc::new(vec![1, 2, 3]);

// 注意：clone 不是深拷贝
let b = Arc::clone(&a);
// a 和 b 指向同一个 Vec

// 如需深拷贝
let c = Arc::new((*a).clone());
```

### 18. Box 解引用移动

```rust
let b = Box::new(String::from("hello"));

// ❌ 解引用会移动
let s = *b;
// println!("{}", b);  // 错误：b 已无效

// ✅ 借用
let s: &String = &*b;
println!("{}", b);  // 仍然有效
```

---

## 并发陷阱

### 19. async 中的阻塞操作

```rust
// ❌ 阻塞整个运行时
async fn bad() {
    std::thread::sleep(Duration::from_secs(1));
    std::fs::read_to_string("file.txt").unwrap();
}

// ✅ 使用异步版本
async fn good() {
    tokio::time::sleep(Duration::from_secs(1)).await;
    tokio::fs::read_to_string("file.txt").await.unwrap();
}

// ✅ 或使用 spawn_blocking
async fn cpu_bound() {
    tokio::task::spawn_blocking(|| {
        heavy_computation()
    }).await.unwrap();
}
```

### 20. 忘记 .await

```rust
async fn fetch_data() -> String {
    String::from("data")
}

// ❌ Future 不会执行
async fn bad() {
    let future = fetch_data();
    // future 被丢弃，什么都没发生
}

// ✅ 记得 await
async fn good() {
    let data = fetch_data().await;
}
```

### 21. Mutex guard 跨 await

```rust
use std::sync::Mutex;

// ❌ 标准 Mutex guard 不能跨 await
async fn bad(data: &Mutex<i32>) {
    let guard = data.lock().unwrap();
    some_async_op().await;  // 编译错误
    *guard += 1;
}

// ✅ 使用 tokio::sync::Mutex
use tokio::sync::Mutex;

async fn good(data: &Mutex<i32>) {
    let mut guard = data.lock().await;
    some_async_op().await;
    *guard += 1;
}

// ✅ 或在 await 前释放
async fn also_good(data: &std::sync::Mutex<i32>) {
    {
        let mut guard = data.lock().unwrap();
        *guard += 1;
    }
    some_async_op().await;
}
```

### 22. 死锁

```rust
use std::sync::Mutex;

// ❌ 同一线程重复获取锁
let m = Mutex::new(5);
let a = m.lock().unwrap();
let b = m.lock().unwrap();  // 死锁！

// ❌ 多个锁顺序不一致
// 线程1: lock(m1) -> lock(m2)
// 线程2: lock(m2) -> lock(m1)
// 可能死锁！

// ✅ 总是按相同顺序获取锁
// ✅ 使用 try_lock
// ✅ 使用消息传递代替共享状态
```

### 23. Future 未 Send

```rust
use std::rc::Rc;

// ❌ Rc 不是 Send
async fn bad() {
    let rc = Rc::new(5);
    some_async_op().await;
    println!("{}", rc);
}

// tokio::spawn(bad());  // 编译错误

// ✅ 使用 Arc
use std::sync::Arc;

async fn good() {
    let arc = Arc::new(5);
    some_async_op().await;
    println!("{}", arc);
}
```

---

## 性能陷阱

### 24. 不必要的 clone

```rust
// ❌ 不必要的 clone
fn process(data: &Vec<String>) {
    for item in data.clone() {  // 复制整个 Vec
        println!("{}", item);
    }
}

// ✅ 直接借用
fn process(data: &Vec<String>) {
    for item in data {
        println!("{}", item);
    }
}
```

### 25. 字符串拼接效率

```rust
// ❌ 低效：多次分配
let mut s = String::new();
for i in 0..1000 {
    s = s + &i.to_string();  // 每次都分配新字符串
}

// ✅ 使用 push_str
let mut s = String::new();
for i in 0..1000 {
    s.push_str(&i.to_string());
}

// ✅ 预分配容量
let mut s = String::with_capacity(4000);
for i in 0..1000 {
    s.push_str(&i.to_string());
}

// ✅ 使用 format! 或 collect
let s: String = (0..1000).map(|i| i.to_string()).collect();
```

### 26. Vec 频繁扩容

```rust
// ❌ 频繁扩容
let mut vec = Vec::new();
for i in 0..10000 {
    vec.push(i);  // 多次重新分配
}

// ✅ 预分配
let mut vec = Vec::with_capacity(10000);
for i in 0..10000 {
    vec.push(i);
}

// ✅ 使用 collect
let vec: Vec<_> = (0..10000).collect();
```

### 27. 过度使用 Arc<Mutex<T>>

```rust
// ❌ 到处用锁
struct BadDesign {
    field1: Arc<Mutex<String>>,
    field2: Arc<Mutex<i32>>,
}

// 问题：每次访问都要获取锁，容易死锁

// ✅ 考虑替代方案
// - 消息传递
// - 无锁数据结构
// - 减少共享状态
// - 使用原子类型（简单值）
```

### 28. 小数据集使用并行

```rust
use rayon::prelude::*;

// ❌ 小数据集使用并行可能更慢
let data: Vec<i32> = (0..10).collect();
let sum: i32 = data.par_iter().sum();  // 开销大于收益

// ✅ 小数据集用顺序处理
let sum: i32 = data.iter().sum();

// 经验法则：
// - 数据量 < 1000：顺序
// - 计算简单：顺序
// - 大量数据 + 复杂计算：并行
```

---

## API 设计陷阱

### 29. 过于严格的 trait bound

```rust
// ❌ 不必要的约束
fn process<T: Clone + Display + Debug>(item: T) {
    println!("{}", item);
    // 根本没用 Clone 和 Debug！
}

// ✅ 只要求需要的
fn process<T: Display>(item: T) {
    println!("{}", item);
}
```

### 30. 返回 impl Trait 的限制

```rust
// ❌ impl Trait 只能返回单一类型
fn make_thing(flag: bool) -> impl Display {
    if flag {
        42
    } else {
        // "hello"  // 错误！不同类型
        42
    }
}

// ✅ 使用 trait 对象
fn make_thing(flag: bool) -> Box<dyn Display> {
    if flag {
        Box::new(42)
    } else {
        Box::new("hello")
    }
}

// ✅ 或使用枚举
enum Thing {
    Number(i32),
    Text(String),
}
```

### 31. Deref 滥用

```rust
// ❌ 用 Deref 实现"继承"
struct MyString {
    inner: String,
    metadata: u32,
}

impl Deref for MyString {
    type Target = String;
    fn deref(&self) -> &String { &self.inner }
}

// 问题：调用者可能意外使用 String 的方法

// ✅ Deref 只用于智能指针
// 对于组合，提供显式方法
impl MyString {
    fn as_str(&self) -> &str { &self.inner }
    fn len(&self) -> usize { self.inner.len() }
}
```

---

## 生命周期陷阱

### 32. 生命周期不匹配

```rust
struct Container<'a> {
    data: &'a str,
}

impl<'a> Container<'a> {
    // ❌ 返回的生命周期和 'a 无关
    fn get_external(&self, external: &str) -> &str {
        external  // 生命周期不对
    }

    // ✅ 正确标注
    fn get_external<'b>(&self, external: &'b str) -> &'b str {
        external
    }

    // ✅ 或返回 self 的数据
    fn get_data(&self) -> &str {
        self.data
    }
}
```

### 33. 生命周期省略误解

```rust
// 生命周期省略规则可能不是你想的那样

// 这个签名
fn first_word(s: &str) -> &str

// 等价于
fn first_word<'a>(s: &'a str) -> &'a str

// 但这个
fn longest(x: &str, y: &str) -> &str  // ❌ 编译错误

// 需要显式标注
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str
```

### 34. 结构体中的引用

```rust
// ❌ 避免在结构体中存储引用（除非必要）
struct User<'a> {
    name: &'a str,  // 增加生命周期复杂度
}

// ✅ 使用所有权类型
struct User {
    name: String,
}

// 只在性能关键或确实需要借用时使用引用
```

---

## 宏和语法陷阱

### 35. 分号的影响

```rust
fn get_value() -> i32 {
    42   // ✅ 返回 42
}

fn get_value_wrong() -> i32 {
    42;  // ❌ 返回 ()
}
```

### 36. 范围不包含右边界

```rust
// 0..5 是 [0, 5)
for i in 0..5 {
    println!("{}", i);  // 0, 1, 2, 3, 4
}

// 包含右边界用 ..=
for i in 0..=5 {
    println!("{}", i);  // 0, 1, 2, 3, 4, 5
}
```

### 37. 整数溢出

```rust
let x: u8 = 255;

// Debug 模式：panic
// Release 模式：wrap 到 0
// let y = x + 1;

// ✅ 显式处理
let y = x.checked_add(1);    // Option<u8>
let y = x.saturating_add(1); // 255（饱和）
let y = x.wrapping_add(1);   // 0（wrap）
```

### 38. 条件不自动转布尔

```rust
let x = 1;

// ❌ 不像 JavaScript
// if x { ... }

// ✅ 必须显式比较
if x != 0 { ... }
if x > 0 { ... }
```

---

## 快速检查清单

### 编写代码时检查

- [ ] 是否有不必要的 `clone()`？
- [ ] 是否有未处理的 `Result`？
- [ ] 是否有过度使用的 `unwrap()`？
- [ ] 借用和所有权是否正确？
- [ ] 是否有循环引用风险？

### 并发代码检查

- [ ] async 函数中是否有阻塞操作？
- [ ] 是否有死锁风险？
- [ ] Mutex guard 是否跨越 await？
- [ ] 是否需要使用 Send/Sync 类型？

### 性能检查

- [ ] 是否预分配了集合容量？
- [ ] 字符串操作是否高效？
- [ ] 小数据集是否使用了不必要的并行？
- [ ] 是否有不必要的内存分配？

---

*上一章：[08-common-patterns.md](08-common-patterns.md) | 下一章：[10-case-studies.md](10-case-studies.md)*
