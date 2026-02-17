# Trait 和泛型

> Trait 是 Rust 实现多态的核心机制，类似 TypeScript 的 interface 但更强大

## 目录

- [1. Trait 基础](#1-trait-基础)
- [2. 常用标准库 Trait](#2-常用标准库-trait)
- [3. 泛型基础](#3-泛型基础)
- [4. Trait Bound 约束](#4-trait-bound-约束)
- [5. 关联类型](#5-关联类型)
- [6. 默认实现与覆盖](#6-默认实现与覆盖)
- [7. Supertrait 继承](#7-supertrait-继承)
- [8. 孤儿规则](#8-孤儿规则)
- [9. Trait 对象与动态分发](#9-trait-对象与动态分发)
- [10. 高级 Trait 特性](#10-高级-trait-特性)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. Trait 基础

### 定义 Trait

```rust
// Trait 定义行为的契约
pub trait Summary {
    fn summarize(&self) -> String;
}

// 为类型实现 Trait
struct Article {
    title: String,
    content: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}: {}...", self.title, &self.content[..50])
    }
}

// 使用
let article = Article {
    title: String::from("Rust Traits"),
    content: String::from("Traits are a powerful feature..."),
};
println!("{}", article.summarize());
```

### 对比 TypeScript interface

```typescript
// TypeScript
interface Summary {
    summarize(): string;
}

class Article implements Summary {
    title: string;
    content: string;

    summarize(): string {
        return `${this.title}: ${this.content.slice(0, 50)}...`;
    }
}
```

### 关键区别

| 特性 | TypeScript interface | Rust trait |
|------|---------------------|------------|
| 实现位置 | 必须在类定义时 | 可以在任何地方 |
| 为外部类型实现 | ❌ | ✅（有限制） |
| 默认实现 | ❌ | ✅ |
| 关联类型 | ❌ | ✅ |
| 静态分发 | ❌（总是动态） | ✅（默认） |

---

## 2. 常用标准库 Trait

### Display 和 Debug

```rust
use std::fmt;

struct Point {
    x: i32,
    y: i32,
}

// Debug - 用于开发者调试
impl fmt::Debug for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Point")
            .field("x", &self.x)
            .field("y", &self.y)
            .finish()
    }
}

// Display - 用于用户展示
impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

let p = Point { x: 1, y: 2 };
println!("{:?}", p);  // Debug: Point { x: 1, y: 2 }
println!("{}", p);    // Display: (1, 2)
```

### Clone 和 Copy

```rust
// Clone - 显式深拷贝
#[derive(Clone)]
struct Data {
    values: Vec<i32>,
}

let a = Data { values: vec![1, 2, 3] };
let b = a.clone();  // 深拷贝

// Copy - 隐式按位复制（只能用于简单类型）
#[derive(Copy, Clone)]
struct Point {
    x: i32,
    y: i32,
}

let p1 = Point { x: 1, y: 2 };
let p2 = p1;  // Copy，p1 仍然有效
println!("{} {}", p1.x, p2.x);  // 都能用
```

### PartialEq 和 Eq

```rust
// PartialEq - 部分相等（允许不满足自反性，如 NaN）
#[derive(PartialEq)]
struct User {
    name: String,
    age: u32,
}

let u1 = User { name: "Alice".into(), age: 30 };
let u2 = User { name: "Alice".into(), age: 30 };
assert!(u1 == u2);  // 使用 PartialEq

// Eq - 完全相等（自反、对称、传递）
#[derive(PartialEq, Eq)]
struct UserId(u64);

// Eq 是 PartialEq 的 marker trait
// 用于 HashMap 的 key
```

### PartialOrd 和 Ord

```rust
use std::cmp::Ordering;

#[derive(PartialEq, Eq)]
struct Score(u32);

// PartialOrd - 部分排序
impl PartialOrd for Score {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        self.0.partial_cmp(&other.0)
    }
}

// Ord - 完全排序
impl Ord for Score {
    fn cmp(&self, other: &Self) -> Ordering {
        self.0.cmp(&other.0)
    }
}

let mut scores = vec![Score(3), Score(1), Score(2)];
scores.sort();  // 需要 Ord
```

### Hash

```rust
use std::collections::HashMap;
use std::hash::{Hash, Hasher};

#[derive(PartialEq, Eq)]
struct Key {
    id: u64,
    name: String,
}

impl Hash for Key {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.id.hash(state);
        self.name.hash(state);
    }
}

let mut map: HashMap<Key, String> = HashMap::new();
map.insert(Key { id: 1, name: "foo".into() }, "value".into());
```

### Default

```rust
#[derive(Default)]
struct Config {
    debug: bool,      // false
    port: u16,        // 0
    name: String,     // ""
}

let config = Config::default();

// 自定义 Default
struct ServerConfig {
    port: u16,
    max_connections: usize,
}

impl Default for ServerConfig {
    fn default() -> Self {
        ServerConfig {
            port: 8080,
            max_connections: 1000,
        }
    }
}

// 部分覆盖
let config = ServerConfig {
    port: 3000,
    ..Default::default()
};
```

### From 和 Into

```rust
struct Wrapper(String);

// 实现 From
impl From<String> for Wrapper {
    fn from(s: String) -> Self {
        Wrapper(s)
    }
}

impl From<&str> for Wrapper {
    fn from(s: &str) -> Self {
        Wrapper(s.to_string())
    }
}

// Into 自动获得
let w: Wrapper = String::from("hello").into();
let w: Wrapper = "hello".into();

// 在函数参数中使用
fn process(w: impl Into<Wrapper>) {
    let w = w.into();
    // ...
}

process("hello");
process(String::from("world"));
```

### Deref 和 DerefMut

```rust
use std::ops::{Deref, DerefMut};

struct MyBox<T>(T);

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl<T> DerefMut for MyBox<T> {
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.0
    }
}

let mut b = MyBox(String::from("hello"));

// 自动解引用
println!("{}", b.len());  // 调用 String::len
b.push_str(" world");    // 调用 String::push_str
```

### Drop

```rust
struct Resource {
    name: String,
}

impl Drop for Resource {
    fn drop(&mut self) {
        println!("Dropping {}", self.name);
    }
}

{
    let r = Resource { name: "file".into() };
}  // 输出: Dropping file

// 手动 drop
let r = Resource { name: "connection".into() };
drop(r);  // 立即调用 drop
// r 不能再使用
```

### Iterator

```rust
struct Counter {
    count: u32,
    max: u32,
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.count < self.max {
            self.count += 1;
            Some(self.count)
        } else {
            None
        }
    }
}

let counter = Counter { count: 0, max: 5 };
for n in counter {
    println!("{}", n);  // 1, 2, 3, 4, 5
}
```

---

## 3. 泛型基础

### 泛型函数

```rust
// 泛型函数
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

let numbers = vec![34, 50, 25, 100, 65];
let result = largest(&numbers);

let chars = vec!['y', 'm', 'a', 'q'];
let result = largest(&chars);
```

### 泛型结构体

```rust
struct Point<T> {
    x: T,
    y: T,
}

// 不同类型
struct MixedPoint<T, U> {
    x: T,
    y: U,
}

let int_point = Point { x: 5, y: 10 };
let float_point = Point { x: 1.0, y: 4.0 };
let mixed = MixedPoint { x: 5, y: 4.0 };
```

### 泛型实现

```rust
struct Point<T> {
    x: T,
    y: T,
}

// 为所有 T 实现
impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

// 只为特定类型实现
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

// 只为满足约束的类型实现
impl<T: Clone> Point<T> {
    fn clone_x(&self) -> T {
        self.x.clone()
    }
}
```

### 泛型枚举

```rust
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}

// 自定义
enum Tree<T> {
    Leaf(T),
    Node {
        value: T,
        left: Box<Tree<T>>,
        right: Box<Tree<T>>,
    },
}
```

---

## 4. Trait Bound 约束

### 基本语法

```rust
// 语法 1：冒号
fn print<T: Display>(item: T) {
    println!("{}", item);
}

// 语法 2：impl Trait（更简洁）
fn print(item: impl Display) {
    println!("{}", item);
}

// 语法 3：where 子句（复杂情况）
fn complex<T, U>(t: T, u: U) -> String
where
    T: Display + Clone,
    U: Debug + PartialOrd,
{
    format!("{} - {:?}", t, u)
}
```

### 多重约束

```rust
use std::fmt::{Debug, Display};

// 使用 +
fn process<T: Display + Debug + Clone>(item: T) {
    println!("Display: {}", item);
    println!("Debug: {:?}", item);
    let cloned = item.clone();
}

// 使用 where（更清晰）
fn process<T>(item: T)
where
    T: Display + Debug + Clone,
{
    // ...
}
```

### 条件实现

```rust
use std::fmt::Display;

struct Wrapper<T> {
    value: T,
}

// 无条件实现
impl<T> Wrapper<T> {
    fn new(value: T) -> Self {
        Wrapper { value }
    }
}

// 条件实现：只有 T: Display 时才有 show 方法
impl<T: Display> Wrapper<T> {
    fn show(&self) {
        println!("{}", self.value);
    }
}

let w1 = Wrapper::new(5);
w1.show();  // ✅ i32 实现了 Display

struct NoDisplay;
let w2 = Wrapper::new(NoDisplay);
// w2.show();  // ❌ NoDisplay 没实现 Display
```

### 返回 impl Trait

```rust
// 返回实现了某 trait 的类型
fn make_iterator() -> impl Iterator<Item = i32> {
    (0..10).filter(|x| x % 2 == 0)
}

// 不需要暴露具体类型
let iter = make_iterator();
for n in iter {
    println!("{}", n);
}

// 注意：只能返回单一类型
fn make_iterator(ascending: bool) -> impl Iterator<Item = i32> {
    if ascending {
        (0..10).into_iter()
    } else {
        // ❌ 编译错误：不同的具体类型
        // (0..10).rev()

        // ✅ 需要用 Box<dyn Iterator>
        todo!()
    }
}
```

---

## 5. 关联类型

### 基本概念

```rust
// 关联类型是 trait 的一部分
pub trait Iterator {
    type Item;  // 关联类型

    fn next(&mut self) -> Option<Self::Item>;
}

// 实现时指定具体类型
impl Iterator for Counter {
    type Item = u32;  // 指定关联类型

    fn next(&mut self) -> Option<Self::Item> {
        // ...
    }
}
```

### 关联类型 vs 泛型参数

```rust
// 使用泛型参数：可以为同一类型实现多次
trait Convert<T> {
    fn convert(&self) -> T;
}

impl Convert<String> for i32 {
    fn convert(&self) -> String { self.to_string() }
}

impl Convert<f64> for i32 {
    fn convert(&self) -> f64 { *self as f64 }
}

// 使用关联类型：每个类型只能实现一次
trait IntoSomething {
    type Output;
    fn into_something(self) -> Self::Output;
}

impl IntoSomething for i32 {
    type Output = String;
    fn into_something(self) -> String { self.to_string() }
}

// ❌ 不能再为 i32 实现第二次
// impl IntoSomething for i32 {
//     type Output = f64;
//     ...
// }
```

### 关联类型约束

```rust
trait Container {
    type Item;

    fn add(&mut self, item: Self::Item);
    fn get(&self) -> Option<&Self::Item>;
}

// 使用关联类型约束
fn process_container<C>(container: &C)
where
    C: Container,
    C::Item: Display,  // 约束关联类型
{
    if let Some(item) = container.get() {
        println!("{}", item);
    }
}
```

---

## 6. 默认实现与覆盖

### 默认实现

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    // 默认实现
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.summarize_author())
    }
}

struct Tweet {
    username: String,
    content: String,
}

impl Summary for Tweet {
    // 只需实现必要的方法
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
    // summarize 使用默认实现
}

let tweet = Tweet {
    username: "rust_lang".into(),
    content: "Hello".into(),
};
println!("{}", tweet.summarize());  // (Read more from @rust_lang...)
```

### 覆盖默认实现

```rust
struct Article {
    author: String,
    title: String,
    content: String,
}

impl Summary for Article {
    fn summarize_author(&self) -> String {
        self.author.clone()
    }

    // 覆盖默认实现
    fn summarize(&self) -> String {
        format!("{}: {}", self.title, &self.content[..100])
    }
}
```

### 默认实现调用其他方法

```rust
pub trait Validate {
    fn validate_field(&self, field: &str) -> bool;

    fn is_valid(&self) -> bool {
        // 默认实现可以调用其他 trait 方法
        self.validate_field("name") && self.validate_field("email")
    }
}
```

---

## 7. Supertrait 继承

### 基本语法

```rust
use std::fmt::Display;

// OutlinePrint 要求实现 Display
trait OutlinePrint: Display {
    fn outline_print(&self) {
        let output = self.to_string();  // 可以使用 Display 的方法
        let len = output.len();
        println!("{}", "*".repeat(len + 4));
        println!("*{}*", " ".repeat(len + 2));
        println!("* {} *", output);
        println!("*{}*", " ".repeat(len + 2));
        println!("{}", "*".repeat(len + 4));
    }
}

struct Point {
    x: i32,
    y: i32,
}

// 必须先实现 Display
impl Display for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

// 然后才能实现 OutlinePrint
impl OutlinePrint for Point {}

let p = Point { x: 1, y: 2 };
p.outline_print();
```

### 多重继承

```rust
trait A {
    fn a(&self);
}

trait B {
    fn b(&self);
}

// C 继承 A 和 B
trait C: A + B {
    fn c(&self);
}

// 实现 C 的类型必须同时实现 A 和 B
struct MyType;

impl A for MyType {
    fn a(&self) { println!("A"); }
}

impl B for MyType {
    fn b(&self) { println!("B"); }
}

impl C for MyType {
    fn c(&self) { println!("C"); }
}
```

---

## 8. 孤儿规则

### 规则说明

```rust
// 孤儿规则：实现 trait 时，trait 或类型必须至少有一个是本地定义的

// ✅ 为本地类型实现外部 trait
struct MyType;
impl std::fmt::Display for MyType {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "MyType")
    }
}

// ✅ 为外部类型实现本地 trait
trait MyTrait {
    fn my_method(&self);
}
impl MyTrait for String {
    fn my_method(&self) {
        println!("{}", self);
    }
}

// ❌ 不能为外部类型实现外部 trait
// impl std::fmt::Display for Vec<i32> {
//     fn fmt(&self, ...) { ... }
// }
```

### Newtype 模式绕过

```rust
use std::fmt;

// 包装外部类型
struct Wrapper(Vec<String>);

// 现在可以实现外部 trait
impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

// 使用 Deref 使其透明
impl std::ops::Deref for Wrapper {
    type Target = Vec<String>;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

let w = Wrapper(vec!["hello".into(), "world".into()]);
println!("{}", w);  // [hello, world]
println!("len: {}", w.len());  // 通过 Deref 调用 Vec 方法
```

---

## 9. Trait 对象与动态分发

### 静态分发 vs 动态分发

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

// 静态分发：编译时确定具体类型
fn static_speak<T: Animal>(animal: &T) {
    animal.speak();  // 编译时内联
}

// 动态分发：运行时确定具体类型
fn dynamic_speak(animal: &dyn Animal) {
    animal.speak();  // 通过 vtable 调用
}
```

### Trait 对象

```rust
// Box<dyn Trait> - 堆上的 trait 对象
let animals: Vec<Box<dyn Animal>> = vec![
    Box::new(Dog),
    Box::new(Cat),
];

for animal in &animals {
    animal.speak();
}

// &dyn Trait - trait 对象引用
fn process(animal: &dyn Animal) {
    animal.speak();
}

process(&Dog);
process(&Cat);
```

### 对象安全

```rust
// 不是所有 trait 都能作为 trait 对象

// ✅ 对象安全的 trait
trait Animal {
    fn speak(&self);
    fn name(&self) -> String;
}

// ❌ 不是对象安全的 trait
trait Clone {
    fn clone(&self) -> Self;  // 返回 Self
}

trait FromStr {
    fn from_str(s: &str) -> Self;  // 关联函数返回 Self
}

// 对象安全要求：
// 1. 方法的返回类型不能是 Self
// 2. 方法不能有泛型类型参数
// 3. Self: Sized 的方法会被排除

// 可以用 where Self: Sized 排除特定方法
trait MixedTrait {
    fn object_safe_method(&self);

    fn not_object_safe(&self) -> Self
    where
        Self: Sized;  // 排除此方法，其余仍对象安全
}
```

### 性能对比

```rust
// 静态分发（默认）
// - 编译时单态化
// - 可以内联
// - 代码体积可能增大
// - 性能最优

// 动态分发（dyn Trait）
// - 运行时通过 vtable 调用
// - 无法内联
// - 代码体积小
// - 有间接调用开销

// 选择指南：
// - 默认使用静态分发
// - 需要异构集合时使用动态分发
// - 需要减小二进制体积时使用动态分发
```

---

## 10. 高级 Trait 特性

### 完全限定语法

```rust
trait Pilot {
    fn fly(&self);
}

trait Wizard {
    fn fly(&self);
}

struct Human;

impl Pilot for Human {
    fn fly(&self) { println!("Pilot flying"); }
}

impl Wizard for Human {
    fn fly(&self) { println!("Wizard flying"); }
}

impl Human {
    fn fly(&self) { println!("Human waving arms"); }
}

let person = Human;

// 默认调用直接实现
person.fly();  // Human waving arms

// 明确指定 trait
Pilot::fly(&person);   // Pilot flying
Wizard::fly(&person);  // Wizard flying

// 完全限定语法（关联函数需要）
<Human as Pilot>::fly(&person);
```

### 关联常量

```rust
trait Bounded {
    const MIN: Self;
    const MAX: Self;
}

impl Bounded for i32 {
    const MIN: Self = i32::MIN;
    const MAX: Self = i32::MAX;
}

fn print_bounds<T: Bounded + std::fmt::Display>() {
    println!("Range: {} to {}", T::MIN, T::MAX);
}

print_bounds::<i32>();  // Range: -2147483648 to 2147483647
```

### 泛型关联类型 (GAT)

```rust
// Rust 1.65+ 支持
trait Container {
    type Item<'a> where Self: 'a;

    fn get(&self, index: usize) -> Option<Self::Item<'_>>;
}

struct MyVec<T>(Vec<T>);

impl<T> Container for MyVec<T> {
    type Item<'a> = &'a T where T: 'a;

    fn get(&self, index: usize) -> Option<Self::Item<'_>> {
        self.0.get(index)
    }
}
```

### 标记 Trait

```rust
// 标记 trait 没有方法，只标记某种属性

// 标准库中的标记 trait
// Send - 可以跨线程转移所有权
// Sync - 可以跨线程共享引用
// Copy - 按位复制
// Sized - 编译时已知大小
// Unpin - 可以安全移动

// 自定义标记 trait
trait Marker {}

// 为满足条件的类型自动实现
impl<T: Clone + Default> Marker for T {}
```

---

## Pitfalls 陷阱

### 陷阱 1：忘记导入 trait

```rust
// ❌ 编译错误：method not found
let v = vec![1, 2, 3];
// v.iter().sum();  // 需要导入 Iterator trait

// ✅ 显式导入
use std::iter::Iterator;
let sum: i32 = v.iter().sum();

// ✅ 或者使用 prelude（某些 trait 自动导入）
// Iterator 实际上在 prelude 中，这里只是举例
```

### 陷阱 2：Trait Bound 过于严格

```rust
// ❌ 不必要的 Clone 约束
fn process<T: Clone + Display>(item: T) {
    println!("{}", item);
    // 根本没用到 Clone!
}

// ✅ 只要求实际需要的
fn process<T: Display>(item: T) {
    println!("{}", item);
}

// ❌ 不必要的 'static 生命周期
fn process<T: Display + 'static>(item: T) { ... }

// ✅ 除非真的需要，否则不要加 'static
fn process<T: Display>(item: T) { ... }
```

### 陷阱 3：关联类型混淆

```rust
trait Container {
    type Item;
    fn get(&self) -> &Self::Item;
}

// ❌ 忘记了关联类型也需要约束
fn print_item<C: Container>(c: &C) {
    // println!("{}", c.get());  // 错误：Item 没有实现 Display
}

// ✅ 正确约束关联类型
fn print_item<C: Container>(c: &C)
where
    C::Item: Display,
{
    println!("{}", c.get());
}
```

### 陷阱 4：Deref 滥用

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

// 问题：调用者可能不知道在用 MyString 还是 String
// 方法调用可能意外地使用了 String 的方法

// ✅ Deref 只应用于智能指针类型
// 对于组合，使用显式方法
impl MyString {
    fn as_str(&self) -> &str { &self.inner }
    fn len(&self) -> usize { self.inner.len() }
}
```

### 陷阱 5：orphan rule 绕过不当

```rust
// ❌ 滥用 newtype 包装所有外部类型
struct MyVec<T>(Vec<T>);  // 到处包装

// 问题：增加复杂性，需要实现所有方法

// ✅ 只在真正需要时使用 newtype
// 考虑是否可以：
// 1. 提交 PR 到上游添加 trait 实现
// 2. 使用组合而不是 newtype
// 3. 定义扩展 trait
trait VecExt<T> {
    fn custom_method(&self);
}

impl<T> VecExt<T> for Vec<T> {
    fn custom_method(&self) { ... }
}
```

### 陷阱 6：impl Trait 的限制

```rust
// ❌ impl Trait 不能用于多种类型
fn make_thing(flag: bool) -> impl Display {
    if flag {
        42  // i32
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

impl Display for Thing {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Thing::Number(n) => write!(f, "{}", n),
            Thing::Text(s) => write!(f, "{}", s),
        }
    }
}
```

### 陷阱 7：对象安全误解

```rust
trait NotObjectSafe {
    fn clone(&self) -> Self;  // 返回 Self
}

// ❌ 不能作为 trait 对象
// let x: Box<dyn NotObjectSafe> = ...;  // 编译错误

// ✅ 使用 where Self: Sized 使其部分对象安全
trait PartiallyObjectSafe {
    fn safe_method(&self);

    fn clone(&self) -> Self
    where
        Self: Sized;
}

// 现在可以作为 trait 对象（但 clone 不可用）
let x: Box<dyn PartiallyObjectSafe> = ...;
x.safe_method();  // ✅
// x.clone();  // ❌ 不可用
```

### 陷阱 8：忘记 derive 的前置条件

```rust
// ❌ 字段没有实现 Debug
struct Inner;

#[derive(Debug)]  // 编译错误！
struct Outer {
    inner: Inner,  // Inner 没有实现 Debug
}

// ✅ 确保所有字段都实现了所需 trait
#[derive(Debug)]
struct Inner;

#[derive(Debug)]
struct Outer {
    inner: Inner,
}
```

---

## Best Practices 最佳实践

### 1. 使用 derive 简化常见实现

```rust
// ✅ 推荐的 derive 组合
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct User {
    pub name: String,
    pub age: u32,
}

// 需要用作 HashMap key
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct UserId(String);

// 需要序列化
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
pub struct Config {
    pub debug: bool,
    pub port: u16,
}
```

### 2. 优先使用泛型而非 trait 对象

```rust
// ✅ 静态分发（更高效）
fn process<T: Display>(item: T) {
    println!("{}", item);
}

// 只在需要异构集合时使用 trait 对象
fn process_many(items: Vec<Box<dyn Display>>) {
    for item in items {
        println!("{}", item);
    }
}
```

### 3. 提供灵活的 API

```rust
// ✅ 使用 Into 接受多种类型
fn create_user(name: impl Into<String>) -> User {
    User { name: name.into() }
}

create_user("Alice");  // &str
create_user(String::from("Bob"));  // String

// ✅ 使用 AsRef 借用多种类型
fn read_file(path: impl AsRef<Path>) -> Result<String> {
    std::fs::read_to_string(path.as_ref())
}

read_file("config.toml");  // &str
read_file(PathBuf::from("config.toml"));  // PathBuf
```

### 4. 为 trait 提供默认实现

```rust
pub trait Handler {
    fn handle(&self, request: Request) -> Response;

    // 提供有用的默认实现
    fn handle_with_logging(&self, request: Request) -> Response {
        log::info!("Handling request: {:?}", request);
        let response = self.handle(request);
        log::info!("Response: {:?}", response);
        response
    }

    fn is_enabled(&self) -> bool {
        true  // 合理的默认值
    }
}
```

### 5. 使用扩展 trait 添加方法

```rust
// 为标准库类型添加方法
trait StringExt {
    fn truncate_with_ellipsis(&self, max_len: usize) -> String;
}

impl StringExt for str {
    fn truncate_with_ellipsis(&self, max_len: usize) -> String {
        if self.len() <= max_len {
            self.to_string()
        } else {
            format!("{}...", &self[..max_len - 3])
        }
    }
}

// 使用
let s = "Hello, World!".truncate_with_ellipsis(8);
assert_eq!(s, "Hello...");
```

### 6. 文档化 trait 的约定

```rust
/// 可序列化为自定义格式的类型。
///
/// # 实现注意事项
///
/// - `serialize` 的输出必须能被 `deserialize` 解析
/// - 序列化必须是确定性的（相同输入产生相同输出）
///
/// # 示例
///
/// ```
/// impl Serializable for MyType {
///     fn serialize(&self) -> String {
///         format!("MyType:{}", self.value)
///     }
///
///     fn deserialize(s: &str) -> Result<Self, Error> {
///         let value = s.strip_prefix("MyType:")
///             .ok_or(Error::InvalidFormat)?
///             .parse()?;
///         Ok(MyType { value })
///     }
/// }
/// ```
pub trait Serializable {
    fn serialize(&self) -> String;
    fn deserialize(s: &str) -> Result<Self, Error> where Self: Sized;
}
```

### 7. 合理使用 blanket implementation

```rust
// blanket implementation: 为满足条件的所有类型实现 trait
trait Printable {
    fn print(&self);
}

// 为所有实现 Display 的类型自动实现 Printable
impl<T: Display> Printable for T {
    fn print(&self) {
        println!("{}", self);
    }
}

// 现在所有 Display 类型都有 print 方法
42.print();
"hello".print();
```

---

## Case Studies 案例研究

### 案例 1：构建 Iterator 适配器

```rust
/// 自定义 Iterator 适配器：每 N 个元素取一个
struct TakeEvery<I> {
    iter: I,
    n: usize,
    current: usize,
}

impl<I: Iterator> Iterator for TakeEvery<I> {
    type Item = I::Item;

    fn next(&mut self) -> Option<Self::Item> {
        loop {
            let item = self.iter.next()?;
            self.current += 1;

            if self.current % self.n == 0 {
                return Some(item);
            }
        }
    }
}

// 扩展 trait
trait IteratorExt: Iterator + Sized {
    fn take_every(self, n: usize) -> TakeEvery<Self> {
        TakeEvery {
            iter: self,
            n,
            current: 0,
        }
    }
}

// 为所有 Iterator 实现
impl<I: Iterator> IteratorExt for I {}

// 使用
fn main() {
    let numbers: Vec<i32> = (1..=20).take_every(5).collect();
    assert_eq!(numbers, vec![5, 10, 15, 20]);
}
```

### 案例 2：类型安全的 Builder

```rust
use std::marker::PhantomData;

// 类型状态
struct NoTitle;
struct HasTitle;
struct NoContent;
struct HasContent;

struct PageBuilder<TitleState, ContentState> {
    title: Option<String>,
    content: Option<String>,
    _marker: PhantomData<(TitleState, ContentState)>,
}

impl PageBuilder<NoTitle, NoContent> {
    pub fn new() -> Self {
        PageBuilder {
            title: None,
            content: None,
            _marker: PhantomData,
        }
    }
}

impl<C> PageBuilder<NoTitle, C> {
    pub fn title(self, title: impl Into<String>) -> PageBuilder<HasTitle, C> {
        PageBuilder {
            title: Some(title.into()),
            content: self.content,
            _marker: PhantomData,
        }
    }
}

impl<T> PageBuilder<T, NoContent> {
    pub fn content(self, content: impl Into<String>) -> PageBuilder<T, HasContent> {
        PageBuilder {
            title: self.title,
            content: Some(content.into()),
            _marker: PhantomData,
        }
    }
}

// 只有设置了标题和内容后才能 build
impl PageBuilder<HasTitle, HasContent> {
    pub fn build(self) -> Page {
        Page {
            title: self.title.unwrap(),
            content: self.content.unwrap(),
        }
    }
}

struct Page {
    title: String,
    content: String,
}

// 使用
fn main() {
    // ✅ 编译通过
    let page = PageBuilder::new()
        .title("Hello")
        .content("World")
        .build();

    // ❌ 编译错误：没有设置 title
    // let page = PageBuilder::new()
    //     .content("World")
    //     .build();
}
```

### 案例 3：插件系统

```rust
use std::collections::HashMap;

/// 插件 trait
pub trait Plugin: Send + Sync {
    /// 插件名称
    fn name(&self) -> &str;

    /// 初始化
    fn init(&mut self) -> Result<(), PluginError>;

    /// 处理事件
    fn handle_event(&self, event: &Event) -> Result<(), PluginError>;

    /// 关闭
    fn shutdown(&mut self) -> Result<(), PluginError> {
        Ok(())  // 默认实现
    }
}

/// 插件管理器
pub struct PluginManager {
    plugins: HashMap<String, Box<dyn Plugin>>,
}

impl PluginManager {
    pub fn new() -> Self {
        PluginManager {
            plugins: HashMap::new(),
        }
    }

    pub fn register(&mut self, plugin: Box<dyn Plugin>) -> Result<(), PluginError> {
        let name = plugin.name().to_string();
        if self.plugins.contains_key(&name) {
            return Err(PluginError::AlreadyRegistered(name));
        }
        self.plugins.insert(name, plugin);
        Ok(())
    }

    pub fn init_all(&mut self) -> Result<(), PluginError> {
        for plugin in self.plugins.values_mut() {
            plugin.init()?;
        }
        Ok(())
    }

    pub fn broadcast_event(&self, event: &Event) -> Result<(), PluginError> {
        for plugin in self.plugins.values() {
            plugin.handle_event(event)?;
        }
        Ok(())
    }

    pub fn shutdown_all(&mut self) -> Result<(), PluginError> {
        for plugin in self.plugins.values_mut() {
            plugin.shutdown()?;
        }
        Ok(())
    }
}

// 具体插件实现
struct LoggingPlugin {
    initialized: bool,
}

impl Plugin for LoggingPlugin {
    fn name(&self) -> &str { "logging" }

    fn init(&mut self) -> Result<(), PluginError> {
        println!("Logging plugin initialized");
        self.initialized = true;
        Ok(())
    }

    fn handle_event(&self, event: &Event) -> Result<(), PluginError> {
        println!("Event: {:?}", event);
        Ok(())
    }
}
```

### 案例 4：领域特定语言 (DSL)

```rust
/// 查询构建器 DSL
pub trait QueryBuilder {
    type Output;

    fn build(self) -> Self::Output;
}

pub struct Select<T> {
    table: String,
    columns: Vec<String>,
    conditions: Vec<Condition>,
    _marker: std::marker::PhantomData<T>,
}

pub struct Condition {
    column: String,
    op: Op,
    value: Value,
}

pub enum Op {
    Eq,
    Ne,
    Gt,
    Lt,
    Like,
}

pub enum Value {
    Int(i64),
    Str(String),
    Bool(bool),
}

impl<T> Select<T> {
    pub fn from(table: &str) -> Self {
        Select {
            table: table.to_string(),
            columns: vec!["*".to_string()],
            conditions: vec![],
            _marker: std::marker::PhantomData,
        }
    }

    pub fn columns(mut self, cols: &[&str]) -> Self {
        self.columns = cols.iter().map(|s| s.to_string()).collect();
        self
    }

    pub fn where_eq(mut self, column: &str, value: impl Into<Value>) -> Self {
        self.conditions.push(Condition {
            column: column.to_string(),
            op: Op::Eq,
            value: value.into(),
        });
        self
    }

    pub fn where_like(mut self, column: &str, pattern: &str) -> Self {
        self.conditions.push(Condition {
            column: column.to_string(),
            op: Op::Like,
            value: Value::Str(pattern.to_string()),
        });
        self
    }
}

impl<T> QueryBuilder for Select<T> {
    type Output = String;

    fn build(self) -> String {
        let mut sql = format!(
            "SELECT {} FROM {}",
            self.columns.join(", "),
            self.table
        );

        if !self.conditions.is_empty() {
            sql.push_str(" WHERE ");
            let conditions: Vec<String> = self.conditions
                .iter()
                .map(|c| format!("{} {} {}", c.column, c.op, c.value))
                .collect();
            sql.push_str(&conditions.join(" AND "));
        }

        sql
    }
}

// 实现 Display 和 Into
impl std::fmt::Display for Op {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Op::Eq => write!(f, "="),
            Op::Ne => write!(f, "!="),
            Op::Gt => write!(f, ">"),
            Op::Lt => write!(f, "<"),
            Op::Like => write!(f, "LIKE"),
        }
    }
}

impl std::fmt::Display for Value {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Value::Int(i) => write!(f, "{}", i),
            Value::Str(s) => write!(f, "'{}'", s),
            Value::Bool(b) => write!(f, "{}", b),
        }
    }
}

impl From<i64> for Value {
    fn from(v: i64) -> Self { Value::Int(v) }
}

impl From<&str> for Value {
    fn from(v: &str) -> Self { Value::Str(v.to_string()) }
}

impl From<bool> for Value {
    fn from(v: bool) -> Self { Value::Bool(v) }
}

// 使用
fn main() {
    let query = Select::<User>::from("users")
        .columns(&["id", "name", "email"])
        .where_eq("status", "active")
        .where_like("name", "%alice%")
        .build();

    println!("{}", query);
    // SELECT id, name, email FROM users WHERE status = 'active' AND name LIKE '%alice%'
}
```

### 案例 5：中间件模式

```rust
use std::future::Future;
use std::pin::Pin;

/// 请求处理中间件
pub trait Middleware: Send + Sync {
    fn handle<'a>(
        &'a self,
        request: Request,
        next: Next<'a>,
    ) -> Pin<Box<dyn Future<Output = Response> + Send + 'a>>;
}

pub struct Request {
    pub path: String,
    pub method: String,
    pub headers: HashMap<String, String>,
}

pub struct Response {
    pub status: u16,
    pub body: String,
}

pub struct Next<'a> {
    middlewares: &'a [Box<dyn Middleware>],
    endpoint: &'a dyn Fn(Request) -> Response,
}

impl<'a> Next<'a> {
    pub async fn run(mut self, request: Request) -> Response {
        if let Some((first, rest)) = self.middlewares.split_first() {
            let next = Next {
                middlewares: rest,
                endpoint: self.endpoint,
            };
            first.handle(request, next).await
        } else {
            (self.endpoint)(request)
        }
    }
}

// 日志中间件
struct LoggingMiddleware;

impl Middleware for LoggingMiddleware {
    fn handle<'a>(
        &'a self,
        request: Request,
        next: Next<'a>,
    ) -> Pin<Box<dyn Future<Output = Response> + Send + 'a>> {
        Box::pin(async move {
            println!("Request: {} {}", request.method, request.path);
            let response = next.run(request).await;
            println!("Response: {}", response.status);
            response
        })
    }
}

// 认证中间件
struct AuthMiddleware {
    secret: String,
}

impl Middleware for AuthMiddleware {
    fn handle<'a>(
        &'a self,
        request: Request,
        next: Next<'a>,
    ) -> Pin<Box<dyn Future<Output = Response> + Send + 'a>> {
        Box::pin(async move {
            if let Some(token) = request.headers.get("Authorization") {
                if token == &self.secret {
                    return next.run(request).await;
                }
            }
            Response {
                status: 401,
                body: "Unauthorized".to_string(),
            }
        })
    }
}
```

---

## 总结

### 核心概念

1. **Trait**: 定义共享行为的接口
2. **泛型**: 参数化类型，实现代码复用
3. **Trait Bound**: 约束泛型类型必须实现的 trait
4. **关联类型**: trait 中的类型占位符
5. **Trait 对象**: 动态分发，运行时多态

### 选择指南

```
需要多态？
├─ 编译时确定类型 → 泛型 + trait bound
└─ 运行时确定类型 → trait 对象 (dyn Trait)

需要为类型添加方法？
├─ 你拥有类型或 trait → 直接实现
└─ 两者都不拥有 → newtype 包装或扩展 trait

trait 设计？
├─ 实现者需要指定类型 → 关联类型
├─ 调用者需要指定类型 → 泛型参数
└─ 有合理默认行为 → 提供默认实现
```

### 下一步

学习完 Trait 和泛型后，继续学习：
- [07-concurrency.md](07-concurrency.md) - 并发和异步
- [08-common-patterns.md](08-common-patterns.md) - 常见模式

---

*上一章：[05-smart-pointers.md](05-smart-pointers.md) | 下一章：[07-concurrency.md](07-concurrency.md)*
