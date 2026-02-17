# 类型系统、枚举与 Option/Result

> 这是 Rust 最强大的特性之一。如果你有 Haskell/OCaml 背景，这些概念会非常熟悉。

## 目录

- [1. 结构体（Struct）](#1-结构体struct)
- [2. 枚举（Enum）](#2-枚举enum)
- [3. Option 类型](#3-option-类型)
- [4. Result 类型](#4-result-类型)
- [5. 模式匹配](#5-模式匹配)
- [6. if let 和 while let](#6-if-let-和-while-let)
- [7. 类型别名](#7-类型别名)
- [8. 泛型基础](#8-泛型基础)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. 结构体（Struct）

### 基本结构体

```rust
// 定义
struct User {
    name: String,
    email: String,
    age: u32,
    active: bool,
}

// 创建实例
let user = User {
    name: String::from("Alice"),
    email: String::from("alice@example.com"),
    age: 30,
    active: true,
};

// 访问字段
println!("Name: {}", user.name);
```

**对比 TypeScript**：

```typescript
interface User {
    name: string;
    email: string;
    age: number;
    active: boolean;
}

const user: User = {
    name: "Alice",
    email: "alice@example.com",
    age: 30,
    active: true,
};
```

### 字段简写和更新语法

```rust
fn create_user(name: String, email: String) -> User {
    User {
        name,    // 字段简写（同 ES6）
        email,
        age: 0,
        active: true,
    }
}

// 结构体更新语法
let user2 = User {
    name: String::from("Bob"),
    ..user  // 其他字段从 user 复制
};
// 注意：user 的 email 被 move 了，user 可能不再有效
```

### 元组结构体

```rust
// 没有命名字段
struct Point(f64, f64);
struct Color(u8, u8, u8);

let point = Point(1.0, 2.0);
println!("x: {}", point.0);

let red = Color(255, 0, 0);
```

### 单元结构体

```rust
// 没有字段，用于 trait 实现
struct Marker;

impl SomeTrait for Marker {
    // ...
}
```

### 方法和关联函数

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 关联函数（类似静态方法）- 没有 self
    fn new(width: u32, height: u32) -> Self {
        Rectangle { width, height }
    }

    fn square(size: u32) -> Self {
        Rectangle { width: size, height: size }
    }

    // 方法 - 有 &self
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn perimeter(&self) -> u32 {
        2 * (self.width + self.height)
    }

    // 可变方法 - 有 &mut self
    fn resize(&mut self, width: u32, height: u32) {
        self.width = width;
        self.height = height;
    }

    // 消费方法 - 有 self（获取所有权）
    fn into_square(self) -> Rectangle {
        let size = self.width.max(self.height);
        Rectangle { width: size, height: size }
    }
}

// 使用
let rect = Rectangle::new(30, 50);  // 关联函数
println!("Area: {}", rect.area());   // 方法

let mut rect2 = Rectangle::square(10);
rect2.resize(20, 30);
```

**对比 TypeScript**：

```typescript
class Rectangle {
    constructor(public width: number, public height: number) {}

    static square(size: number): Rectangle {
        return new Rectangle(size, size);
    }

    area(): number {
        return this.width * this.height;
    }
}
```

---

## 2. 枚举（Enum）

### 基本枚举

```rust
enum Direction {
    North,
    South,
    East,
    West,
}

let dir = Direction::North;
```

### 带数据的枚举（代数数据类型）

```rust
enum Message {
    Quit,                        // 没有数据
    Move { x: i32, y: i32 },    // 命名字段（类似结构体）
    Write(String),               // 单个值
    ChangeColor(u8, u8, u8),    // 元组形式
}

let msg1 = Message::Quit;
let msg2 = Message::Move { x: 10, y: 20 };
let msg3 = Message::Write(String::from("Hello"));
let msg4 = Message::ChangeColor(255, 0, 0);
```

**对比 Haskell**：

```haskell
data Message = Quit
             | Move { x :: Int, y :: Int }
             | Write String
             | ChangeColor Int Int Int
```

**对比 TypeScript**：

```typescript
type Message =
    | { type: 'quit' }
    | { type: 'move'; x: number; y: number }
    | { type: 'write'; text: string }
    | { type: 'changeColor'; r: number; g: number; b: number };
```

### 枚举方法

```rust
impl Message {
    fn call(&self) {
        match self {
            Message::Quit => println!("Quit"),
            Message::Move { x, y } => println!("Move to ({}, {})", x, y),
            Message::Write(text) => println!("Write: {}", text),
            Message::ChangeColor(r, g, b) => println!("Color: ({}, {}, {})", r, g, b),
        }
    }
}

let msg = Message::Write(String::from("Hello"));
msg.call();  // "Write: Hello"
```

### C 风格枚举

```rust
#[repr(u8)]
enum Status {
    Active = 1,
    Inactive = 2,
    Pending = 3,
}

let status = Status::Active;
println!("Value: {}", status as u8);  // 1
```

---

## 3. Option 类型

### 定义

```rust
// 标准库定义
enum Option<T> {
    Some(T),
    None,
}
```

**Rust 没有 null！** 使用 `Option<T>` 表示可能不存在的值。

### 基本使用

```rust
let some_number: Option<i32> = Some(5);
let no_number: Option<i32> = None;

// 必须处理 None 的情况
match some_number {
    Some(n) => println!("Number: {}", n),
    None => println!("No number"),
}
```

### 常用方法

```rust
let opt: Option<i32> = Some(5);

// 判断
opt.is_some()  // true
opt.is_none()  // false

// 获取值（可能 panic）
opt.unwrap()           // 5，但 None 会 panic！
opt.expect("message")  // 同上，但自定义 panic 消息

// 安全获取值
opt.unwrap_or(0)              // 5，None 时返回 0
opt.unwrap_or_default()       // 5，None 时返回 T::default()
opt.unwrap_or_else(|| 0)      // 5，None 时调用闭包

// 转换
opt.map(|n| n * 2)                // Some(10)
opt.and_then(|n| Some(n * 2))     // Some(10)，用于链式 Option
opt.filter(|&n| n > 3)            // Some(5)

// 比较
opt == Some(5)  // true
opt == None     // false

// 转换为 Result
opt.ok_or("error")  // Ok(5) 或 Err("error")
```

### Option 链式调用

```rust
fn get_user(id: u32) -> Option<User> { /* ... */ }
fn get_email(user: &User) -> Option<&str> { /* ... */ }
fn parse_domain(email: &str) -> Option<&str> { /* ... */ }

// 链式调用
let domain = get_user(1)
    .as_ref()  // Option<&User>
    .and_then(|user| get_email(user))
    .and_then(|email| parse_domain(email));

// 使用 ? 语法（在返回 Option 的函数中）
fn get_domain(id: u32) -> Option<String> {
    let user = get_user(id)?;
    let email = get_email(&user)?;
    let domain = parse_domain(email)?;
    Some(domain.to_string())
}
```

---

## 4. Result 类型

### 定义

```rust
// 标准库定义
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

用于表示可能失败的操作。

### 基本使用

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // ? 自动传播错误
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// 处理结果
match read_file("hello.txt") {
    Ok(contents) => println!("Contents: {}", contents),
    Err(error) => eprintln!("Error: {}", error),
}
```

### 常用方法

```rust
let result: Result<i32, &str> = Ok(5);

// 判断
result.is_ok()   // true
result.is_err()  // false

// 获取值
result.unwrap()           // 5，但 Err 会 panic
result.expect("message")  // 自定义 panic 消息
result.unwrap_or(0)       // 5，Err 时返回 0
result.unwrap_or_else(|_| 0)  // 5，Err 时调用闭包

// 转换
result.map(|n| n * 2)           // Ok(10)
result.map_err(|e| format!("{}", e))  // 转换错误类型

// 链式调用
result.and_then(|n| Ok(n * 2))  // Ok(10)

// 转换为 Option
result.ok()   // Some(5)
result.err()  // None
```

### ? 操作符

```rust
// ? 是以下代码的语法糖
fn read_file(path: &str) -> Result<String, io::Error> {
    let file = File::open(path)?;
    // 等价于：
    // let file = match File::open(path) {
    //     Ok(f) => f,
    //     Err(e) => return Err(e),
    // };

    // ...
}
```

**? 的工作原理**：
1. `Ok(value)` → 解包得到 `value`，继续执行
2. `Err(error)` → 立即返回 `Err(error)`，可能进行类型转换

### 自定义错误类型

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error: {0}")]
    Parse(#[from] std::num::ParseIntError),

    #[error("Page not found: {0}")]
    PageNotFound(String),

    #[error("Invalid input: {message}")]
    InvalidInput { message: String },
}

pub type Result<T> = std::result::Result<T, AppError>;

fn load_page(id: &str) -> Result<Page> {
    if id.is_empty() {
        return Err(AppError::InvalidInput {
            message: "ID cannot be empty".to_string(),
        });
    }
    // ...
}
```

---

## 5. 模式匹配

### match 表达式

```rust
let number = 13;

match number {
    // 精确匹配
    1 => println!("One"),

    // 多个值
    2 | 3 | 5 | 7 | 11 => println!("Prime"),

    // 范围
    13..=19 => println!("Teen"),

    // 绑定变量
    n @ 20..=29 => println!("Twenty-something: {}", n),

    // 通配符
    _ => println!("Other"),
}
```

### 解构

```rust
// 元组解构
let point = (3, 5);
match point {
    (0, 0) => println!("Origin"),
    (x, 0) => println!("On x-axis at {}", x),
    (0, y) => println!("On y-axis at {}", y),
    (x, y) => println!("At ({}, {})", x, y),
}

// 结构体解构
struct Point { x: i32, y: i32 }
let point = Point { x: 0, y: 7 };

match point {
    Point { x: 0, y } => println!("On y-axis at {}", y),
    Point { x, y: 0 } => println!("On x-axis at {}", x),
    Point { x, y } => println!("At ({}, {})", x, y),
}

// 枚举解构
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
}

let msg = Message::Move { x: 10, y: 20 };

match msg {
    Message::Quit => println!("Quit"),
    Message::Move { x, y } => println!("Move to ({}, {})", x, y),
    Message::Write(text) => println!("Write: {}", text),
}
```

### 守卫条件

```rust
let num = Some(4);

match num {
    Some(x) if x < 5 => println!("Less than 5: {}", x),
    Some(x) => println!("{}", x),
    None => (),
}
```

### 嵌套解构

```rust
enum Color {
    Rgb(u8, u8, u8),
    Hsv(u8, u8, u8),
}

enum Message {
    ChangeColor(Color),
    // ...
}

let msg = Message::ChangeColor(Color::Rgb(255, 0, 0));

match msg {
    Message::ChangeColor(Color::Rgb(r, g, b)) => {
        println!("RGB: ({}, {}, {})", r, g, b);
    }
    Message::ChangeColor(Color::Hsv(h, s, v)) => {
        println!("HSV: ({}, {}, {})", h, s, v);
    }
    // ...
}
```

---

## 6. if let 和 while let

### if let

当只关心一种模式时，`if let` 比 `match` 更简洁：

```rust
let some_value = Some(5);

// 使用 match
match some_value {
    Some(x) => println!("Value: {}", x),
    None => (),
}

// 使用 if let（更简洁）
if let Some(x) = some_value {
    println!("Value: {}", x);
}

// 带 else
if let Some(x) = some_value {
    println!("Value: {}", x);
} else {
    println!("No value");
}
```

### while let

```rust
let mut stack = vec![1, 2, 3];

// 循环直到 pop 返回 None
while let Some(top) = stack.pop() {
    println!("{}", top);
}
// 输出: 3, 2, 1
```

### let else

Rust 1.65 引入的语法：

```rust
fn process(value: Option<i32>) {
    // 如果模式不匹配，必须发散（return, break, panic 等）
    let Some(x) = value else {
        println!("No value");
        return;
    };

    // 这里 x 已经是 i32，不是 Option<i32>
    println!("Value: {}", x);
}
```

---

## 7. 类型别名

```rust
// 简化长类型
type Result<T> = std::result::Result<T, std::io::Error>;

// 复杂类型别名
type Thunk = Box<dyn Fn() + Send + 'static>;

// 泛型类型别名
type GenericResult<T, E = String> = std::result::Result<T, E>;

// 使用
fn write_file(path: &str) -> Result<()> {
    // ...
    Ok(())
}
```

---

## 8. 泛型基础

### 泛型函数

```rust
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

### 泛型方法

```rust
impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

// 特定类型的方法
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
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
```

---

## Pitfalls 陷阱

### 陷阱 1：忘记 Option 是枚举

```rust
let x: Option<i32> = Some(5);

// ❌ 错误：不能直接使用
// let y = x + 1;

// ✅ 必须先解包
let y = x.map(|n| n + 1);  // Some(6)
let y = x.unwrap() + 1;    // 5 + 1 = 6（但可能 panic）
```

### 陷阱 2：过度使用 unwrap

```rust
// ❌ 危险：生产代码中可能 panic
let value = some_option.unwrap();

// ✅ 安全处理
let value = some_option.unwrap_or(default);
let value = some_option.unwrap_or_else(|| compute_default());

// ✅ 传播错误
let value = some_option.ok_or("Error message")?;
```

### 陷阱 3：match 穷尽性

```rust
enum Status {
    Active,
    Inactive,
    Pending,
}

let status = Status::Active;

// ❌ 编译错误：non-exhaustive patterns
// match status {
//     Status::Active => println!("Active"),
// }

// ✅ 必须处理所有情况
match status {
    Status::Active => println!("Active"),
    Status::Inactive => println!("Inactive"),
    Status::Pending => println!("Pending"),
}

// 或使用通配符
match status {
    Status::Active => println!("Active"),
    _ => println!("Other"),
}
```

### 陷阱 4：结构体更新语法和所有权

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
    ..user1  // email 被 move 了！
};

// ❌ 错误：user1.email 已经被 move
// println!("{}", user1.email);

// ✅ user1.age 还能用（u32 实现了 Copy）
println!("{}", user1.age);

// ✅ user1.name 还能用（没有被 ..user1 覆盖）
// 注意：这里是因为 name 被显式设置了新值
```

### 陷阱 5：? 操作符的类型不匹配

```rust
use std::io;
use std::num::ParseIntError;

// ❌ 错误：? 返回的错误类型不同
// fn parse_and_read(s: &str) -> Result<i32, io::Error> {
//     let num: i32 = s.parse()?;  // 返回 ParseIntError
//     Ok(num)
// }

// ✅ 使用统一的错误类型
fn parse_and_read(s: &str) -> Result<i32, Box<dyn std::error::Error>> {
    let num: i32 = s.parse()?;
    Ok(num)
}

// ✅ 或者手动转换
fn parse_and_read2(s: &str) -> Result<i32, io::Error> {
    let num: i32 = s.parse()
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
    Ok(num)
}
```

### 陷阱 6：Option/Result 的引用

```rust
let opt: Option<String> = Some(String::from("hello"));

// ❌ 这会 move String
// let s = opt.unwrap();
// println!("{:?}", opt);  // 错误：opt 已经被 move

// ✅ 借用 Option 中的值
let s: Option<&String> = opt.as_ref();
println!("{:?}", opt);  // 仍然有效

// ✅ 可变借用
let mut opt = Some(String::from("hello"));
if let Some(s) = opt.as_mut() {
    s.push_str(" world");
}
```

### 陷阱 7：match 中的引用

```rust
let opt = Some(String::from("hello"));

// ❌ 这会 move String
// match opt {
//     Some(s) => println!("{}", s),
//     None => (),
// }
// println!("{:?}", opt);  // 错误

// ✅ 使用 ref 借用
match opt {
    Some(ref s) => println!("{}", s),
    None => (),
}
println!("{:?}", opt);  // 仍然有效

// ✅ 或者 match 引用
match &opt {
    Some(s) => println!("{}", s),
    None => (),
}
```

### 陷阱 8：泛型类型推断失败

```rust
// ❌ 编译器无法推断类型
// let result = "42".parse();

// ✅ 方法 1：类型标注
let result: i32 = "42".parse().unwrap();

// ✅ 方法 2：turbofish 语法
let result = "42".parse::<i32>().unwrap();

// ✅ 方法 3：在后续使用中推断
let result = "42".parse().unwrap();
let doubled: i32 = result * 2;  // 这里推断出 result 是 i32
```

---

## Best Practices 最佳实践

### 1. 优先使用 Option 而不是哨兵值

```rust
// ❌ 不好：使用特殊值表示"无"
fn find_index(arr: &[i32], target: i32) -> i32 {
    for (i, &x) in arr.iter().enumerate() {
        if x == target {
            return i as i32;
        }
    }
    -1  // 哨兵值
}

// ✅ 好：使用 Option
fn find_index(arr: &[i32], target: i32) -> Option<usize> {
    for (i, &x) in arr.iter().enumerate() {
        if x == target {
            return Some(i);
        }
    }
    None
}
```

### 2. 使用 ? 简化错误处理

```rust
// ❌ 冗长
fn read_config() -> Result<Config, Error> {
    let file = match File::open("config.toml") {
        Ok(f) => f,
        Err(e) => return Err(e.into()),
    };
    let contents = match read_to_string(file) {
        Ok(s) => s,
        Err(e) => return Err(e.into()),
    };
    // ...
}

// ✅ 简洁
fn read_config() -> Result<Config, Error> {
    let file = File::open("config.toml")?;
    let contents = read_to_string(file)?;
    // ...
}
```

### 3. 为自定义类型派生常用 trait

```rust
// ✅ 推荐的组合
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct User {
    pub name: String,
    pub email: String,
}

// 如果需要哈希
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct UserId(String);

// 如果需要序列化
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Config {
    // ...
}
```

### 4. 使用 enum 而不是 bool 参数

```rust
// ❌ 不好：bool 参数不清晰
fn process_data(data: &str, validate: bool, transform: bool) {
    // validate 和 transform 是什么意思？
}

process_data("hello", true, false);  // 不清晰

// ✅ 好：使用 enum
enum Validation { Enabled, Disabled }
enum Transform { Uppercase, Lowercase, None }

fn process_data(data: &str, validate: Validation, transform: Transform) {
    // ...
}

process_data("hello", Validation::Enabled, Transform::Uppercase);  // 清晰
```

### 5. 使用 newtype 模式增加类型安全

```rust
// ❌ 不好：容易混淆的参数
fn create_user(name: String, email: String, id: String) {
    // name 和 email 都是 String，容易传错
}

// ✅ 好：使用 newtype
struct UserName(String);
struct Email(String);
struct UserId(String);

fn create_user(name: UserName, email: Email, id: UserId) {
    // 类型不同，不会混淆
}
```

### 6. 提供有意义的错误信息

```rust
// ❌ 不好
fn parse_config(s: &str) -> Result<Config, String> {
    Err("parse error".to_string())
}

// ✅ 好
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("Invalid format at line {line}: {message}")]
    InvalidFormat { line: usize, message: String },

    #[error("Missing required field: {0}")]
    MissingField(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
}
```

### 7. 使用 impl Trait 简化返回类型

```rust
// ❌ 复杂的返回类型
fn make_iterator() -> Box<dyn Iterator<Item = i32>> {
    Box::new((0..10).filter(|x| x % 2 == 0))
}

// ✅ 使用 impl Trait
fn make_iterator() -> impl Iterator<Item = i32> {
    (0..10).filter(|x| x % 2 == 0)
}
```

---

## Case Studies 案例研究

### 案例 1：领域模型设计

```rust
use uuid::Uuid;
use chrono::{DateTime, Utc};

// 使用 newtype 增加类型安全
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct PageId(Uuid);

impl PageId {
    pub fn new() -> Self {
        PageId(Uuid::new_v4())
    }
}

impl std::str::FromStr for PageId {
    type Err = uuid::Error;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        Ok(PageId(Uuid::parse_str(s)?))
    }
}

// 枚举表示状态
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum BlockKind {
    Note,
    Query { source: String },
    CompoundBlock { children: Vec<BlockId> },
}

// 完整的领域模型
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Block {
    pub id: BlockId,
    pub kind: BlockKind,
    pub content: String,
    pub properties: HashMap<String, PropertyValue>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

// 属性值使用枚举
#[derive(Debug, Clone, PartialEq)]
pub enum PropertyValue {
    String(String),
    Number(f64),
    Boolean(bool),
    Date(DateTime<Utc>),
    Reference(NodeId),
    List(Vec<PropertyValue>),
}
```

### 案例 2：错误处理层次

```rust
use thiserror::Error;

// 底层错误
#[derive(Error, Debug)]
pub enum ParseError {
    #[error("Invalid YAML at line {line}: {message}")]
    InvalidYaml { line: usize, message: String },

    #[error("Invalid block syntax: {0}")]
    InvalidBlockSyntax(String),
}

// 中层错误
#[derive(Error, Debug)]
pub enum StorageError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error: {0}")]
    Parse(#[from] ParseError),

    #[error("Database error: {0}")]
    Database(#[from] rusqlite::Error),
}

// 顶层错误
#[derive(Error, Debug)]
pub enum AppError {
    #[error("Storage error: {0}")]
    Storage(#[from] StorageError),

    #[error("Page not found: {0}")]
    PageNotFound(PageId),

    #[error("Validation error: {0}")]
    Validation(String),
}

// 各层的 Result 类型别名
pub type ParseResult<T> = Result<T, ParseError>;
pub type StorageResult<T> = Result<T, StorageError>;
pub type AppResult<T> = Result<T, AppError>;

// 使用示例
fn load_page(id: PageId) -> AppResult<Page> {
    let path = get_page_path(&id)?;  // 可能返回 StorageError
    let content = std::fs::read_to_string(&path)?;  // io::Error -> StorageError
    let syntax = parse_page(&content)?;  // ParseError -> StorageError
    let page = Page::from_syntax(syntax)?;  // 验证错误
    Ok(page)
}
```

### 案例 3：Builder 模式

```rust
#[derive(Debug, Clone)]
pub struct Request {
    url: String,
    method: Method,
    headers: HashMap<String, String>,
    body: Option<Vec<u8>>,
    timeout: Duration,
}

#[derive(Default)]
pub struct RequestBuilder {
    url: Option<String>,
    method: Method,
    headers: HashMap<String, String>,
    body: Option<Vec<u8>>,
    timeout: Option<Duration>,
}

impl RequestBuilder {
    pub fn new() -> Self {
        Self::default()
    }

    pub fn url(mut self, url: impl Into<String>) -> Self {
        self.url = Some(url.into());
        self
    }

    pub fn method(mut self, method: Method) -> Self {
        self.method = method;
        self
    }

    pub fn header(mut self, key: impl Into<String>, value: impl Into<String>) -> Self {
        self.headers.insert(key.into(), value.into());
        self
    }

    pub fn body(mut self, body: impl Into<Vec<u8>>) -> Self {
        self.body = Some(body.into());
        self
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn build(self) -> Result<Request, BuildError> {
        let url = self.url.ok_or(BuildError::MissingUrl)?;

        Ok(Request {
            url,
            method: self.method,
            headers: self.headers,
            body: self.body,
            timeout: self.timeout.unwrap_or(Duration::from_secs(30)),
        })
    }
}

// 使用
let request = RequestBuilder::new()
    .url("https://api.example.com/users")
    .method(Method::POST)
    .header("Content-Type", "application/json")
    .body(r#"{"name": "Alice"}"#)
    .timeout(Duration::from_secs(10))
    .build()?;
```

### 案例 4：状态机

```rust
// 使用枚举实现类型安全的状态机
pub enum OrderState {
    Draft(DraftOrder),
    Submitted(SubmittedOrder),
    Paid(PaidOrder),
    Shipped(ShippedOrder),
    Delivered(DeliveredOrder),
    Cancelled(CancelledOrder),
}

pub struct DraftOrder {
    items: Vec<OrderItem>,
}

impl DraftOrder {
    pub fn add_item(&mut self, item: OrderItem) {
        self.items.push(item);
    }

    // 状态转换：Draft -> Submitted
    pub fn submit(self) -> Result<SubmittedOrder, OrderError> {
        if self.items.is_empty() {
            return Err(OrderError::EmptyOrder);
        }
        Ok(SubmittedOrder {
            items: self.items,
            submitted_at: Utc::now(),
        })
    }
}

pub struct SubmittedOrder {
    items: Vec<OrderItem>,
    submitted_at: DateTime<Utc>,
}

impl SubmittedOrder {
    // 状态转换：Submitted -> Paid
    pub fn pay(self, payment: Payment) -> PaidOrder {
        PaidOrder {
            items: self.items,
            submitted_at: self.submitted_at,
            paid_at: Utc::now(),
            payment,
        }
    }

    // 状态转换：Submitted -> Cancelled
    pub fn cancel(self, reason: String) -> CancelledOrder {
        CancelledOrder {
            items: self.items,
            cancelled_at: Utc::now(),
            reason,
        }
    }
}

// 类型系统保证：
// - 不能对 Draft 订单调用 ship()
// - 不能对已取消的订单调用 pay()
// - 状态转换是类型安全的
```

### 案例 5：使用 Option 和 Result 进行数据验证

```rust
use validator::Validate;

#[derive(Debug, Clone)]
pub struct CreateUserRequest {
    pub name: String,
    pub email: String,
    pub age: Option<u32>,
}

#[derive(Debug, Clone)]
pub struct User {
    pub id: UserId,
    pub name: String,
    pub email: Email,
    pub age: Option<u32>,
    pub created_at: DateTime<Utc>,
}

impl CreateUserRequest {
    pub fn validate(&self) -> Result<ValidatedUserData, ValidationError> {
        // 验证 name
        let name = self.name.trim();
        if name.is_empty() {
            return Err(ValidationError::EmptyField("name"));
        }
        if name.len() > 100 {
            return Err(ValidationError::TooLong("name", 100));
        }

        // 验证 email
        let email = Email::parse(&self.email)
            .map_err(|_| ValidationError::InvalidEmail)?;

        // 验证 age（可选）
        if let Some(age) = self.age {
            if age > 150 {
                return Err(ValidationError::InvalidValue("age"));
            }
        }

        Ok(ValidatedUserData {
            name: name.to_string(),
            email,
            age: self.age,
        })
    }
}

pub struct ValidatedUserData {
    name: String,
    email: Email,
    age: Option<u32>,
}

impl ValidatedUserData {
    pub fn into_user(self) -> User {
        User {
            id: UserId::new(),
            name: self.name,
            email: self.email,
            age: self.age,
            created_at: Utc::now(),
        }
    }
}

// 使用
fn create_user(request: CreateUserRequest) -> Result<User, AppError> {
    let validated = request.validate()?;
    let user = validated.into_user();
    // 保存到数据库...
    Ok(user)
}
```

---

## 总结

### 核心概念

1. **Struct**：数据聚合，使用 impl 块添加方法
2. **Enum**：代数数据类型，可以携带数据
3. **Option**：安全处理可能不存在的值
4. **Result**：安全处理可能失败的操作
5. **Pattern Matching**：强大的数据解构工具

### 思维转换

| 从 TypeScript | 到 Rust |
|---------------|---------|
| `null / undefined` | `Option<T>` |
| `throw / try-catch` | `Result<T, E>` 和 `?` |
| `interface` | `struct` |
| `union types` | `enum` |
| `class methods` | `impl` 块 |

### 下一步

理解了类型系统后，继续学习：
- [04-error-handling.md](04-error-handling.md) - 深入错误处理
- [06-traits-generics.md](06-traits-generics.md) - Trait 和泛型

---

*上一章：[02-ownership.md](02-ownership.md) | 下一章：[04-error-handling.md](04-error-handling.md)*
