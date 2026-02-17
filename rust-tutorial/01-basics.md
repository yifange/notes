# Rust 基础语法

> 本章介绍 Rust 的基本语法，帮助你快速上手

## 目录

- [1. Hello World](#1-hello-world)
- [2. 变量和常量](#2-变量和常量)
- [3. 基本类型](#3-基本类型)
- [4. 函数](#4-函数)
- [5. 控制流](#5-控制流)
- [6. 表达式 vs 语句](#6-表达式-vs-语句)
- [7. 注释和文档](#7-注释和文档)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)

---

## 1. Hello World

```rust
fn main() {
    println!("Hello, world!");
}
```

**对比 TypeScript**:
```typescript
console.log("Hello, world!");
```

**关键点**:
- `fn` 声明函数（类似 `function`）
- `main` 是程序入口点（必须存在）
- `println!` 是**宏**（macro），不是函数 - 注意 `!` 符号
- 语句以分号 `;` 结尾

### 为什么 `println!` 是宏？

```rust
// 宏可以接受可变数量的参数
println!("Hello");                    // 0 个参数
println!("Hello, {}!", name);         // 1 个参数
println!("{} + {} = {}", 1, 2, 3);   // 3 个参数

// 普通函数不行（Rust 没有可变参数函数）
```

---

## 2. 变量和常量

### 2.1 变量声明

```rust
// 不可变（默认）
let x = 5;
// x = 6;  // ❌ 编译错误：cannot assign twice to immutable variable

// 可变
let mut y = 5;
y = 6;  // ✅

// 类型标注
let z: i32 = 10;
```

**对比 TypeScript**:
```typescript
const x = 5;  // 不可变
let y = 5;    // 可变
y = 6;
```

### 2.2 变量遮蔽（Shadowing）

```rust
let x = 5;
let x = x + 1;  // ✅ 创建新变量，遮蔽旧的
let x = "hello";  // ✅ 甚至可以改变类型！

println!("{}", x);  // "hello"
```

**这和 `mut` 不同**：
```rust
let mut x = 5;
x = 6;  // ✅ 修改同一个变量
// x = "hello";  // ❌ 类型不能变
```

### 2.3 常量

```rust
// 常量：编译时确定，全大写命名
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.14159265359;

// 常量 vs let
// - const 必须标注类型
// - const 必须是编译时可计算的值
// - const 可以在任何作用域声明（包括全局）
// - const 不能用 mut
```

---

## 3. 基本类型

### 3.1 整数类型

| 长度 | 有符号 | 无符号 |
|------|--------|--------|
| 8-bit | `i8` | `u8` |
| 16-bit | `i16` | `u16` |
| 32-bit | `i32` (默认) | `u32` |
| 64-bit | `i64` | `u64` |
| 128-bit | `i128` | `u128` |
| arch | `isize` | `usize` |

```rust
let a = 42;           // 默认 i32
let b: i64 = 42;      // 显式 i64
let c: u8 = 255;      // 无符号 8 位
let d = 1_000_000;    // 下划线分隔（可读性）
let e = 0xff;         // 十六进制
let f = 0o77;         // 八进制
let g = 0b1111_0000;  // 二进制
let h = b'A';         // 字节 (u8)
```

### 3.2 浮点类型

```rust
let x = 2.0;      // f64 (默认)
let y: f32 = 3.0; // f32
```

### 3.3 布尔类型

```rust
let t = true;
let f: bool = false;
```

### 3.4 字符类型

```rust
let c = 'z';
let emoji = '😻';
let chinese = '中';

// char 是 4 字节 Unicode 标量值
assert_eq!(std::mem::size_of::<char>(), 4);
```

### 3.5 字符串类型

**这是 Rust 新手最困惑的类型之一！**

```rust
// &str - 字符串切片（借用）
let s1: &str = "hello";  // 字面量是 &'static str

// String - 拥有所有权的字符串
let s2: String = String::from("hello");
let s3 = "hello".to_string();
let s4 = format!("hello {}", "world");

// 转换
let s: String = "hello".to_string();
let r: &str = &s;  // String -> &str
let s2: String = r.to_string();  // &str -> String
```

**何时用哪个？**
- 函数参数：优先用 `&str`（更灵活）
- 结构体字段：通常用 `String`（避免生命周期复杂度）
- 返回值：需要所有权用 `String`，借用用 `&str`

### 3.6 元组和数组

```rust
// 元组：固定大小，不同类型
let tup: (i32, f64, char) = (500, 6.4, 'a');
let (x, y, z) = tup;  // 解构
let first = tup.0;    // 索引访问

// 数组：固定大小，相同类型
let arr: [i32; 5] = [1, 2, 3, 4, 5];
let first = arr[0];
let same = [3; 5];  // [3, 3, 3, 3, 3]

// 切片
let slice: &[i32] = &arr[1..3];  // [2, 3]
```

### 3.7 单元类型

```rust
// () 是单元类型，类似 TypeScript 的 void
fn do_something() {
    // 没有返回值，实际返回 ()
}

fn do_something_explicit() -> () {
    ()
}
```

---

## 4. 函数

### 4.1 基本语法

```rust
fn add(x: i32, y: i32) -> i32 {
    x + y  // 返回值（无分号）
}

fn greet(name: &str) {
    println!("Hello, {}!", name);
    // 隐式返回 ()
}
```

**对比 TypeScript**:
```typescript
function add(x: number, y: number): number {
    return x + y;
}
```

### 4.2 提前返回

```rust
fn absolute(x: i32) -> i32 {
    if x < 0 {
        return -x;  // 提前返回用 return
    }
    x  // 最后的表达式不需要 return
}
```

### 4.3 发散函数

```rust
// 永不返回的函数，返回类型是 !
fn diverge() -> ! {
    panic!("This function never returns!");
}

fn infinite_loop() -> ! {
    loop {
        // ...
    }
}
```

---

## 5. 控制流

### 5.1 if 表达式

```rust
let number = 6;

if number % 4 == 0 {
    println!("divisible by 4");
} else if number % 3 == 0 {
    println!("divisible by 3");
} else {
    println!("not divisible by 4 or 3");
}

// if 是表达式，可以用于赋值
let condition = true;
let x = if condition { 5 } else { 6 };
```

**注意**：条件必须是 `bool`，不像 JS 可以是 truthy/falsy

```rust
let number = 3;
// if number {  // ❌ 错误：expected `bool`, found integer
if number != 0 {  // ✅
    println!("not zero");
}
```

### 5.2 循环

```rust
// loop - 无限循环
loop {
    println!("infinite");
    break;  // 必须显式 break
}

// loop 可以返回值
let result = loop {
    break 42;  // 返回 42
};

// while
let mut n = 3;
while n != 0 {
    println!("{}", n);
    n -= 1;
}

// for - 最常用
for i in 0..5 {
    println!("{}", i);  // 0, 1, 2, 3, 4
}

for i in 0..=5 {
    println!("{}", i);  // 0, 1, 2, 3, 4, 5 (包含 5)
}

// 遍历数组
let arr = [10, 20, 30];
for elem in arr {
    println!("{}", elem);
}

for elem in arr.iter() {
    println!("{}", elem);
}

for (index, elem) in arr.iter().enumerate() {
    println!("{}: {}", index, elem);
}
```

### 5.3 match 表达式

```rust
let number = 13;

match number {
    1 => println!("One"),
    2 | 3 | 5 | 7 | 11 => println!("Prime"),
    13..=19 => println!("Teen"),
    _ => println!("Other"),  // _ 匹配所有其他情况
}

// match 是表达式
let description = match number {
    1 => "one",
    2 => "two",
    _ => "other",
};
```

---

## 6. 表达式 vs 语句

**这是从 TypeScript 转 Rust 需要理解的重要概念！**

### 6.1 语句（Statement）

执行操作但不返回值，以分号结尾：

```rust
let x = 5;  // 语句
x + 1;      // 表达式变成语句（丢弃返回值）
```

### 6.2 表达式（Expression）

计算并返回值：

```rust
5           // 字面量表达式
5 + 6       // 算术表达式
{ 5 + 6 }   // 块表达式，返回 11
if true { 1 } else { 2 }  // if 表达式
```

### 6.3 关键：分号的作用

```rust
fn example() -> i32 {
    let x = 5;      // 语句
    x + 1           // 表达式，作为返回值
}

fn example2() -> i32 {
    let x = 5;
    x + 1;          // ❌ 加了分号变成语句，函数返回 ()
}
```

### 6.4 块作为表达式

```rust
let y = {
    let x = 3;
    x + 1  // 这是块的返回值
};
assert_eq!(y, 4);
```

---

## 7. 注释和文档

### 7.1 普通注释

```rust
// 单行注释

/*
 * 多行注释
 */
```

### 7.2 文档注释

```rust
/// 函数或类型的文档
///
/// # Examples
///
/// ```
/// let result = my_function(5);
/// assert_eq!(result, 10);
/// ```
pub fn my_function(x: i32) -> i32 {
    x * 2
}

//! 模块或 crate 级别的文档
//! 通常放在文件开头

mod my_module {
    //! 这是 my_module 的文档
}
```

---

## Pitfalls 陷阱

### 陷阱 1：忘记分号的影响

```rust
fn get_value() -> i32 {
    42   // ✅ 返回 42
}

fn get_value_wrong() -> i32 {
    42;  // ❌ 编译错误：expected i32, found ()
}

// 解决：记住 Rust 函数最后一个表达式自动返回，不要加分号
```

### 陷阱 2：if 条件不是自动转布尔

```rust
let x = 1;

// ❌ 不像 JavaScript
// if x { ... }

// ✅ 必须显式比较
if x != 0 { ... }
if x > 0 { ... }
```

### 陷阱 3：整数溢出

```rust
let x: u8 = 255;
// let y = x + 1;  // Debug 模式：panic；Release 模式：wrap 到 0

// ✅ 安全处理
let y = x.checked_add(1);  // Option<u8>
let y = x.saturating_add(1);  // 饱和到 255
let y = x.wrapping_add(1);  // 明确 wrap
```

### 陷阱 4：字符串索引

```rust
let s = "hello";
// let c = s[0];  // ❌ 编译错误！Rust 字符串不支持索引

// ✅ 正确方式
let c = s.chars().nth(0);  // Option<char>
let c = &s[0..1];  // &str（但要注意 UTF-8 边界）

// ⚠️ 中文字符
let s = "你好";
// let c = &s[0..1];  // ❌ panic：not a char boundary
let c = &s[0..3];  // ✅ "你"（一个中文字符是 3 字节）
```

### 陷阱 5：数组越界

```rust
let arr = [1, 2, 3];
// let x = arr[10];  // ❌ panic：index out of bounds

// ✅ 安全访问
let x = arr.get(10);  // Option<&i32>
if let Some(val) = arr.get(10) {
    println!("{}", val);
}
```

### 陷阱 6：范围不包含右边界

```rust
// 0..5 是 [0, 5)，不包含 5
for i in 0..5 {
    println!("{}", i);  // 0, 1, 2, 3, 4
}

// 如果要包含 5
for i in 0..=5 {
    println!("{}", i);  // 0, 1, 2, 3, 4, 5
}
```

### 陷阱 7：match 必须穷尽

```rust
enum Color {
    Red,
    Green,
    Blue,
}

let c = Color::Red;

// ❌ 编译错误：non-exhaustive patterns
// match c {
//     Color::Red => println!("red"),
// }

// ✅ 必须处理所有情况
match c {
    Color::Red => println!("red"),
    Color::Green => println!("green"),
    Color::Blue => println!("blue"),
}

// 或使用 _ 通配符
match c {
    Color::Red => println!("red"),
    _ => println!("other"),
}
```

---

## Best Practices 最佳实践

### 1. 命名规范

```rust
// 变量和函数：snake_case
let my_variable = 5;
fn my_function() {}

// 类型和 trait：PascalCase
struct MyStruct {}
trait MyTrait {}
enum MyEnum {}

// 常量：SCREAMING_SNAKE_CASE
const MAX_VALUE: i32 = 100;

// 生命周期：短小写
fn example<'a, 'b>() {}
```

### 2. 使用 `cargo fmt` 保持格式一致

```bash
cargo fmt  # 自动格式化
cargo fmt -- --check  # 检查但不修改
```

### 3. 使用 `cargo clippy` 获取建议

```bash
cargo clippy  # lint 检查
cargo clippy -- -D warnings  # 警告视为错误
```

### 4. 优先使用不可变变量

```rust
// ❌ 不必要的 mut
let mut x = calculate_something();
println!("{}", x);

// ✅ 只在需要修改时用 mut
let x = calculate_something();
println!("{}", x);
```

### 5. 使用类型推导

```rust
// ❌ 过度标注
let x: i32 = 5;
let v: Vec<i32> = Vec::new();

// ✅ 让编译器推导
let x = 5;
let v: Vec<i32> = Vec::new();  // 这里需要，因为无法推导
let v = vec![1, 2, 3];  // 可以推导
```

### 6. 使用 `dbg!` 宏调试

```rust
let x = 5;
let y = dbg!(x * 2);  // 打印：[src/main.rs:2] x * 2 = 10

// 比 println! 更方便，因为会显示文件、行号和表达式
```

### 7. 使用 `todo!()` 和 `unimplemented!()`

```rust
fn future_feature() -> i32 {
    todo!("implement this later")  // 编译通过，运行时 panic
}

fn not_implemented() -> i32 {
    unimplemented!()  // 类似，表示故意不实现
}
```

---

## 下一步

掌握了基础语法后，最重要的下一步是理解 **所有权（Ownership）**。

→ 继续阅读 [02-ownership.md](02-ownership.md)

---

*上一章：[00-index.md](00-index.md) | 下一章：[02-ownership.md](02-ownership.md)*
