# 智能指针与内存管理

> 智能指针是 Rust 突破所有权限制的关键工具，理解它们是写复杂程序的基础

## 目录

- [1. 什么是智能指针](#1-什么是智能指针)
- [2. Box\<T\> - 堆分配](#2-boxt---堆分配)
- [3. Rc\<T\> - 引用计数](#3-rct---引用计数)
- [4. Arc\<T\> - 原子引用计数](#4-arct---原子引用计数)
- [5. Cell\<T\> 和 RefCell\<T\> - 内部可变性](#5-cellt-和-refcellt---内部可变性)
- [6. Mutex\<T\> 和 RwLock\<T\>](#6-mutext-和-rwlockt)
- [7. Cow\<'a, B\> - 写时复制](#7-cowa-b---写时复制)
- [8. Weak\<T\> - 弱引用](#8-weakt---弱引用)
- [9. 组合使用](#9-组合使用)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. 什么是智能指针

### 普通引用 vs 智能指针

```rust
// 普通引用：借用数据，不拥有
let s = String::from("hello");
let r: &String = &s;  // r 只是借用

// 智能指针：拥有数据，有额外功能
let b: Box<String> = Box::new(String::from("hello"));  // b 拥有数据
```

### 智能指针的特征

智能指针实现了两个关键 trait：

```rust
// Deref - 允许像引用一样使用
impl<T> Deref for Box<T> {
    type Target = T;
    fn deref(&self) -> &T { ... }
}

// Drop - 离开作用域时自动清理
impl<T> Drop for Box<T> {
    fn drop(&mut self) { ... }
}
```

### 对比 TypeScript

```typescript
// TypeScript 没有智能指针概念，所有对象都是引用
const obj = { name: "hello" };
const ref1 = obj;  // 共享同一个对象
const ref2 = obj;  // GC 自动管理

// Rust 需要显式选择共享策略
let obj = MyStruct { name: String::from("hello") };
let rc1 = Rc::new(obj);  // 引用计数共享
let rc2 = Rc::clone(&rc1);  // 显式克隆引用
```

---

## 2. Box\<T\> - 堆分配

### 基本用法

```rust
// 在堆上分配数据
let b = Box::new(5);
println!("{}", b);  // 自动解引用

// 显式解引用
let x = *b;  // 获取值

// 离开作用域自动释放
{
    let b = Box::new(String::from("hello"));
    // 使用 b...
}  // b 被 drop，堆内存释放
```

### 内存布局

```
栈 (Stack)              堆 (Heap)
┌─────────────┐         ┌─────────────┐
│ Box<i32>    │         │     5       │
│ ptr ────────┼────────>│             │
└─────────────┘         └─────────────┘
```

### 使用场景 1：递归类型

```rust
// ❌ 编译错误：无限大小
// enum List {
//     Cons(i32, List),
//     Nil,
// }

// ✅ 使用 Box 打破递归
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
```

### 使用场景 2：大数据转移

```rust
// 大结构体
struct LargeData {
    data: [u8; 1024 * 1024],  // 1MB
}

// ❌ 栈上移动会复制 1MB
fn process(data: LargeData) { ... }

// ✅ Box 只移动指针（8 字节）
fn process(data: Box<LargeData>) { ... }
```

### 使用场景 3：Trait 对象

```rust
trait Animal {
    fn speak(&self);
}

struct Dog;
struct Cat;

impl Animal for Dog {
    fn speak(&self) { println!("Woof!"); }
}

impl Animal for Cat {
    fn speak(&self) { println!("Meow!"); }
}

// 存储不同类型的 Animal
let animals: Vec<Box<dyn Animal>> = vec![
    Box::new(Dog),
    Box::new(Cat),
];

for animal in &animals {
    animal.speak();
}
```

---

## 3. Rc\<T\> - 引用计数

### 单所有权的局限

```rust
// ❌ 所有权只能有一个
let a = String::from("hello");
let b = a;  // move
// println!("{}", a);  // 错误：a 已经无效
```

### Rc 实现共享所有权

```rust
use std::rc::Rc;

let a = Rc::new(String::from("hello"));
let b = Rc::clone(&a);  // 增加引用计数，不是深拷贝
let c = Rc::clone(&a);

println!("count: {}", Rc::strong_count(&a));  // 3

// 所有 Rc 都能访问数据
println!("{}", a);
println!("{}", b);
println!("{}", c);
```

### 内存布局

```
栈                      堆
┌──────────┐            ┌─────────────────────┐
│ a: Rc    │──────┐     │ RcInner             │
│ ptr ─────┼──────┼────>│ strong_count: 3     │
└──────────┘      │     │ weak_count: 0       │
                  │     │ data: "hello"       │
┌──────────┐      │     └─────────────────────┘
│ b: Rc    │──────┤
│ ptr ─────┼──────┘
└──────────┘

┌──────────┐
│ c: Rc    │──────┘
│ ptr ─────┼──────┘
└──────────┘
```

### Rc 是不可变的

```rust
let a = Rc::new(5);

// ❌ 不能通过 Rc 修改数据
// *a = 6;

// Rc 只提供共享不可变访问
// 需要可变性？用 Rc<RefCell<T>>
```

### 使用场景：共享数据结构

```rust
use std::rc::Rc;

// 图结构中的共享节点
struct Node {
    value: i32,
    children: Vec<Rc<Node>>,
}

let shared_node = Rc::new(Node { value: 1, children: vec![] });

let parent1 = Node {
    value: 2,
    children: vec![Rc::clone(&shared_node)],
};

let parent2 = Node {
    value: 3,
    children: vec![Rc::clone(&shared_node)],
};

// shared_node 被两个父节点共享
```

---

## 4. Arc\<T\> - 原子引用计数

### Rc 不能跨线程

```rust
use std::rc::Rc;
use std::thread;

let a = Rc::new(5);

// ❌ 编译错误：Rc<i32> cannot be sent between threads safely
// thread::spawn(move || {
//     println!("{}", a);
// });
```

### Arc 用于多线程

```rust
use std::sync::Arc;
use std::thread;

let a = Arc::new(5);
let b = Arc::clone(&a);

let handle = thread::spawn(move || {
    println!("In thread: {}", b);
});

println!("In main: {}", a);
handle.join().unwrap();
```

### Arc vs Rc

| 特性 | Rc | Arc |
|------|-----|-----|
| 线程安全 | ❌ | ✅ |
| 性能 | 快（非原子操作） | 稍慢（原子操作） |
| 使用场景 | 单线程共享 | 多线程共享 |

```rust
// 规则：
// - 单线程：用 Rc（性能更好）
// - 多线程：用 Arc（线程安全）
```

### Arc 配合 Mutex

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

println!("Result: {}", *counter.lock().unwrap());  // 10
```

---

## 5. Cell\<T\> 和 RefCell\<T\> - 内部可变性

### 内部可变性概念

```rust
// 正常的借用规则
let mut x = 5;
let r = &x;
// x = 6;  // ❌ 不能修改，因为存在不可变借用

// 内部可变性：通过不可变引用修改数据
use std::cell::Cell;

let x = Cell::new(5);  // 注意：x 不是 mut
let r = &x;
x.set(6);  // ✅ 通过不可变引用修改！
println!("{}", x.get());  // 6
```

### Cell\<T\> - 适用于 Copy 类型

```rust
use std::cell::Cell;

struct Counter {
    count: Cell<i32>,
}

impl Counter {
    fn new() -> Self {
        Counter { count: Cell::new(0) }
    }

    fn increment(&self) {  // 注意：&self 不是 &mut self
        self.count.set(self.count.get() + 1);
    }

    fn get(&self) -> i32 {
        self.count.get()
    }
}

let counter = Counter::new();
counter.increment();
counter.increment();
println!("{}", counter.get());  // 2
```

### Cell 的限制

```rust
use std::cell::Cell;

// ✅ Cell 适用于 Copy 类型
let cell = Cell::new(5);
let value = cell.get();  // 复制值

// ❌ Cell 不适用于非 Copy 类型（如 String）
// let cell = Cell::new(String::from("hello"));
// let value = cell.get();  // String 不能 get！

// 对于非 Copy 类型，使用 RefCell
```

### RefCell\<T\> - 适用于任何类型

```rust
use std::cell::RefCell;

let data = RefCell::new(String::from("hello"));

// 获取不可变借用
{
    let r = data.borrow();
    println!("{}", r);
}  // 借用在这里结束

// 获取可变借用
{
    let mut r = data.borrow_mut();
    r.push_str(" world");
}

println!("{}", data.borrow());  // "hello world"
```

### RefCell 的运行时借用检查

```rust
use std::cell::RefCell;

let data = RefCell::new(5);

// ✅ 多个不可变借用
let r1 = data.borrow();
let r2 = data.borrow();

// ❌ 运行时 panic：已有不可变借用时尝试可变借用
// let r3 = data.borrow_mut();  // panic!

drop(r1);
drop(r2);

// ✅ 现在可以可变借用了
let mut r3 = data.borrow_mut();
*r3 = 10;
```

### try_borrow 避免 panic

```rust
use std::cell::RefCell;

let data = RefCell::new(5);
let r1 = data.borrow();

// 尝试借用，不会 panic
match data.try_borrow_mut() {
    Ok(mut r) => *r = 10,
    Err(_) => println!("Cannot borrow mutably"),
}
```

### Rc\<RefCell\<T\>\> - 共享可变数据

```rust
use std::rc::Rc;
use std::cell::RefCell;

// 多个所有者，每个都能修改
let data = Rc::new(RefCell::new(vec![1, 2, 3]));

let a = Rc::clone(&data);
let b = Rc::clone(&data);

// 通过 a 修改
a.borrow_mut().push(4);

// 通过 b 修改
b.borrow_mut().push(5);

println!("{:?}", data.borrow());  // [1, 2, 3, 4, 5]
```

---

## 6. Mutex\<T\> 和 RwLock\<T\>

### Mutex - 互斥锁

```rust
use std::sync::Mutex;

let m = Mutex::new(5);

{
    let mut num = m.lock().unwrap();  // 获取锁
    *num = 6;
}  // 锁自动释放

println!("{:?}", m);  // Mutex { data: 6, poisoned: false }
```

### Mutex 是线程安全的 RefCell

| 特性 | RefCell | Mutex |
|------|---------|-------|
| 线程安全 | ❌ | ✅ |
| 借用检查 | 运行时 | 运行时（带锁） |
| panic 行为 | panic | poison（毒化） |
| 使用场景 | 单线程内部可变 | 多线程内部可变 |

### RwLock - 读写锁

```rust
use std::sync::RwLock;

let lock = RwLock::new(5);

// 多个读取者可以同时持有读锁
{
    let r1 = lock.read().unwrap();
    let r2 = lock.read().unwrap();
    println!("{} {}", r1, r2);
}

// 写锁是独占的
{
    let mut w = lock.write().unwrap();
    *w = 6;
}
```

### Mutex vs RwLock

```rust
// Mutex：适合写多读少
// - 每次访问都需要独占锁
// - 实现简单，开销小

// RwLock：适合读多写少
// - 读操作可以并发
// - 写操作需要独占
// - 实现复杂，有额外开销
```

### 死锁警告

```rust
use std::sync::Mutex;

let m = Mutex::new(5);

// ❌ 同一线程重复获取锁会死锁！
let a = m.lock().unwrap();
// let b = m.lock().unwrap();  // 死锁！
```

---

## 7. Cow\<'a, B\> - 写时复制

### Cow 的定义

```rust
use std::borrow::Cow;

// Cow = Clone on Write
enum Cow<'a, B: ?Sized + ToOwned> {
    Borrowed(&'a B),     // 借用
    Owned(B::Owned),     // 拥有
}
```

### 基本用法

```rust
use std::borrow::Cow;

// 从借用创建
let borrowed: Cow<str> = Cow::Borrowed("hello");

// 从所有权创建
let owned: Cow<str> = Cow::Owned(String::from("hello"));

// 统一使用
fn process(s: &Cow<str>) {
    println!("{}", s);
}

process(&borrowed);
process(&owned);
```

### 延迟克隆优化

```rust
use std::borrow::Cow;

fn maybe_modify(input: &str, should_modify: bool) -> Cow<str> {
    if should_modify {
        // 需要修改时才分配内存
        Cow::Owned(input.to_uppercase())
    } else {
        // 不修改时零成本
        Cow::Borrowed(input)
    }
}

let result = maybe_modify("hello", false);
// result 是 Borrowed，没有分配内存

let result = maybe_modify("hello", true);
// result 是 Owned，分配了新内存
```

### to_mut 触发克隆

```rust
use std::borrow::Cow;

let mut cow: Cow<str> = Cow::Borrowed("hello");

// to_mut 在需要时自动克隆
let s: &mut String = cow.to_mut();
s.push_str(" world");

// 现在 cow 是 Owned
println!("{}", cow);  // "hello world"
```

### 实际应用：字符串处理

```rust
use std::borrow::Cow;

fn normalize_string(s: &str) -> Cow<str> {
    // 大多数字符串不需要处理
    if s.chars().all(|c| c.is_ascii_alphanumeric() || c == ' ') {
        Cow::Borrowed(s)  // 零成本返回
    } else {
        // 只有少数需要清理
        Cow::Owned(
            s.chars()
                .filter(|c| c.is_ascii_alphanumeric() || *c == ' ')
                .collect()
        )
    }
}

// 大部分调用不会分配内存
let result = normalize_string("hello world");  // Borrowed
let result = normalize_string("hello@world!");  // Owned
```

---

## 8. Weak\<T\> - 弱引用

### 循环引用问题

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Option<Rc<Node>>>,  // 问题！
    children: RefCell<Vec<Rc<Node>>>,
}

// 父子互相引用 → 引用计数永远不会归零 → 内存泄漏！
```

### Weak 打破循环

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,  // 弱引用
    children: RefCell<Vec<Rc<Node>>>,
}

impl Node {
    fn new(value: i32) -> Rc<Self> {
        Rc::new(Node {
            value,
            parent: RefCell::new(Weak::new()),
            children: RefCell::new(vec![]),
        })
    }
}

let parent = Node::new(1);
let child = Node::new(2);

// 设置父子关系
parent.children.borrow_mut().push(Rc::clone(&child));
*child.parent.borrow_mut() = Rc::downgrade(&parent);  // Weak 引用

// child 不会阻止 parent 被释放
```

### Weak 的使用

```rust
use std::rc::{Rc, Weak};

let strong = Rc::new(5);
let weak: Weak<i32> = Rc::downgrade(&strong);

// Weak 不增加 strong_count
println!("strong count: {}", Rc::strong_count(&strong));  // 1
println!("weak count: {}", Rc::weak_count(&strong));  // 1

// 访问 Weak 引用的数据
if let Some(value) = weak.upgrade() {
    println!("Value: {}", value);
} else {
    println!("Value has been dropped");
}

// 释放 strong 后
drop(strong);

// Weak 升级失败
assert!(weak.upgrade().is_none());
```

---

## 9. 组合使用

### 常见组合模式

| 组合 | 用途 |
|------|------|
| `Rc<RefCell<T>>` | 单线程共享可变数据 |
| `Arc<Mutex<T>>` | 多线程共享可变数据 |
| `Arc<RwLock<T>>` | 多线程共享，读多写少 |
| `Rc<Vec<T>>` | 单线程共享不可变集合 |
| `Box<dyn Trait>` | 堆上的 trait 对象 |

### 选择指南

```
需要堆分配？
  └─ 是 → Box<T>

需要共享所有权？
  └─ 是 → 跨线程？
            └─ 是 → Arc<T>
            └─ 否 → Rc<T>
  └─ 否 → 普通所有权或借用

需要内部可变性？
  └─ 是 → 跨线程？
            └─ 是 → Mutex<T> 或 RwLock<T>
            └─ 否 → Cell<T> 或 RefCell<T>
  └─ 否 → 使用 &mut

需要避免循环引用？
  └─ 是 → Weak<T>
```

---

## Pitfalls 陷阱

### 陷阱 1：RefCell 的运行时 panic

```rust
use std::cell::RefCell;

let data = RefCell::new(5);

// ❌ 同时持有可变和不可变借用会 panic
let r1 = data.borrow();
let r2 = data.borrow_mut();  // panic at runtime!

// ✅ 使用 try_borrow_mut
let r1 = data.borrow();
match data.try_borrow_mut() {
    Ok(mut r) => *r = 10,
    Err(_) => println!("Already borrowed"),
}
```

### 陷阱 2：Rc 循环引用导致内存泄漏

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    next: RefCell<Option<Rc<Node>>>,
}

// ❌ 循环引用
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

### 陷阱 3：Mutex 死锁

```rust
use std::sync::Mutex;

let m = Mutex::new(5);

// ❌ 同一线程重复加锁
let guard1 = m.lock().unwrap();
// let guard2 = m.lock().unwrap();  // 死锁！

// ❌ 多个锁的顺序不一致
let m1 = Mutex::new(1);
let m2 = Mutex::new(2);

// 线程1：lock m1, then m2
// 线程2：lock m2, then m1
// → 可能死锁！

// ✅ 总是按相同顺序获取锁
```

### 陷阱 4：Arc::clone 的误解

```rust
use std::sync::Arc;

let a = Arc::new(vec![1, 2, 3]);

// ❌ 误解：clone 会深拷贝数据
let b = Arc::clone(&a);

// 实际上：clone 只增加引用计数
// a 和 b 指向同一个 Vec
assert!(Arc::ptr_eq(&a, &b));

// 如果需要深拷贝
let c = Arc::new((*a).clone());  // 显式深拷贝
```

### 陷阱 5：Box 的解引用移动

```rust
let b = Box::new(String::from("hello"));

// ❌ 解引用会移动数据
// let s = *b;  // String 被移动出 Box
// println!("{}", b);  // 错误：b 已经无效

// ✅ 借用
let s: &String = &*b;
println!("{}", b);  // 仍然有效

// ✅ 或者明确接受移动
let s = *b;  // b 被消费
// 之后不再使用 b
```

### 陷阱 6：Cow 的隐式克隆

```rust
use std::borrow::Cow;

let mut cow: Cow<str> = Cow::Borrowed("hello");

// ⚠️ to_mut 会在 Borrowed 时触发克隆
cow.to_mut().push_str(" world");  // 隐式克隆！

// 如果多次调用 to_mut
for _ in 0..100 {
    cow.to_mut().push_str("!");  // 只有第一次克隆
}

// ✅ 检查是否需要克隆
if matches!(cow, Cow::Borrowed(_)) && need_to_modify() {
    cow = Cow::Owned(cow.into_owned());
}
```

### 陷阱 7：Cell 只能用于 Copy 类型

```rust
use std::cell::Cell;

// ✅ Copy 类型
let cell = Cell::new(5);
let value = cell.get();

// ❌ 非 Copy 类型
// let cell = Cell::new(String::from("hello"));
// let value = cell.get();  // 编译错误！

// ✅ 对非 Copy 类型使用 RefCell
use std::cell::RefCell;
let cell = RefCell::new(String::from("hello"));
let value = cell.borrow().clone();
```

### 陷阱 8：Mutex 的 poison 状态

```rust
use std::sync::Mutex;
use std::thread;

let m = Mutex::new(5);

let handle = thread::spawn({
    let m = &m;  // 注意：实际代码需要 Arc
    move || {
        let _guard = m.lock().unwrap();
        panic!("oops!");  // panic 时持有锁
    }
});

let _ = handle.join();

// ❌ 锁已被 poison
// let guard = m.lock().unwrap();  // panic!

// ✅ 处理 poison 状态
match m.lock() {
    Ok(guard) => println!("{}", *guard),
    Err(poisoned) => {
        // 可以选择恢复
        let guard = poisoned.into_inner();
        println!("Recovered: {}", *guard);
    }
}
```

---

## Best Practices 最佳实践

### 1. 优先使用简单类型

```rust
// 选择顺序（从简单到复杂）：
// 1. 普通所有权
let data = String::from("hello");

// 2. 借用
fn process(data: &str) { ... }

// 3. Box（需要堆分配）
let data = Box::new(LargeStruct { ... });

// 4. Rc/Arc（需要共享）
let data = Rc::new(SharedData { ... });

// 5. RefCell/Mutex（需要内部可变）
let data = Rc::new(RefCell::new(MutableData { ... }));
```

### 2. 避免过度使用 RefCell

```rust
// ❌ 过度使用 RefCell
struct BadDesign {
    field1: RefCell<String>,
    field2: RefCell<i32>,
    field3: RefCell<Vec<u8>>,
}

// ✅ 重新设计数据结构
struct GoodDesign {
    field1: String,
    field2: i32,
    field3: Vec<u8>,
}

// 在需要修改时使用 &mut self
impl GoodDesign {
    fn modify(&mut self) {
        self.field1.push_str("!");
        self.field2 += 1;
    }
}
```

### 3. 使用 Cow 进行零拷贝优化

```rust
use std::borrow::Cow;

// ✅ 函数可能修改也可能不修改
fn process_string(s: &str) -> Cow<str> {
    if s.contains("bad") {
        Cow::Owned(s.replace("bad", "good"))
    } else {
        Cow::Borrowed(s)
    }
}

// ✅ API 接受 Cow 增加灵活性
fn accept_cow(s: Cow<str>) {
    println!("{}", s);
}

accept_cow(Cow::Borrowed("hello"));
accept_cow(Cow::Owned(String::from("world")));
```

### 4. 明确文档化智能指针的使用

```rust
/// 页面缓存，使用 `Rc<RefCell<T>>` 实现共享可变性。
///
/// # 线程安全
///
/// 此类型 **不是** 线程安全的。只能在单线程中使用。
/// 如需多线程，请使用 `Arc<Mutex<T>>`。
///
/// # 借用规则
///
/// `borrow_page` 和 `borrow_page_mut` 遵循运行时借用检查。
/// 同时持有多个可变借用会导致 panic。
pub struct PageCache {
    pages: Rc<RefCell<HashMap<PageId, Page>>>,
}
```

### 5. 使用 Arc::make_mut 进行写时复制

```rust
use std::sync::Arc;

let mut data = Arc::new(vec![1, 2, 3]);

// 如果只有一个引用，直接修改
// 如果有多个引用，先克隆再修改
Arc::make_mut(&mut data).push(4);

// 这比手动检查更高效
```

### 6. 正确处理 Mutex poison

```rust
use std::sync::{Mutex, PoisonError};

fn safely_access<T>(m: &Mutex<T>) -> Result<std::sync::MutexGuard<T>, ()> {
    match m.lock() {
        Ok(guard) => Ok(guard),
        Err(poisoned) => {
            // 根据具体情况决定是否恢复
            log::warn!("Mutex was poisoned, recovering...");
            Ok(poisoned.into_inner())
        }
    }
}
```

### 7. 使用类型别名简化复杂类型

```rust
use std::sync::{Arc, Mutex};
use std::collections::HashMap;

// ❌ 到处写这么长
// Arc<Mutex<HashMap<String, Vec<u8>>>>

// ✅ 使用类型别名
type SharedCache = Arc<Mutex<HashMap<String, Vec<u8>>>>;

fn get_cache() -> SharedCache {
    Arc::new(Mutex::new(HashMap::new()))
}
```

---

## Case Studies 案例研究

### 案例 1：单线程缓存

```rust
use std::collections::HashMap;
use std::cell::RefCell;
use std::rc::Rc;

/// 单线程页面缓存
pub struct PageCache {
    cache: RefCell<HashMap<String, Rc<Page>>>,
}

#[derive(Clone)]
pub struct Page {
    pub id: String,
    pub content: String,
}

impl PageCache {
    pub fn new() -> Self {
        PageCache {
            cache: RefCell::new(HashMap::new()),
        }
    }

    /// 获取页面，如果存在则返回共享引用
    pub fn get(&self, id: &str) -> Option<Rc<Page>> {
        self.cache.borrow().get(id).cloned()
    }

    /// 插入页面
    pub fn insert(&self, page: Page) {
        self.cache.borrow_mut().insert(
            page.id.clone(),
            Rc::new(page),
        );
    }

    /// 获取或创建页面
    pub fn get_or_create<F>(&self, id: &str, create: F) -> Rc<Page>
    where
        F: FnOnce() -> Page,
    {
        // 先尝试获取
        if let Some(page) = self.get(id) {
            return page;
        }

        // 不存在则创建
        let page = Rc::new(create());
        self.cache.borrow_mut().insert(id.to_string(), Rc::clone(&page));
        page
    }
}

// 使用
fn main() {
    let cache = PageCache::new();

    // 插入
    cache.insert(Page {
        id: "page-1".to_string(),
        content: "Hello".to_string(),
    });

    // 获取共享引用
    let page1 = cache.get("page-1").unwrap();
    let page2 = cache.get("page-1").unwrap();

    // 两个引用指向同一数据
    assert!(Rc::ptr_eq(&page1, &page2));
}
```

### 案例 2：多线程计数器

```rust
use std::sync::{Arc, Mutex};
use std::thread;

/// 线程安全的计数器
pub struct Counter {
    count: Arc<Mutex<u64>>,
}

impl Counter {
    pub fn new() -> Self {
        Counter {
            count: Arc::new(Mutex::new(0)),
        }
    }

    /// 增加计数
    pub fn increment(&self) {
        let mut count = self.count.lock().unwrap();
        *count += 1;
    }

    /// 获取当前值
    pub fn get(&self) -> u64 {
        *self.count.lock().unwrap()
    }

    /// 获取可以跨线程使用的句柄
    pub fn handle(&self) -> CounterHandle {
        CounterHandle {
            count: Arc::clone(&self.count),
        }
    }
}

/// 可发送到其他线程的句柄
pub struct CounterHandle {
    count: Arc<Mutex<u64>>,
}

impl CounterHandle {
    pub fn increment(&self) {
        let mut count = self.count.lock().unwrap();
        *count += 1;
    }
}

// 使用
fn main() {
    let counter = Counter::new();
    let mut handles = vec![];

    for _ in 0..10 {
        let handle = counter.handle();
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                handle.increment();
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Final count: {}", counter.get());  // 10000
}
```

### 案例 3：树结构与弱引用

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

/// 树节点
pub struct TreeNode {
    pub value: i32,
    pub parent: RefCell<Weak<TreeNode>>,
    pub children: RefCell<Vec<Rc<TreeNode>>>,
}

impl TreeNode {
    pub fn new(value: i32) -> Rc<Self> {
        Rc::new(TreeNode {
            value,
            parent: RefCell::new(Weak::new()),
            children: RefCell::new(vec![]),
        })
    }

    /// 添加子节点
    pub fn add_child(parent: &Rc<TreeNode>, child: &Rc<TreeNode>) {
        // 设置子节点的父引用（弱引用）
        *child.parent.borrow_mut() = Rc::downgrade(parent);
        // 添加到父节点的子列表（强引用）
        parent.children.borrow_mut().push(Rc::clone(child));
    }

    /// 获取父节点
    pub fn get_parent(&self) -> Option<Rc<TreeNode>> {
        self.parent.borrow().upgrade()
    }

    /// 获取根节点
    pub fn get_root(node: &Rc<TreeNode>) -> Rc<TreeNode> {
        match node.get_parent() {
            Some(parent) => Self::get_root(&parent),
            None => Rc::clone(node),
        }
    }

    /// 遍历所有后代
    pub fn traverse<F>(&self, f: &mut F)
    where
        F: FnMut(&TreeNode),
    {
        f(self);
        for child in self.children.borrow().iter() {
            child.traverse(f);
        }
    }
}

// 使用
fn main() {
    let root = TreeNode::new(1);
    let child1 = TreeNode::new(2);
    let child2 = TreeNode::new(3);
    let grandchild = TreeNode::new(4);

    TreeNode::add_child(&root, &child1);
    TreeNode::add_child(&root, &child2);
    TreeNode::add_child(&child1, &grandchild);

    // 从任意节点找到根
    let found_root = TreeNode::get_root(&grandchild);
    assert_eq!(found_root.value, 1);

    // 遍历
    let mut values = vec![];
    root.traverse(&mut |node| values.push(node.value));
    assert_eq!(values, vec![1, 2, 4, 3]);

    // 释放 root 后，所有节点都会被释放
    // 因为子节点持有的是强引用，父节点持有的是弱引用
}
```

### 案例 4：写时复制的配置系统

```rust
use std::borrow::Cow;
use std::collections::HashMap;

/// 配置项
#[derive(Clone, Debug)]
pub struct Config<'a> {
    /// 基础配置（可能是借用的静态配置）
    base: Cow<'a, HashMap<String, String>>,
    /// 覆盖配置
    overrides: HashMap<String, String>,
}

impl<'a> Config<'a> {
    /// 从静态配置创建
    pub fn from_static(base: &'a HashMap<String, String>) -> Self {
        Config {
            base: Cow::Borrowed(base),
            overrides: HashMap::new(),
        }
    }

    /// 从动态配置创建
    pub fn from_owned(base: HashMap<String, String>) -> Self {
        Config {
            base: Cow::Owned(base),
            overrides: HashMap::new(),
        }
    }

    /// 获取配置值
    pub fn get(&self, key: &str) -> Option<&str> {
        // 先查覆盖配置
        if let Some(value) = self.overrides.get(key) {
            return Some(value);
        }
        // 再查基础配置
        self.base.get(key).map(|s| s.as_str())
    }

    /// 设置覆盖值（不修改基础配置）
    pub fn set(&mut self, key: String, value: String) {
        self.overrides.insert(key, value);
    }

    /// 修改基础配置（触发 COW）
    pub fn set_base(&mut self, key: String, value: String) {
        self.base.to_mut().insert(key, value);
    }

    /// 合并所有配置
    pub fn merged(&self) -> HashMap<String, String> {
        let mut result = self.base.clone().into_owned();
        result.extend(self.overrides.clone());
        result
    }
}

// 使用
fn main() {
    use std::sync::LazyLock;

    // 静态默认配置
    static DEFAULTS: LazyLock<HashMap<String, String>> = LazyLock::new(|| {
        let mut m = HashMap::new();
        m.insert("debug".to_string(), "false".to_string());
        m.insert("log_level".to_string(), "info".to_string());
        m
    });

    // 从静态配置创建（零拷贝）
    let mut config = Config::from_static(&DEFAULTS);

    // 覆盖值（不影响静态配置）
    config.set("debug".to_string(), "true".to_string());

    assert_eq!(config.get("debug"), Some("true"));
    assert_eq!(config.get("log_level"), Some("info"));

    // 基础配置仍然是 Borrowed
    assert!(matches!(config.base, Cow::Borrowed(_)));

    // 修改基础配置会触发 COW
    config.set_base("new_key".to_string(), "new_value".to_string());

    // 现在是 Owned
    assert!(matches!(config.base, Cow::Owned(_)));
}
```

### 案例 5：读写锁缓存

```rust
use std::sync::{Arc, RwLock};
use std::collections::HashMap;
use std::thread;
use std::time::Duration;

/// 线程安全的缓存，读多写少优化
pub struct Cache<K, V> {
    data: Arc<RwLock<HashMap<K, V>>>,
}

impl<K, V> Cache<K, V>
where
    K: std::hash::Hash + Eq + Clone,
    V: Clone,
{
    pub fn new() -> Self {
        Cache {
            data: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    /// 读取（可并发）
    pub fn get(&self, key: &K) -> Option<V> {
        let data = self.data.read().unwrap();
        data.get(key).cloned()
    }

    /// 写入（独占）
    pub fn insert(&self, key: K, value: V) {
        let mut data = self.data.write().unwrap();
        data.insert(key, value);
    }

    /// 获取或计算（优化版本）
    pub fn get_or_insert_with<F>(&self, key: K, f: F) -> V
    where
        F: FnOnce() -> V,
    {
        // 先尝试读取
        {
            let data = self.data.read().unwrap();
            if let Some(value) = data.get(&key) {
                return value.clone();
            }
        }

        // 不存在，获取写锁
        let mut data = self.data.write().unwrap();

        // 双重检查：可能在等待写锁期间被其他线程插入
        if let Some(value) = data.get(&key) {
            return value.clone();
        }

        // 计算并插入
        let value = f();
        data.insert(key, value.clone());
        value
    }

    /// 获取缓存句柄
    pub fn handle(&self) -> CacheHandle<K, V> {
        CacheHandle {
            data: Arc::clone(&self.data),
        }
    }
}

/// 可跨线程使用的缓存句柄
pub struct CacheHandle<K, V> {
    data: Arc<RwLock<HashMap<K, V>>>,
}

impl<K, V> CacheHandle<K, V>
where
    K: std::hash::Hash + Eq,
    V: Clone,
{
    pub fn get(&self, key: &K) -> Option<V> {
        let data = self.data.read().unwrap();
        data.get(key).cloned()
    }
}

// 使用
fn main() {
    let cache: Cache<String, i32> = Cache::new();

    // 预热
    for i in 0..100 {
        cache.insert(format!("key-{}", i), i);
    }

    // 多线程并发读取
    let mut handles = vec![];

    for _ in 0..10 {
        let handle = cache.handle();
        handles.push(thread::spawn(move || {
            for i in 0..100 {
                let key = format!("key-{}", i);
                let value = handle.get(&key);
                assert_eq!(value, Some(i));
            }
        }));
    }

    for handle in handles {
        handle.join().unwrap();
    }

    // 获取或计算
    let value = cache.get_or_insert_with("computed".to_string(), || {
        println!("Computing...");
        thread::sleep(Duration::from_millis(100));
        42
    });

    assert_eq!(value, 42);

    // 再次获取不会重新计算
    let value = cache.get_or_insert_with("computed".to_string(), || {
        panic!("Should not be called!");
    });

    assert_eq!(value, 42);
}
```

---

## 总结

### 智能指针选择指南

```
简单拥有 → Box<T>
共享所有权：
  单线程 → Rc<T>
  多线程 → Arc<T>
内部可变性：
  Copy 类型 → Cell<T>
  非 Copy，单线程 → RefCell<T>
  非 Copy，多线程 → Mutex<T> / RwLock<T>
避免循环引用 → Weak<T>
延迟克隆 → Cow<'a, B>
```

### 核心原则

1. **能用简单类型就用简单类型**
2. **Rc/Arc 只用于真正需要共享的场景**
3. **RefCell/Mutex 只用于真正需要内部可变的场景**
4. **注意循环引用，适时使用 Weak**
5. **文档化智能指针的使用理由**

### 下一步

学习完智能指针后，继续学习：
- [06-traits-generics.md](06-traits-generics.md) - Trait 和泛型
- [07-concurrency.md](07-concurrency.md) - 并发和异步

---

*上一章：[04-error-handling.md](04-error-handling.md) | 下一章：[06-traits-generics.md](06-traits-generics.md)*
