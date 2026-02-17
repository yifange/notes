# Rust 教程 - 为 TypeScript/函数式编程开发者定制

> 本教程专为熟悉 TypeScript/React 并有 Haskell/OCaml 背景的开发者设计
>
> 目标：快速掌握 Rust，能够理解和贡献 lumenium 项目

## 学习路线图

```
第 1 天：基础语法 + 所有权基础
第 2-3 天：类型系统 + 错误处理
第 4-5 天：深入所有权、借用、Lifetime
第 5-6 天：智能指针和内存管理（Box, Rc, Arc, RefCell, Mutex）
第 6-7 天：Trait 系统 + 泛型
第 7+ 天：Macro 系统 + 属性系统
第 8-10 天：实战：lumenium 项目代码阅读
第 11-14 天：实战：实现小功能
```

---

## Day 1: Rust 基础

### 1.1 Hello World

```rust
fn main() {
    println!("Hello, world!");
}
```

**对比 TypeScript**:
```typescript
console.log("Hello, world!");
```

**关键差异**:
- `fn` 声明函数
- `!` 表示这是一个宏（macro），不是普通函数
- `main` 是程序入口点

### 1.2 变量和可变性

```rust
// 不可变（默认）
let x = 5;
// x = 6; // ❌ 编译错误

// 可变
let mut y = 5;
y = 6; // ✅

// 常量（编译时确定）
const MAX_POINTS: u32 = 100_000;
```

**对比 TypeScript**:
```typescript
const x = 5;  // 不可变
let y = 5;    // 可变
y = 6;
```

**关键差异**:
- Rust 默认不可变，需要 `mut` 才能修改
- TypeScript 默认可变，需要 `const` 才不可变

### 1.3 基本类型

```rust
// 整数
let a: i32 = 42;      // 32位有符号整数
let b: u64 = 100;     // 64位无符号整数
let c = 10;           // 默认 i32

// 浮点数
let f: f64 = 3.14;    // 64位浮点
let g = 2.0;          // 默认 f64

// 布尔
let t = true;
let f: bool = false;

// 字符（Unicode）
let c = 'z';
let emoji = '😻';

// 字符串
let s1: &str = "hello";           // 字符串切片（不可变引用）
let s2: String = String::from("hello");  // 拥有所有权的字符串
```

**对比 TypeScript**:
```typescript
let a: number = 42;
let b: number = 100;
let s: string = "hello";
let t: boolean = true;
```

**关键差异**:
- Rust 区分整数大小和符号（i32, u64 等）
- Rust 有两种字符串：`&str`（引用）和 `String`（所有权）
- Rust 的 `char` 是 4 字节 Unicode

### 1.4 函数

```rust
fn add(x: i32, y: i32) -> i32 {
    x + y  // 表达式，没有分号
}

fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

fn main() {
    let sum = add(5, 10);
    println!("{}", sum);  // 15

    let greeting = greet("Alice");
    println!("{}", greeting);
}
```

**对比 TypeScript**:
```typescript
function add(x: number, y: number): number {
    return x + y;
}

function greet(name: string): string {
    return `Hello, ${name}!`;
}
```

**关键差异**:
- Rust 用 `->` 表示返回类型
- Rust 中表达式的值会自动返回（不需要 `return`，但不能有分号）
- `format!` 是宏，类似 TS 的模板字符串

### 1.5 所有权基础

**核心规则**:
1. 每个值都有一个所有者（owner）
2. 一个值同时只能有一个所有者
3. 当所有者离开作用域，值被释放

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的所有权转移给 s2

    // println!("{}", s1);  // ❌ 错误！s1 不再有效
    println!("{}", s2);     // ✅
}
```

**对比 TypeScript**:
```typescript
let s1 = "hello";
let s2 = s1;  // 两个变量指向同一值
console.log(s1);  // ✅ 两个都能用
console.log(s2);  // ✅
```

**克隆和拷贝**:

```rust
// 深拷贝（显式）
let s1 = String::from("hello");
let s2 = s1.clone();
println!("{} {}", s1, s2);  // ✅ 两个都能用

// 简单类型自动拷贝
let x = 5;
let y = x;
println!("{} {}", x, y);  // ✅ i32 实现了 Copy trait
```

### 1.6 引用和借用

```rust
fn main() {
    let s = String::from("hello");

    // 不可变借用
    let len = calculate_length(&s);
    println!("'{}' has length {}", s, len);  // ✅ s 仍然有效
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

**可变借用**:

```rust
fn main() {
    let mut s = String::from("hello");
    change(&mut s);
    println!("{}", s);  // "hello, world"
}

fn change(s: &mut String) {
    s.push_str(", world");
}
```

**借用规则**:
- 同一时间，要么只有一个可变引用，要么有多个不可变引用
- 引用必须总是有效的

```rust
let mut s = String::from("hello");

let r1 = &s;
let r2 = &s;
// let r3 = &mut s;  // ❌ 错误！不能同时有不可变和可变引用

let r4 = &mut s;  // ✅ r1 和 r2 已经不再使用
```

### 1.7 深入理解可变性 - `mut` 的两种含义

这是 Rust 新手最容易混淆的概念。`mut` 关键字涉及两个**独立**的概念：

#### 1.7.1 变量绑定的可变性 vs 引用的可变性

**概念 1：变量绑定的可变性** (`let mut x`)

`let mut` 表示**变量本身可以被重新赋值**（重新绑定）。

```rust
// 不可变绑定
let x = 5;
// x = 6;  // ❌ 错误：cannot assign twice to immutable variable

// 可变绑定
let mut y = 5;
y = 6;     // ✅ 可以重新赋值
y = 7;     // ✅ 可以再次赋值
```

**概念 2：引用的可变性** (`&mut x`)

`&mut` 创建一个**可变引用**，允许通过引用**修改被引用的值**。

```rust
let mut x = 5;

let r = &mut x;  // 创建可变引用
*r = 10;         // ✅ 通过引用修改 x 的值
println!("{}", x);  // 10
```

**对比不可变引用**:

```rust
let x = 5;
let r = &x;      // 不可变引用
// *r = 10;      // ❌ 错误：cannot assign to `*r` which is behind a `&` reference
```

#### 1.7.2 四种组合

| 代码 | 能否重新赋值变量？ | 能否修改值的内容？ | 说明 |
|------|------------------|------------------|------|
| `let x = 5` | ❌ | N/A（不是引用） | 不可变绑定 |
| `let mut x = 5` | ✅ | N/A（不是引用） | 可变绑定 |
| `let r = &x` | ❌ | ❌ | 不可变引用 |
| `let r = &mut x` | ❌ | ✅ | 可变引用 |
| `let mut r = &mut x` | ✅ | ✅ | 可变绑定 + 可变引用 |

**详细示例**：

```rust
fn main() {
    // 组合 1: 不可变绑定
    let x = 5;
    // x = 6;  // ❌ 不能重新赋值

    // 组合 2: 可变绑定
    let mut y = 5;
    y = 6;     // ✅ 可以重新赋值

    // 组合 3: 不可变引用
    let z = 10;
    let r1 = &z;
    // *r1 = 20;  // ❌ 不能通过不可变引用修改值
    // r1 = &y;   // ❌ r1 本身也不能重新赋值（绑定不可变）

    // 组合 4: 可变引用
    let mut w = 10;
    let r2 = &mut w;
    *r2 = 20;  // ✅ 可以通过可变引用修改值
    // r2 = &mut y;  // ❌ r2 本身不能重新赋值（绑定不可变）

    // 组合 5: 可变绑定 + 可变引用
    let mut a = 10;
    let mut b = 20;
    let mut r3 = &mut a;
    *r3 = 30;     // ✅ 可以修改值
    r3 = &mut b;  // ✅ 可以重新绑定到另一个变量
    *r3 = 40;     // ✅ 修改新绑定的值

    println!("a = {}, b = {}", a, b);  // a = 30, b = 40
}
```

#### 1.7.3 实际例子：为什么文件读取需要 `mut`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> io::Result<String> {
    let mut file = File::open(path)?;
    //  ^^^ 为什么需要 mut？
    let mut contents = String::new();
    //  ^^^ 为什么需要 mut？
    file.read_to_string(&mut contents)?;
    Ok(contents)
}
```

**分析 `let mut file`**：

```rust
// read_to_string 的签名
impl Read for File {
    fn read_to_string(&mut self, buf: &mut String) -> io::Result<usize>
    //                ^^^^^^^^^
    //                需要可变引用 self
}

// 调用时
file.read_to_string(&mut contents)?;
//   等价于：(&mut file).read_to_string(&mut contents)?
```

**关键点**：
- 要获得 `&mut file`，`file` 必须声明为 `let mut`
- `read_to_string` 需要修改文件内部状态（文件指针位置）

**分析 `let mut contents`**：

```rust
file.read_to_string(&mut contents)?;
//                  ^^^^^^^^^^^^
//                  需要传递可变引用来修改 contents
```

#### 1.7.4 深层不可变性 - 与 TypeScript 的巨大差异

**TypeScript: 浅层不可变**

```typescript
const obj = { foo: 5, bar: 10 };
obj.foo = 6;        // ✅ 可以！只是引用不可变，内容可变
// obj = { ... };   // ❌ 不能重新赋值

const arr = [1, 2, 3];
arr.push(4);        // ✅ 可以！
arr[0] = 10;        // ✅ 可以！
```

**Rust: 深层不可变**

```rust
struct MyStruct {
    foo: i32,
    bar: i32,
}

let obj = MyStruct { foo: 5, bar: 10 };
// obj.foo = 6;  // ❌ 错误！cannot assign to `obj.foo`, as `obj` is not declared as mutable

let arr = vec![1, 2, 3];
// arr.push(4);  // ❌ 错误！cannot borrow `arr` as mutable
// arr[0] = 10;  // ❌ 错误！cannot assign to `arr[_]`
```

**需要 `mut` 才能修改字段**：

```rust
let mut obj = MyStruct { foo: 5, bar: 10 };
obj.foo = 6;     // ✅ 可以！

let mut arr = vec![1, 2, 3];
arr.push(4);     // ✅ 可以！
arr[0] = 10;     // ✅ 可以！
```

#### 1.7.5 修改对象字段的完整示例

```rust
struct User {
    name: String,
    age: u32,
}

fn main() {
    // 不可变对象
    let user1 = User {
        name: String::from("Alice"),
        age: 30,
    };

    // ❌ 所有这些都不行
    // user1.name = String::from("Bob");
    // user1.age = 31;
    // user1 = User { ... };

    println!("{}, {}", user1.name, user1.age);  // ✅ 读取可以

    // 可变对象
    let mut user2 = User {
        name: String::from("Charlie"),
        age: 25,
    };

    // ✅ 所有这些都可以
    user2.name = String::from("David");  // 修改字段
    user2.age = 26;                      // 修改另一个字段
    user2 = User {                       // 重新赋值整个对象
        name: String::from("Eve"),
        age: 27,
    };

    println!("{}, {}", user2.name, user2.age);
}
```

#### 1.7.6 通过引用修改字段

```rust
struct Point {
    x: i32,
    y: i32,
}

// 不可变引用 - 不能修改
fn try_modify(p: &Point) {
    // p.x = 10;  // ❌ 错误！cannot assign to `p.x` which is behind a `&` reference
}

// 可变引用 - 可以修改
fn modify(p: &mut Point) {
    p.x = 10;  // ✅ 可以！
    p.y = 20;  // ✅ 可以！
}

fn main() {
    let mut point = Point { x: 5, y: 10 };
    //  ^^^ 必须是 mut
    modify(&mut point);
    //     ^^^^ 传递可变引用
    println!("({}, {})", point.x, point.y);  // (10, 20)
}
```

#### 1.7.7 嵌套结构体 - 可变性是传递的

```rust
struct Address {
    street: String,
    city: String,
}

struct Person {
    name: String,
    address: Address,
}

fn main() {
    // 不可变 - 所有嵌套字段都不可变
    let person1 = Person {
        name: String::from("Alice"),
        address: Address {
            street: String::from("Main St"),
            city: String::from("NYC"),
        },
    };

    // ❌ 所有嵌套字段都不可变
    // person1.name = String::from("Bob");
    // person1.address.city = String::from("LA");

    // 可变 - 所有嵌套字段都可变
    let mut person2 = Person {
        name: String::from("Charlie"),
        address: Address {
            street: String::from("5th Ave"),
            city: String::from("NYC"),
        },
    };

    // ✅ 所有嵌套字段都可变
    person2.name = String::from("David");
    person2.address.city = String::from("LA");
    person2.address.street = String::from("Sunset Blvd");

    println!("{} lives in {}", person2.name, person2.address.city);
}
```

#### 1.7.8 总结：Rust vs TypeScript 可变性对比

| 场景 | TypeScript | Rust |
|------|-----------|------|
| 修改对象字段 | `const obj = {...}; obj.foo = 6;` ✅ | `let obj = {...}; obj.foo = 6;` ❌ |
| 需要可变 | - | `let mut obj = {...}; obj.foo = 6;` ✅ |
| 数组 push | `const arr = []; arr.push(1);` ✅ | `let arr = vec![]; arr.push(1);` ❌ |
| 需要可变 | - | `let mut arr = vec![]; arr.push(1);` ✅ |

**关键规则**：

1. ✅ **Rust**: 要修改对象的任何字段，必须 `let mut`
2. ✅ **Rust**: 要通过引用修改字段，必须 `&mut`
3. ✅ **Rust**: 不可变性是**深层的**（传递到所有嵌套字段）
4. ❌ **TypeScript**: `const` 只防止重新赋值，不防止修改内容（浅层不可变）

---

## Day 2-3: 类型系统和错误处理

### 2.1 结构体

```rust
// 定义
struct User {
    name: String,
    email: String,
    age: u32,
}

// 创建实例
let user = User {
    name: String::from("Alice"),
    email: String::from("alice@example.com"),
    age: 30,
};

// 访问字段
println!("{}", user.name);
```

**对比 TypeScript**:
```typescript
interface User {
    name: string;
    email: string;
    age: number;
}

const user: User = {
    name: "Alice",
    email: "alice@example.com",
    age: 30,
};
```

**方法（impl 块）**:

```rust
impl User {
    // 关联函数（类似静态方法）
    fn new(name: String, email: String) -> User {
        User {
            name,
            email,
            age: 0,
        }
    }

    // 方法（需要 self）
    fn greet(&self) -> String {
        format!("Hello, I'm {}", self.name)
    }

    // 可变方法
    fn set_age(&mut self, age: u32) {
        self.age = age;
    }
}

// 使用
let mut user = User::new(
    String::from("Bob"),
    String::from("bob@example.com")
);
println!("{}", user.greet());
user.set_age(25);
```

**对比 TypeScript**:
```typescript
class User {
    name: string;
    email: string;
    age: number;

    constructor(name: string, email: string) {
        this.name = name;
        this.email = email;
        this.age = 0;
    }

    greet(): string {
        return `Hello, I'm ${this.name}`;
    }
}
```

### 2.2 枚举（Algebraic Data Types）

这对你来说应该很熟悉（Haskell/OCaml）！

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

impl Message {
    fn process(&self) {
        match self {
            Message::Quit => println!("Quit"),
            Message::Move { x, y } => println!("Move to ({}, {})", x, y),
            Message::Write(text) => println!("Write: {}", text),
            Message::ChangeColor(r, g, b) => println!("Color: ({}, {}, {})", r, g, b),
        }
    }
}

let msg = Message::Write(String::from("Hello"));
msg.process();
```

**对比 Haskell**:
```haskell
data Message = Quit
             | Move { x :: Int, y :: Int }
             | Write String
             | ChangeColor Int Int Int
```

**对比 TypeScript**:
```typescript
type Message =
    | { type: 'quit' }
    | { type: 'move', x: number, y: number }
    | { type: 'write', text: string }
    | { type: 'changeColor', r: number, g: number, b: number };

function process(msg: Message) {
    switch (msg.type) {
        case 'quit':
            console.log('Quit');
            break;
        case 'move':
            console.log(`Move to (${msg.x}, ${msg.y})`);
            break;
        // ...
    }
}
```

### 2.3 Option 类型

```rust
enum Option<T> {
    Some(T),
    None,
}

fn find_user(id: u32) -> Option<User> {
    if id == 1 {
        Some(User::new(
            String::from("Alice"),
            String::from("alice@example.com")
        ))
    } else {
        None
    }
}

// 使用
match find_user(1) {
    Some(user) => println!("Found: {}", user.name),
    None => println!("Not found"),
}

// 或者使用 if let
if let Some(user) = find_user(1) {
    println!("Found: {}", user.name);
}

// 或者使用组合子
let name = find_user(1)
    .map(|u| u.name)
    .unwrap_or(String::from("Unknown"));
```

**对比 Haskell**:
```haskell
data Maybe a = Just a | Nothing

findUser :: Int -> Maybe User
```

**对比 TypeScript**:
```typescript
function findUser(id: number): User | null {
    if (id === 1) {
        return new User("Alice", "alice@example.com");
    }
    return null;
}

const user = findUser(1);
if (user !== null) {
    console.log(`Found: ${user.name}`);
}
```

### 2.4 Result 类型（错误处理）

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // ? 操作符：错误时提前返回
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// 使用
match read_file("hello.txt") {
    Ok(contents) => println!("File contents: {}", contents),
    Err(error) => eprintln!("Error: {}", error),
}

// 或者使用组合子
let contents = read_file("hello.txt")
    .unwrap_or_else(|_| String::from("default content"));
```

**对比 TypeScript**:
```typescript
async function readFile(path: string): Promise<string> {
    try {
        const contents = await fs.readFile(path, 'utf-8');
        return contents;
    } catch (error) {
        throw error;
    }
}

try {
    const contents = await readFile("hello.txt");
    console.log(contents);
} catch (error) {
    console.error(error);
}
```

**关键差异**:
- Rust 没有异常，使用 `Result<T, E>` 显式处理错误
- `?` 操作符类似 Haskell 的 do notation

### 2.5 模式匹配

```rust
let number = 13;

match number {
    1 => println!("One"),
    2 | 3 | 5 | 7 | 11 => println!("Prime"),
    13..=19 => println!("Teen"),
    _ => println!("Other"),
}

// 解构
struct Point {
    x: i32,
    y: i32,
}

let point = Point { x: 0, y: 7 };

match point {
    Point { x: 0, y } => println!("On y-axis at {}", y),
    Point { x, y: 0 } => println!("On x-axis at {}", x),
    Point { x, y } => println!("At ({}, {})", x, y),
}

// 枚举解构
let msg = Some(5);

match msg {
    Some(x) if x < 5 => println!("Less than 5: {}", x),
    Some(x) => println!("{}", x),
    None => (),
}
```

---

## Day 4-5: 深入所有权和 Lifetime

### 3.1 所有权转移

```rust
fn takes_ownership(s: String) {
    println!("{}", s);
}  // s 在这里被释放

fn main() {
    let s = String::from("hello");
    takes_ownership(s);
    // println!("{}", s);  // ❌ 错误！所有权已转移
}
```

**解决方案1：借用**

```rust
fn borrows(s: &String) {
    println!("{}", s);
}

fn main() {
    let s = String::from("hello");
    borrows(&s);
    println!("{}", s);  // ✅ s 仍然有效
}
```

**解决方案2：返回所有权**

```rust
fn takes_and_returns(s: String) -> String {
    println!("{}", s);
    s  // 返回所有权
}

fn main() {
    let s = String::from("hello");
    let s = takes_and_returns(s);
    println!("{}", s);  // ✅
}
```

### 3.2 Slice

```rust
let s = String::from("hello world");

let hello = &s[0..5];   // "hello"
let world = &s[6..11];  // "world"

// 语法糖
let hello = &s[..5];    // 从开头
let world = &s[6..];    // 到结尾
let whole = &s[..];     // 整个字符串

// 数组切片
let a = [1, 2, 3, 4, 5];
let slice = &a[1..3];   // [2, 3]
```

#### 3.2.1 Slice 是借用

Slice 本质上是对数组或字符串的**引用**（借用），而不是拷贝。

```rust
let a = [1, 2, 3, 4, 5];
let slice = &a[1..3];
//          ^ 这是借用符号
```

**类型分析**：
```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];  // 数组
let slice: &[i32] = &a[1..3];        // 切片引用（借用）
//         ^^^^^
//         这是引用类型，借用了 a 的一部分
```

**内存视角**：
```
栈上：
a:     [1] [2] [3] [4] [5]
        ↑   ↑
slice: [ptr, len=2]  ← 指向 a[1..3]，零拷贝
```

**对比 TypeScript**：
```typescript
const a = [1, 2, 3, 4, 5];
const slice = a.slice(1, 3);  // [2, 3] - 这是拷贝！需要额外内存

a[1] = 100;
console.log(slice);  // [2, 3] - slice 不变，因为是拷贝
```

**Rust 的优势**：零拷贝（zero-copy），性能更好。

#### 3.2.2 借用规则阻止同时修改

由于 slice 是借用，Rust 的借用规则同样适用。

**实验1：不可变借用期间不能修改（编译错误）**

```rust
fn main() {
    let mut a = [1, 2, 3, 4, 5];
    let slice = &a[1..3];   // 不可变借用

    a[0] = 10;  // ❌ 编译错误！不能在借用期间修改

    println!("{:?}", slice);
}
```

**编译错误**：
```
error[E0506]: cannot assign to `a[_]` because it is borrowed
  |
  let slice = &a[1..3];
              - `a` is borrowed here
  a[0] = 10;
  ^^^^^^^^^ `a` is assigned to here but it was already borrowed
  println!("{:?}", slice);
                   ----- borrow later used here
```

**原因**：
- `slice` 是 `a` 的不可变借用
- Rust 不允许在不可变借用存在时修改数据
- 这防止了数据竞争和未定义行为

**实验2：借用结束后可以修改**

```rust
fn main() {
    let mut a = [1, 2, 3, 4, 5];

    {
        let slice = &a[1..3];
        println!("slice: {:?}", slice);  // [2, 3]
    }  // slice 在这里离开作用域，借用结束

    // ✅ 现在可以修改了
    a[1] = 100;
    a[2] = 200;

    let slice2 = &a[1..3];
    println!("slice2: {:?}", slice2);  // [100, 200] ← 反映了新的值
}
```

**输出**：
```
slice: [2, 3]
slice2: [100, 200]
```

#### 3.2.3 可变 Slice

可以创建可变的 slice 来修改原数组：

```rust
let mut a = [1, 2, 3, 4, 5];
let slice = &mut a[1..3];  // 可变借用
//          ^^^
slice[0] = 100;  // ✅ 可以通过切片修改原数组
slice[1] = 200;  // ✅

println!("{:?}", a);  // [1, 100, 200, 4, 5]
```

**注意**：有可变借用时，不能有其他借用

```rust
let mut a = [1, 2, 3, 4, 5];
let slice1 = &mut a[1..3];  // 可变借用

// let slice2 = &a[3..5];      // ❌ 不能同时有不可变借用
// let slice3 = &mut a[0..2];  // ❌ 不能同时有多个可变借用

slice1[0] = 100;
println!("{:?}", slice1);
```

#### 3.2.4 完整的借用场景示例

```rust
fn main() {
    let mut a = [1, 2, 3, 4, 5];

    // 场景1：不可变借用
    {
        let slice = &a[1..3];
        println!("不可变切片: {:?}", slice);  // [2, 3]
        // a[1] = 10;  // ❌ 错误：不能在借用期间修改
    }  // slice 离开作用域

    // 场景2：借用结束后修改
    a[1] = 10;
    a[2] = 20;
    println!("修改后的数组: {:?}", a);  // [1, 10, 20, 4, 5]

    // 场景3：可变借用
    {
        let slice_mut = &mut a[1..3];
        slice_mut[0] = 100;
        slice_mut[1] = 200;
        println!("可变切片修改: {:?}", slice_mut);  // [100, 200]
    }  // slice_mut 离开作用域

    println!("最终数组: {:?}", a);  // [1, 100, 200, 4, 5]
}
```

#### 3.2.5 实际应用：函数参数

使用 slice 作为函数参数非常灵活：

```rust
// ✅ 推荐：接受切片
fn sum(slice: &[i32]) -> i32 {
    slice.iter().sum()
}

fn main() {
    let a = [1, 2, 3, 4, 5];

    // 可以传递整个数组
    println!("sum(a): {}", sum(&a));  // 15

    // 也可以传递部分
    println!("sum(a[1..3]): {}", sum(&a[1..3]));  // 5

    let v = vec![10, 20, 30];
    println!("sum(v): {}", sum(&v));  // 60
}
```

**灵活性**：
- `&[i32]` 可以接受数组切片、Vec 切片等
- 零拷贝
- 借用规则保证安全

#### 3.2.6 多个不重叠的可变借用

Rust 允许对**不重叠**的部分进行多个可变借用：

```rust
fn main() {
    let mut a = [1, 2, 3, 4, 5];

    // ✅ 可以！不重叠的可变借用
    let (left, right) = a.split_at_mut(2);
    //  left = &mut [1, 2]
    //  right = &mut [3, 4, 5]

    left[0] = 100;
    right[0] = 300;

    println!("{:?}", a);  // [100, 2, 300, 4, 5]
}
```

**为什么可以**：
- `left` 和 `right` 指向不同的内存区域
- 没有重叠，所以没有数据竞争
- Rust 编译器足够聪明，能识别这种安全模式

#### 3.2.7 总结：Slice 的关键特性

| 特性 | 说明 | 示例 |
|------|------|------|
| 零拷贝 | Slice 是引用，不拷贝数据 | `&a[1..3]` |
| 借用规则 | 遵循借用检查器规则 | 不可变借用时不能修改 |
| 灵活性 | 可以表示任意连续序列 | 数组、Vec、字符串等 |
| 类型安全 | 编译时检查越界 | `&a[1..100]` 编译通过但运行时 panic |

**核心理解**：
1. ✅ Slice 是**借用**，不是拷贝
2. ✅ 借用规则确保数据**不会在被借用期间改变**
3. ✅ 这是**编译时保证**的安全性
4. ✅ 性能优异，零拷贝

### 3.3 Lifetime（详见 rust-lifetime-guide.md）

```rust
// 简单例子
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

// 结构体中的 lifetime
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }

    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention: {}", announcement);
        self.part
    }
}
```

---

## Day 5-6: 智能指针和内存管理

### 5.1 什么是智能指针？

在 Rust 中，**智能指针（Smart Pointers）**是一类特殊的数据结构，它们：
1. 像指针一样指向数据
2. 拥有额外的元数据和功能
3. 实现了 `Deref` 和 `Drop` trait

**对比 TypeScript**：

TypeScript/JavaScript 使用垃圾回收（GC），所有引用都是"智能"的：

```typescript
// TypeScript - 自动内存管理
let data = { value: 42 };
let ref1 = data;  // 引用
let ref2 = data;  // 另一个引用
// GC 会在没有引用时自动清理
```

**Rust**：

Rust 没有 GC，需要明确的内存管理策略：

```rust
// Rust - 手动控制内存
let data = Box::new(42);  // 堆分配
// Box 在离开作用域时自动释放内存（无 GC 开销）
```

### 5.2 为什么需要智能指针？

**场景 1: 递归数据结构**

```rust
// ❌ 编译错误：无限大小
struct List {
    value: i32,
    next: List,  // 错误！编译器无法确定大小
}

// ✅ 使用 Box 解决
struct List {
    value: i32,
    next: Option<Box<List>>,  // Box 大小已知（指针大小）
}
```

**场景 2: 共享所有权**

```rust
// TypeScript - 多个引用很简单
let data = { value: 42 };
let ref1 = data;
let ref2 = data;

// Rust - 需要 Rc 或 Arc
use std::rc::Rc;

let data = Rc::new(42);
let ref1 = Rc::clone(&data);  // 引用计数 +1
let ref2 = Rc::clone(&data);  // 引用计数 +1
```

**场景 3: 内部可变性**

```rust
// TypeScript - 可以随意修改
const obj = { value: 42 };
obj.value = 100;  // ✅ 可以修改

// Rust - 默认不可变
let data = Rc::new(42);
// data = 100;  // ❌ 无法修改

// 使用 RefCell 实现内部可变性
use std::cell::RefCell;
let data = Rc::new(RefCell::new(42));
*data.borrow_mut() = 100;  // ✅ 可以修改
```

### 5.3 Box<T> - 堆分配

`Box<T>` 是最简单的智能指针，将数据放在堆上。

**基本用法**：

```rust
// 栈上分配（默认）
let x = 5;  // 存储在栈上

// 堆上分配
let y = Box::new(5);  // 存储在堆上
println!("{}", y);  // 自动解引用
```

**对比 TypeScript**：

TypeScript 中对象自动在堆上：

```typescript
let obj = { value: 42 };  // 自动在堆上
```

Rust 需要显式使用 Box：

```rust
let obj = Box::new(MyStruct { value: 42 });
```

**使用场景 1: 大型数据**

```rust
// 避免栈溢出
struct LargeData {
    data: [u8; 1_000_000],  // 1MB
}

// ❌ 栈上可能溢出
let large = LargeData { data: [0; 1_000_000] };

// ✅ 堆上安全
let large = Box::new(LargeData { data: [0; 1_000_000] });
```

**使用场景 2: 递归类型**

```rust
// 链表节点
#[derive(Debug)]
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let list = Cons(1,
        Box::new(Cons(2,
            Box::new(Cons(3,
                Box::new(Nil)
            ))
        ))
    );

    println!("{:?}", list);
}
```

**使用场景 3: Trait 对象**

```rust
trait Animal {
    fn speak(&self);
}

struct Dog;
impl Animal for Dog {
    fn speak(&self) {
        println!("Woof!");
    }
}

struct Cat;
impl Animal for Cat {
    fn speak(&self) {
        println!("Meow!");
    }
}

// 存储不同类型的 trait 对象
let animals: Vec<Box<dyn Animal>> = vec![
    Box::new(Dog),
    Box::new(Cat),
];

for animal in animals {
    animal.speak();
}
```

**对比 TypeScript**：

```typescript
interface Animal {
    speak(): void;
}

class Dog implements Animal {
    speak() { console.log("Woof!"); }
}

class Cat implements Animal {
    speak() { console.log("Meow!"); }
}

const animals: Animal[] = [new Dog(), new Cat()];
animals.forEach(a => a.speak());
```

### 5.4 Rc<T> - 引用计数（单线程）

`Rc<T>` (Reference Counted) 允许多个所有者共享数据。

**基本用法**：

```rust
use std::rc::Rc;

let a = Rc::new(5);
println!("count = {}", Rc::strong_count(&a));  // 1

let b = Rc::clone(&a);  // 引用计数 +1
println!("count = {}", Rc::strong_count(&a));  // 2

{
    let c = Rc::clone(&a);  // 引用计数 +1
    println!("count = {}", Rc::strong_count(&a));  // 3
}  // c 离开作用域，引用计数 -1

println!("count = {}", Rc::strong_count(&a));  // 2
```

**对比 TypeScript**：

TypeScript 的 GC 自动管理引用计数：

```typescript
let obj = { value: 5 };
let ref1 = obj;  // 引用 +1
let ref2 = obj;  // 引用 +1
// GC 自动追踪引用数量
```

Rust 的 `Rc` 是显式的：

```rust
let obj = Rc::new(5);
let ref1 = Rc::clone(&obj);  // 显式增加引用计数
let ref2 = Rc::clone(&obj);
```

**实际应用：图数据结构**

```rust
use std::rc::Rc;

#[derive(Debug)]
struct Node {
    value: i32,
    children: Vec<Rc<Node>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: vec![],
    });

    let branch = Rc::new(Node {
        value: 5,
        children: vec![Rc::clone(&leaf)],
    });

    let root = Rc::new(Node {
        value: 10,
        children: vec![Rc::clone(&branch), Rc::clone(&leaf)],
    });

    // leaf 被 branch 和 root 共享
    println!("leaf count = {}", Rc::strong_count(&leaf));  // 3
}
```

**⚠️ 注意**：`Rc` 不是线程安全的！

```rust
use std::rc::Rc;
use std::thread;

let data = Rc::new(42);

// ❌ 编译错误：Rc 不能在线程间共享
// thread::spawn(move || {
//     println!("{}", data);
// });
```

### 5.5 Arc<T> - 原子引用计数（多线程）

`Arc<T>` (Atomic Reference Counted) 是 `Rc` 的线程安全版本。

**基本用法**：

```rust
use std::sync::Arc;
use std::thread;

let data = Arc::new(vec![1, 2, 3]);

let mut handles = vec![];

for _ in 0..3 {
    let data_clone = Arc::clone(&data);
    let handle = thread::spawn(move || {
        println!("Data: {:?}", data_clone);
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}
```

**对比 Rc**：

| 特性 | Rc<T> | Arc<T> |
|------|-------|--------|
| 线程安全 | ❌ 单线程 | ✅ 多线程 |
| 性能 | 快（无原子操作） | 稍慢（原子操作） |
| 使用场景 | 单线程共享 | 跨线程共享 |

**lumenium 项目示例**：

```rust
use std::sync::Arc;
use parking_lot::Mutex;  // 更快的 Mutex

// lumenium 中的共享状态
pub struct AppState {
    pub executor: Arc<Mutex<CommandExecutor>>,
    pub workspace_path: Arc<PathBuf>,
}

impl AppState {
    pub fn new(workspace_path: PathBuf) -> Self {
        Self {
            executor: Arc::new(Mutex::new(CommandExecutor::new())),
            workspace_path: Arc::new(workspace_path),
        }
    }
}
```

### 5.6 RefCell<T> - 内部可变性（单线程）

`RefCell<T>` 允许在不可变引用的情况下修改数据（运行时借用检查）。

**问题场景**：

```rust
// ❌ 编译错误
let data = Rc::new(5);
// *data = 10;  // 错误：Rc 不可变
```

**解决方案**：

```rust
use std::rc::Rc;
use std::cell::RefCell;

let data = Rc::new(RefCell::new(5));

// 可变借用
*data.borrow_mut() = 10;

// 不可变借用
println!("{}", data.borrow());  // 10
```

**借用规则（运行时检查）**：

```rust
use std::cell::RefCell;

let data = RefCell::new(5);

// ✅ 多个不可变借用
let r1 = data.borrow();
let r2 = data.borrow();
println!("{}, {}", r1, r2);

// ❌ 运行时 panic：已有不可变借用时不能可变借用
// let mut r3 = data.borrow_mut();  // panic!
```

**对比编译时借用检查**：

```rust
// 编译时检查（默认）
let mut x = 5;
let r1 = &x;
let r2 = &x;
// let r3 = &mut x;  // ❌ 编译错误

// 运行时检查（RefCell）
let x = RefCell::new(5);
let r1 = x.borrow();
let r2 = x.borrow();
// let r3 = x.borrow_mut();  // ❌ 运行时 panic
```

**实际应用：模拟对象**

```rust
use std::cell::RefCell;

struct MockDatabase {
    query_count: RefCell<i32>,
}

impl MockDatabase {
    fn new() -> Self {
        Self {
            query_count: RefCell::new(0),
        }
    }

    fn query(&self, sql: &str) -> String {
        // 即使 &self 是不可变的，也能修改内部计数
        *self.query_count.borrow_mut() += 1;
        format!("Result of: {}", sql)
    }

    fn count(&self) -> i32 {
        *self.query_count.borrow()
    }
}

#[test]
fn test_query_count() {
    let db = MockDatabase::new();
    db.query("SELECT * FROM users");
    db.query("SELECT * FROM posts");
    assert_eq!(db.count(), 2);
}
```

### 5.7 Cell<T> - 简单内部可变性

`Cell<T>` 是 `RefCell<T>` 的简化版，用于 Copy 类型。

**基本用法**：

```rust
use std::cell::Cell;

struct Counter {
    count: Cell<i32>,
}

impl Counter {
    fn new() -> Self {
        Self {
            count: Cell::new(0),
        }
    }

    fn increment(&self) {
        // 直接 set，无需 borrow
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

**Cell vs RefCell**：

| 特性 | Cell<T> | RefCell<T> |
|------|---------|------------|
| 适用类型 | Copy 类型 | 所有类型 |
| 借用检查 | 无 | 运行时 |
| 性能 | 快 | 稍慢 |
| API | `get()`, `set()` | `borrow()`, `borrow_mut()` |

```rust
use std::cell::{Cell, RefCell};

// Cell - Copy 类型
let x = Cell::new(5);
x.set(10);
let value = x.get();

// RefCell - 非 Copy 类型
let y = RefCell::new(String::from("hello"));
y.borrow_mut().push_str(" world");
println!("{}", y.borrow());
```

### 5.8 Mutex<T> 和 RwLock<T> - 线程安全的内部可变性

**Mutex<T>** - 互斥锁：

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter_clone = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter_clone.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("Result: {}", *counter.lock().unwrap());  // 10
```

**RwLock<T>** - 读写锁：

允许多个读者或一个写者。

```rust
use std::sync::{Arc, RwLock};
use std::thread;

let data = Arc::new(RwLock::new(vec![1, 2, 3]));

// 多个读者
let data1 = Arc::clone(&data);
let reader1 = thread::spawn(move || {
    let r = data1.read().unwrap();
    println!("Reader 1: {:?}", *r);
});

let data2 = Arc::clone(&data);
let reader2 = thread::spawn(move || {
    let r = data2.read().unwrap();
    println!("Reader 2: {:?}", *r);
});

// 一个写者
let data3 = Arc::clone(&data);
let writer = thread::spawn(move || {
    let mut w = data3.write().unwrap();
    w.push(4);
});

reader1.join().unwrap();
reader2.join().unwrap();
writer.join().unwrap();

println!("Final: {:?}", *data.read().unwrap());
```

**Mutex vs RwLock**：

| 特性 | Mutex<T> | RwLock<T> |
|------|----------|-----------|
| 并发读 | ❌ | ✅ |
| 性能（读多） | 低 | 高 |
| 性能（写多） | 高 | 低 |
| 复杂度 | 简单 | 稍复杂 |

### 5.9 组合使用智能指针

**常见组合**：

```rust
use std::rc::Rc;
use std::cell::RefCell;
use std::sync::{Arc, Mutex};

// 1. Rc<RefCell<T>> - 单线程共享可变数据
let data = Rc::new(RefCell::new(vec![1, 2, 3]));
let data_clone = Rc::clone(&data);
data_clone.borrow_mut().push(4);

// 2. Arc<Mutex<T>> - 多线程共享可变数据
let data = Arc::new(Mutex::new(vec![1, 2, 3]));
let data_clone = Arc::clone(&data);
std::thread::spawn(move || {
    data_clone.lock().unwrap().push(4);
});

// 3. Box<dyn Trait> - 动态分发
trait Draw {
    fn draw(&self);
}

let components: Vec<Box<dyn Draw>> = vec![/* ... */];
```

**选择指南**：

```
需要堆分配？
  └─> 是: Box<T>

需要共享所有权？
  └─> 是: 单线程？
        └─> 是: Rc<T>
        └─> 否: Arc<T>

需要内部可变性？
  └─> 是: 单线程？
        └─> 是: Copy 类型？
              └─> 是: Cell<T>
              └─> 否: RefCell<T>
        └─> 否: Mutex<T> 或 RwLock<T>
```

### 5.10 lumenium 项目中的实例

```rust
// lumenium-ui/src/state.rs (简化)
use std::sync::Arc;
use parking_lot::Mutex;
use gpui::Global;

/// 全局应用状态
pub struct AppState {
    /// 命令执行器（需要跨线程访问）
    pub executor: Arc<Mutex<CommandExecutor>>,

    /// 工作区路径（只读共享）
    pub workspace_path: Arc<PathBuf>,
}

impl Global for AppState {}

impl AppState {
    pub fn new(workspace_path: PathBuf, executor: CommandExecutor) -> Self {
        Self {
            executor: Arc::new(Mutex::new(executor)),
            workspace_path: Arc::new(workspace_path),
        }
    }

    /// 在 GPUI 上下文中设置全局状态
    pub fn init(workspace_path: PathBuf, executor: CommandExecutor, cx: &mut App) {
        let state = Self::new(workspace_path, executor);
        cx.set_global(state);
    }

    /// 获取全局状态
    pub fn global(cx: &App) -> &Self {
        cx.global::<Self>()
    }
}

// 使用示例
pub struct PageEditorPanel {
    current_page_id: Option<PageId>,
}

impl Render for PageEditorPanel {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let state = AppState::global(cx);

        // 锁定 executor 并读取 page
        let executor = state.executor.lock();
        let page = executor.get_page(self.current_page_id);

        // 使用 Arc 共享 workspace_path（无需 clone String）
        let workspace = &state.workspace_path;

        // ... 渲染逻辑
    }
}
```

**为什么这样设计**：

1. **`Arc<Mutex<CommandExecutor>>`**:
   - `Arc`: 多个组件共享 executor
   - `Mutex`: executor 需要可变访问（执行命令）
   - 跨线程安全（GPUI 可能在不同线程渲染）

2. **`Arc<PathBuf>`**:
   - `Arc`: 多个组件共享路径
   - 无 `Mutex`: 路径是只读的
   - 避免 clone `String`（零拷贝共享）

### 5.11 智能指针的性能考虑

**内存开销**：

```rust
use std::mem::size_of;

println!("T:           {}", size_of::<i32>());        // 4 字节
println!("Box<T>:      {}", size_of::<Box<i32>>());   // 8 字节（指针）
println!("Rc<T>:       {}", size_of::<Rc<i32>>());    // 8 字节（指针）
println!("Arc<T>:      {}", size_of::<Arc<i32>>());   // 8 字节（指针）

// 但 Rc 和 Arc 有额外的堆上开销（引用计数）
```

**性能对比**：

| 操作 | 直接访问 | Box | Rc | Arc |
|------|---------|-----|----|----|
| 创建 | 快 | 慢（堆分配） | 慢（堆分配 + 计数） | 慢（堆分配 + 原子计数） |
| 克隆 | - | 慢（深拷贝） | 快（增加计数） | 中（原子增加计数） |
| 访问 | 快 | 快（一次间接） | 快（一次间接） | 快（一次间接） |
| 线程安全 | ❌ | ❌ | ❌ | ✅ |

**最佳实践**：

```rust
// ✅ 优先使用所有权
fn process(data: String) { /* ... */ }

// ✅ 其次使用借用
fn process(data: &str) { /* ... */ }

// ⚠️ 必要时使用 Box
fn process(data: Box<LargeStruct>) { /* ... */ }

// ⚠️ 确实需要共享时使用 Rc/Arc
fn process(data: Rc<SharedData>) { /* ... */ }
```

### 5.12 常见陷阱和解决方案

**陷阱 1: 循环引用**

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: Option<Rc<RefCell<Node>>>,
    children: Vec<Rc<RefCell<Node>>>,
}

// ❌ 问题：parent 和 child 互相引用，导致内存泄漏
```

**解决方案：使用 Weak**

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: Option<Weak<RefCell<Node>>>,  // 使用 Weak 打破循环
    children: Vec<Rc<RefCell<Node>>>,
}
```

**陷阱 2: RefCell 运行时 panic**

```rust
use std::cell::RefCell;

let data = RefCell::new(5);
let r1 = data.borrow();
// let r2 = data.borrow_mut();  // ❌ panic: already borrowed
```

**解决方案：使用 try_borrow**

```rust
let data = RefCell::new(5);
let r1 = data.borrow();

match data.try_borrow_mut() {
    Ok(mut r2) => { /* ... */ },
    Err(_) => println!("Already borrowed!"),
}
```

**陷阱 3: Mutex 死锁**

```rust
use std::sync::Mutex;

let m = Mutex::new(5);
let _guard1 = m.lock().unwrap();
// let _guard2 = m.lock().unwrap();  // ❌ 死锁！
```

**解决方案：及时释放锁**

```rust
let m = Mutex::new(5);
{
    let _guard1 = m.lock().unwrap();
    // 使用 guard1
}  // guard1 在这里释放

let _guard2 = m.lock().unwrap();  // ✅
```

### 5.13 Cow<T> - Clone on Write（写时克隆）

`Cow` 是一个枚举类型，可以同时表示**借用的数据**或**拥有所有权的数据**，根据使用情况自动选择。

#### 5.13.1 什么是 Cow？

**定义**：

```rust
pub enum Cow<'a, B>
where
    B: 'a + ToOwned + ?Sized,
{
    Borrowed(&'a B),      // 借用的数据
    Owned(<B as ToOwned>::Owned),  // 拥有的数据
}
```

**最常用的类型**：

```rust
use std::borrow::Cow;

// 字符串
Cow<'a, str>       // Borrowed(&str) 或 Owned(String)

// 切片
Cow<'a, [T]>       // Borrowed(&[T]) 或 Owned(Vec<T>)

// Path
Cow<'a, Path>      // Borrowed(&Path) 或 Owned(PathBuf)
```

#### 5.13.2 为什么需要 Cow？

**问题场景**：

```rust
// 有时需要修改字符串，有时不需要
fn process_text(input: &str) -> String {
    if input.contains("bad_word") {
        input.replace("bad_word", "***")  // 需要分配新字符串
    } else {
        input.to_string()  // ❌ 不必要的克隆！
    }
}
```

**使用 Cow 优化**：

```rust
use std::borrow::Cow;

fn process_text(input: &str) -> Cow<str> {
    if input.contains("bad_word") {
        Cow::Owned(input.replace("bad_word", "***"))  // 需要时才分配
    } else {
        Cow::Borrowed(input)  // ✅ 不修改就借用，零拷贝！
    }
}

// 使用
let text = "Hello, world!";
let result = process_text(text);
// result 是 Borrowed，没有分配内存

let text2 = "This has bad_word in it";
let result2 = process_text(text2);
// result2 是 Owned，分配了新字符串
```

**性能对比**：

| 实现方式 | 不需要修改时 | 需要修改时 |
|---------|------------|-----------|
| 总是返回 `String` | 慢（总是克隆） | 慢（克隆） |
| 返回 `Cow<str>` | 快（零拷贝借用） | 慢（克隆） |

#### 5.13.3 对比 TypeScript

TypeScript 没有 Cow 的概念，因为 GC 管理内存：

```typescript
function processText(input: string): string {
    if (input.includes("bad_word")) {
        return input.replace("bad_word", "***");
    } else {
        return input;  // 只是返回引用，没有拷贝
    }
}
```

在 TypeScript 中，字符串是不可变的且自动共享，不需要显式优化。

**Rust**：

- 需要明确区分借用 (`&str`) 和拥有 (`String`)
- `Cow` 让你在两者间灵活切换
- 编译时优化，零运行时开销

#### 5.13.4 基本操作

**创建 Cow**：

```rust
use std::borrow::Cow;

// 从借用创建
let borrowed: Cow<str> = Cow::Borrowed("hello");

// 从拥有创建
let owned: Cow<str> = Cow::Owned(String::from("hello"));

// 自动转换（From trait）
let cow1: Cow<str> = "hello".into();  // Borrowed
let cow2: Cow<str> = String::from("hello").into();  // Owned
```

**获取值**：

```rust
let cow: Cow<str> = Cow::Borrowed("hello");

// 获取引用（无论是 Borrowed 还是 Owned）
let s: &str = &cow;  // 或者 cow.as_ref()

// 转换为 Owned（如果已经是 Owned 则不分配）
let owned: String = cow.into_owned();
```

**修改（自动转为 Owned）**：

```rust
let mut cow: Cow<str> = Cow::Borrowed("hello");

// to_mut() 会在必要时克隆
let s: &mut String = cow.to_mut();
s.push_str(" world");

// 现在 cow 是 Owned
println!("{}", cow);  // "hello world"
```

#### 5.13.5 实际应用场景

**场景 1: 条件性修改字符串**

```rust
use std::borrow::Cow;

fn add_prefix_if_needed(text: &str, prefix: &str) -> Cow<str> {
    if text.starts_with(prefix) {
        Cow::Borrowed(text)  // 已有前缀，直接借用
    } else {
        Cow::Owned(format!("{}{}", prefix, text))  // 需要添加，分配新字符串
    }
}

// 使用
let text1 = "prefix_data";
let result1 = add_prefix_if_needed(text1, "prefix_");
// result1 是 Borrowed，零拷贝

let text2 = "data";
let result2 = add_prefix_if_needed(text2, "prefix_");
// result2 是 Owned，分配了 "prefix_data"
```

**场景 2: 文件路径处理**

```rust
use std::borrow::Cow;
use std::path::{Path, PathBuf};

fn ensure_extension(path: &Path, ext: &str) -> Cow<Path> {
    if path.extension().and_then(|s| s.to_str()) == Some(ext) {
        Cow::Borrowed(path)  // 已有正确扩展名
    } else {
        let mut path_buf = path.to_path_buf();
        path_buf.set_extension(ext);
        Cow::Owned(path_buf)  // 需要修改扩展名
    }
}

// 使用
let path1 = Path::new("file.txt");
let result1 = ensure_extension(path1, "txt");
// Borrowed，零拷贝

let path2 = Path::new("file.md");
let result2 = ensure_extension(path2, "txt");
// Owned，分配了新的 PathBuf
```

**场景 3: 配置值的延迟求值**

```rust
use std::borrow::Cow;

struct Config {
    name: String,
}

impl Config {
    fn get_display_name(&self) -> Cow<str> {
        if self.name.is_empty() {
            Cow::Borrowed("Unnamed")  // 默认值，借用静态字符串
        } else {
            Cow::Borrowed(&self.name)  // 使用配置的名字
        }
    }

    fn get_formatted_name(&self) -> Cow<str> {
        if self.name.is_empty() {
            Cow::Borrowed("Unnamed")
        } else if self.name.len() > 20 {
            Cow::Owned(format!("{}...", &self.name[..17]))  // 需要截断
        } else {
            Cow::Borrowed(&self.name)  // 直接使用
        }
    }
}
```

**场景 4: HTML/XML 转义**

```rust
use std::borrow::Cow;

fn escape_html(input: &str) -> Cow<str> {
    // 检查是否需要转义
    if input.contains(&['<', '>', '&', '"', '\''][..]) {
        // 需要转义，分配新字符串
        let mut output = String::with_capacity(input.len());
        for ch in input.chars() {
            match ch {
                '<' => output.push_str("&lt;"),
                '>' => output.push_str("&gt;"),
                '&' => output.push_str("&amp;"),
                '"' => output.push_str("&quot;"),
                '\'' => output.push_str("&#x27;"),
                _ => output.push(ch),
            }
        }
        Cow::Owned(output)
    } else {
        // 不需要转义，直接借用
        Cow::Borrowed(input)
    }
}

// 使用
let safe = "Hello World";
let result1 = escape_html(safe);
// Borrowed，零拷贝

let unsafe_text = "<script>alert('xss')</script>";
let result2 = escape_html(unsafe_text);
// Owned，转义后的字符串
```

#### 5.13.6 lumenium 项目中的应用

```rust
use std::borrow::Cow;

// 处理 Page 标题的显示
impl Page {
    /// 获取显示标题（如果为空则使用默认值）
    pub fn display_title(&self) -> Cow<str> {
        if self.title.is_empty() {
            Cow::Borrowed("Untitled Page")  // 默认值，零拷贝
        } else {
            Cow::Borrowed(&self.title)  // 使用实际标题
        }
    }

    /// 获取格式化的标题（添加前缀或截断）
    pub fn formatted_title(&self, max_len: usize) -> Cow<str> {
        if self.title.len() <= max_len {
            Cow::Borrowed(&self.title)  // 不需要截断
        } else {
            Cow::Owned(format!("{}...", &self.title[..max_len - 3]))  // 需要截断
        }
    }
}

// 处理文件路径
fn get_page_path(workspace: &Path, page_id: &str) -> Cow<Path> {
    let mut path = workspace.to_path_buf();
    path.push("pages");
    path.push(format!("{}.md", page_id));
    Cow::Owned(path)  // 构造了新路径
}
```

#### 5.13.7 Cow 与其他类型的组合

**Cow 与函数参数**：

```rust
use std::borrow::Cow;

// ✅ 好的 API 设计：接受 Cow 参数
fn process(input: Cow<str>) {
    // 可以接受 &str 或 String
    println!("{}", input);
}

// 调用
process("hello".into());  // 传递 &str
process(String::from("hello").into());  // 传递 String

// ✅ 更灵活：使用 Into
fn process_flexible(input: impl Into<Cow<'static, str>>) {
    let cow: Cow<str> = input.into();
    println!("{}", cow);
}
```

**Cow 与 Option**：

```rust
use std::borrow::Cow;

fn get_value(input: Option<&str>) -> Cow<str> {
    match input {
        Some(s) => Cow::Borrowed(s),
        None => Cow::Borrowed("default"),
    }
}
```

**Cow 与 Result**：

```rust
use std::borrow::Cow;

fn validate_and_fix(input: &str) -> Result<Cow<str>, String> {
    if input.is_empty() {
        Err("Input cannot be empty".to_string())
    } else if input.trim() == input {
        Ok(Cow::Borrowed(input))  // 不需要修复
    } else {
        Ok(Cow::Owned(input.trim().to_string()))  // 需要 trim
    }
}
```

#### 5.13.8 性能分析

**基准测试**：

```rust
use std::borrow::Cow;

// 不使用 Cow（总是克隆）
fn without_cow(input: &str) -> String {
    if input.len() > 10 {
        input[..10].to_string()
    } else {
        input.to_string()  // ❌ 不必要的克隆
    }
}

// 使用 Cow（按需克隆）
fn with_cow(input: &str) -> Cow<str> {
    if input.len() > 10 {
        Cow::Owned(input[..10].to_string())
    } else {
        Cow::Borrowed(input)  // ✅ 零拷贝
    }
}

// 性能对比
let short_text = "hello";

// without_cow: 分配了新 String
// with_cow: 零拷贝，只借用
```

**性能结论**：

| 场景 | 不使用 Cow | 使用 Cow | 性能提升 |
|------|-----------|---------|---------|
| 不需要修改（90% 的情况） | 慢（总是克隆） | 快（零拷贝） | 10-100x |
| 需要修改（10% 的情况） | 慢 | 慢 | 相同 |
| 总体 | - | - | 显著提升 |

#### 5.13.9 何时使用 Cow？

**✅ 适合使用 Cow**：

1. **大部分情况不需要修改**
   ```rust
   fn maybe_escape(input: &str) -> Cow<str> {
       // 90% 不需要转义，10% 需要
   }
   ```

2. **条件性转换**
   ```rust
   fn normalize_path(path: &Path) -> Cow<Path> {
       // 有时需要规范化，有时不需要
   }
   ```

3. **优化返回值**
   ```rust
   fn get_title(&self) -> Cow<str> {
       // 有时返回字段，有时返回默认值
   }
   ```

**❌ 不适合使用 Cow**：

1. **总是需要修改**
   ```rust
   // ❌ 不要用 Cow
   fn always_uppercase(input: &str) -> Cow<str> {
       Cow::Owned(input.to_uppercase())  // 总是 Owned，没意义
   }

   // ✅ 直接返回 String
   fn always_uppercase(input: &str) -> String {
       input.to_uppercase()
   }
   ```

2. **简单场景**
   ```rust
   // ❌ 过度设计
   fn get_name(&self) -> Cow<str> {
       Cow::Borrowed(&self.name)
   }

   // ✅ 直接返回引用
   fn get_name(&self) -> &str {
       &self.name
   }
   ```

3. **性能不重要的地方**
   - 如果代码不在热路径上，不需要过度优化

#### 5.13.10 常见模式

**模式 1: 延迟克隆**

```rust
use std::borrow::Cow;

let mut data: Cow<str> = Cow::Borrowed("original");

// 只在需要修改时才克隆
if need_modify {
    data.to_mut().push_str(" modified");
}

println!("{}", data);
```

**模式 2: 条件性所有权**

```rust
fn get_text(use_default: bool, custom: &str) -> Cow<str> {
    if use_default {
        Cow::Borrowed("default")  // 静态字符串
    } else {
        Cow::Borrowed(custom)  // 借用参数
    }
}
```

**模式 3: 链式调用**

```rust
fn process_chain(input: &str) -> Cow<str> {
    let step1 = add_prefix_if_needed(input, "prefix_");
    let step2 = ensure_suffix(&step1, "_suffix");
    step2
}
```

#### 5.13.11 Cow 的限制

**限制 1: 只能用于实现 ToOwned 的类型**

```rust
// ✅ 可以
Cow<str>       // str 实现了 ToOwned
Cow<[T]>       // [T] 实现了 ToOwned
Cow<Path>      // Path 实现了 ToOwned

// ❌ 不可以（自定义类型需要实现 ToOwned）
Cow<MyStruct>  // 需要实现 ToOwned trait
```

**限制 2: 生命周期约束**

```rust
fn create_cow() -> Cow<'static, str> {
    // ✅ 'static 字符串
    Cow::Borrowed("hello")
}

fn create_cow2(input: &str) -> Cow<str> {
    // ❌ 不能返回 'static Cow
    // Cow::Borrowed(input)  // 生命周期不匹配

    // ✅ 克隆为 Owned
    Cow::Owned(input.to_string())
}
```

#### 5.13.12 与 TypeScript 的深度对比

| 特性 | TypeScript | Rust Cow |
|------|-----------|----------|
| 字符串不可变 | ✅ 自动 | ✅ 显式优化 |
| 引用共享 | ✅ GC 自动 | ✅ 借用或拥有 |
| 性能优化 | ❌ 依赖 GC | ✅ 编译时优化 |
| 零拷贝 | ❌ (V8 内部优化) | ✅ 显式控制 |
| 内存控制 | ❌ | ✅ 完全控制 |

**TypeScript 示例**：

```typescript
function processText(input: string): string {
    // JavaScript 引擎内部可能优化，但不保证
    if (input.includes("bad")) {
        return input.replace("bad", "***");
    }
    return input;  // 可能分配新字符串，取决于引擎
}
```

**Rust Cow 示例**：

```rust
fn process_text(input: &str) -> Cow<str> {
    if input.contains("bad") {
        Cow::Owned(input.replace("bad", "***"))
    } else {
        Cow::Borrowed(input)  // 保证零拷贝
    }
}
```

#### 5.13.13 总结

**Cow 核心概念**：

1. ✅ **Clone on Write** - 只在写入时才克隆
2. ✅ **零拷贝优化** - 不需要修改时借用，无分配
3. ✅ **编译时决策** - 编译器优化，零运行时开销
4. ✅ **灵活性** - 可以同时处理借用和拥有的数据

**何时使用**：

```
大部分情况不需要修改数据？
  └─> 是: 使用 Cow
        └─> 性能提升显著（零拷贝）

总是需要修改？
  └─> 否: 直接返回 String/Vec/PathBuf
        └─> Cow 没有帮助
```

**最佳实践**：

```rust
// ✅ 优先：直接借用
fn get(&self) -> &str { &self.data }

// ✅ 其次：直接拥有
fn transform(&self) -> String { self.data.to_uppercase() }

// ✅ 最后：Cow（条件性修改）
fn maybe_transform(&self) -> Cow<str> {
    if condition {
        Cow::Owned(self.data.to_uppercase())
    } else {
        Cow::Borrowed(&self.data)
    }
}
```

### 5.14 总结

**智能指针对比表**：

| 智能指针 | 所有权 | 可变性 | 线程安全 | 使用场景 |
|---------|--------|--------|---------|---------|
| `Box<T>` | 单一 | 可变 | ❌ | 堆分配、递归类型 |
| `Rc<T>` | 共享 | 不可变 | ❌ | 单线程共享只读 |
| `Arc<T>` | 共享 | 不可变 | ✅ | 多线程共享只读 |
| `RefCell<T>` | 单一 | 内部可变 | ❌ | 运行时借用检查 |
| `Cell<T>` | 单一 | 内部可变 | ❌ | Copy 类型的内部可变 |
| `Mutex<T>` | 共享 | 内部可变 | ✅ | 多线程共享可变 |
| `RwLock<T>` | 共享 | 内部可变 | ✅ | 多线程读多写少 |

**选择决策树**：

```
1. 需要在堆上分配？
   └─> Box<T>

2. 需要多个所有者？
   ├─> 单线程 -> Rc<T>
   └─> 多线程 -> Arc<T>

3. 需要内部可变性（不可变引用下修改）？
   ├─> 单线程
   │   ├─> Copy 类型 -> Cell<T>
   │   └─> 非 Copy -> RefCell<T>
   └─> 多线程
       ├─> 读多写少 -> RwLock<T>
       └─> 其他 -> Mutex<T>

4. 组合使用
   ├─> Rc<RefCell<T>> - 单线程共享可变
   ├─> Arc<Mutex<T>> - 多线程共享可变
   └─> Box<dyn Trait> - 动态分发
```

**关键要点**：

1. ✅ Rust 没有 GC，智能指针提供了灵活的内存管理
2. ✅ 优先使用所有权和借用，必要时才用智能指针
3. ✅ 单线程用 `Rc`，多线程用 `Arc`
4. ✅ 需要内部可变性时，单线程用 `RefCell`，多线程用 `Mutex`
5. ⚠️ 注意循环引用（使用 `Weak` 解决）
6. ⚠️ 注意 `RefCell` 运行时 panic（使用 `try_borrow`）
7. ⚠️ 注意 `Mutex` 死锁（及时释放锁）

---

## Day 6-7: Trait 系统和泛型

### 4.1 Trait（类似 TypeScript interface + Haskell typeclass）

```rust
trait Summary {
    fn summarize(&self) -> String;

    // 默认实现
    fn default_summary(&self) -> String {
        String::from("(Read more...)")
    }
}

struct Article {
    title: String,
    content: String,
}

impl Summary for Article {
    fn summarize(&self) -> String {
        format!("{}: {}", self.title, self.content)
    }
}

// 使用
let article = Article {
    title: String::from("Rust"),
    content: String::from("Great language"),
};
println!("{}", article.summarize());
```

**对比 TypeScript**:
```typescript
interface Summary {
    summarize(): string;
}

class Article implements Summary {
    constructor(public title: string, public content: string) {}

    summarize(): string {
        return `${this.title}: ${this.content}`;
    }
}
```

**对比 Haskell**:
```haskell
class Summary a where
    summarize :: a -> String

instance Summary Article where
    summarize article = title article ++ ": " ++ content article
```

### 4.2 Trait Bounds

```rust
// 函数参数
fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}

// 等价写法（Trait Bound）
fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}

// 多个 trait
fn notify<T: Summary + Display>(item: &T) {
    // ...
}

// where 子句（更清晰）
fn some_function<T, U>(t: &T, u: &U) -> String
where
    T: Summary + Clone,
    U: Clone + Debug,
{
    // ...
}
```

### 4.3 常用 Trait

**Debug 和 Display**:

```rust
#[derive(Debug)]
struct Point {
    x: i32,
    y: i32,
}

let p = Point { x: 1, y: 2 };
println!("{:?}", p);  // Debug: Point { x: 1, y: 2 }
println!("{:#?}", p); // Pretty Debug

// 手动实现 Display
use std::fmt;

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

println!("{}", p);  // Display: (1, 2)
```

**Clone 和 Copy**:

```rust
#[derive(Clone)]
struct MyStruct {
    data: String,
}

let s1 = MyStruct { data: String::from("hello") };
let s2 = s1.clone();  // 深拷贝

// Copy（只能用于简单类型）
#[derive(Clone, Copy)]
struct Point {
    x: i32,
    y: i32,
}

let p1 = Point { x: 1, y: 2 };
let p2 = p1;  // 自动拷贝，p1 仍然有效
```

**PartialEq 和 Eq**:

```rust
#[derive(PartialEq, Eq)]
struct User {
    name: String,
    age: u32,
}

let user1 = User { name: String::from("Alice"), age: 30 };
let user2 = User { name: String::from("Alice"), age: 30 };

assert_eq!(user1, user2);  // ✅
```

### 4.4 泛型

```rust
// 泛型结构体
struct Point<T> {
    x: T,
    y: T,
}

let int_point = Point { x: 5, y: 10 };
let float_point = Point { x: 1.0, y: 4.0 };

// 多个泛型参数
struct Point<T, U> {
    x: T,
    y: U,
}

let mixed = Point { x: 5, y: 4.0 };

// 泛型方法
impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

// 仅为特定类型实现
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}
```

**泛型函数**:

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
println!("Largest: {}", result);
```

### 4.5 深入理解 Derive 宏

`#[derive(...)]` 是 Rust 中最常用的宏之一，用于**自动生成** trait 的实现代码。

#### 4.5.1 什么是 Derive？

**对比 TypeScript** - 需要手动实现：

```typescript
class Point {
    x: number;
    y: number;

    // 手动实现克隆
    clone(): Point {
        return new Point(this.x, this.y);
    }

    // 手动实现相等比较
    equals(other: Point): boolean {
        return this.x === other.x && this.y === other.y;
    }

    // 手动实现字符串表示
    toString(): string {
        return `Point { x: ${this.x}, y: ${this.y} }`;
    }
}
```

**Rust** - 用 derive 自动生成：

```rust
#[derive(Clone, PartialEq, Debug)]
struct Point {
    x: i32,
    y: i32,
}

// 编译器自动生成了：
// - Clone trait 的实现
// - PartialEq trait 的实现
// - Debug trait 的实现

let p1 = Point { x: 1, y: 2 };
let p2 = p1.clone();           // ✅ Clone
println!("{:?}", p1);          // ✅ Debug
assert_eq!(p1, p2);            // ✅ PartialEq
```

#### 4.5.2 常用 Derive Traits 详解

**`Debug` - 调试输出**

```rust
#[derive(Debug)]
struct User {
    name: String,
    age: u32,
}

let user = User {
    name: String::from("Alice"),
    age: 30,
};

println!("{:?}", user);      // User { name: "Alice", age: 30 }
println!("{:#?}", user);     // Pretty print（美化输出）
```

**何时使用**：
- ✅ 几乎所有类型都应该 derive Debug
- ✅ 用于调试和日志输出
- ✅ 测试中非常有用

**`Clone` - 深拷贝**

```rust
#[derive(Clone, Debug)]
struct User {
    name: String,
    age: u32,
}

let user1 = User {
    name: String::from("Alice"),
    age: 30,
};

let user2 = user1.clone();  // 深拷贝
println!("{:?}", user1);    // ✅ user1 仍然有效
println!("{:?}", user2);    // ✅ user2 是独立的副本
```

编译器生成的代码（简化）：

```rust
impl Clone for User {
    fn clone(&self) -> Self {
        User {
            name: self.name.clone(),  // String 的 clone
            age: self.age,            // i32 实现了 Copy
        }
    }
}
```

**`Copy` - 栈拷贝**

```rust
#[derive(Clone, Copy, Debug)]  // Copy 需要同时 derive Clone
struct Point {
    x: i32,
    y: i32,
}

let p1 = Point { x: 1, y: 2 };
let p2 = p1;  // 自动复制，不是移动

println!("{:?}", p1);  // ✅ p1 仍然有效
println!("{:?}", p2);  // ✅ p2 是副本
```

**限制**：
- ❌ 只能用于所有字段都实现了 Copy 的类型
- ❌ 不能包含 String, Vec 等堆分配的类型

```rust
// ❌ 错误示例
#[derive(Copy, Clone)]
struct User {
    name: String,  // String 没有实现 Copy
    age: u32,
}
// 编译错误：the trait `Copy` may not be implemented for this type
```

**Copy vs Clone 对比**：

| 特性 | Copy | Clone |
|------|------|-------|
| 调用方式 | 自动 | 显式调用 `.clone()` |
| 性能 | 快（位复制） | 慢（可能涉及堆分配） |
| 适用类型 | 简单类型 | 所有类型 |
| 例子 | `i32`, `bool`, `(i32, i32)` | `String`, `Vec`, 自定义结构体 |

**`PartialEq` 和 `Eq` - 相等比较**

```rust
#[derive(PartialEq, Debug)]
struct Point {
    x: i32,
    y: i32,
}

let p1 = Point { x: 1, y: 2 };
let p2 = Point { x: 1, y: 2 };
let p3 = Point { x: 2, y: 3 };

assert_eq!(p1, p2);  // ✅ 相等
assert_ne!(p1, p3);  // ✅ 不相等
```

编译器生成：

```rust
impl PartialEq for Point {
    fn eq(&self, other: &Self) -> bool {
        self.x == other.x && self.y == other.y
    }
}
```

**`Eq`** 是标记 trait，表示相等关系满足自反性、对称性、传递性：

```rust
#[derive(PartialEq, Eq)]  // Eq 需要先 derive PartialEq
struct Point {
    x: i32,
    y: i32,
}
```

**`PartialOrd` 和 `Ord` - 排序**

```rust
#[derive(PartialEq, Eq, PartialOrd, Ord, Debug)]
struct Point {
    x: i32,
    y: i32,
}

let mut points = vec![
    Point { x: 3, y: 1 },
    Point { x: 1, y: 2 },
    Point { x: 2, y: 3 },
];

points.sort();  // ✅ 可以排序（按 x, 然后按 y）
println!("{:?}", points);
```

**`Default` - 默认值**

```rust
#[derive(Default, Debug)]
struct Config {
    host: String,      // 默认 ""
    port: u32,         // 默认 0
    debug: bool,       // 默认 false
}

let config = Config::default();
println!("{:?}", config);  // Config { host: "", port: 0, debug: false }

// 部分字段使用默认值
let config = Config {
    port: 8080,
    ..Default::default()  // 其他字段使用默认值
};
```

手动指定默认值：

```rust
#[derive(Debug)]
struct Config {
    host: String,
    port: u32,
}

impl Default for Config {
    fn default() -> Self {
        Config {
            host: String::from("localhost"),
            port: 8080,
        }
    }
}
```

#### 4.5.3 Serde：序列化和反序列化

**需要依赖**：

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

**使用**：

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    name: String,
    age: u32,
}

fn main() {
    let user = User {
        name: String::from("Alice"),
        age: 30,
    };

    // 序列化为 JSON
    let json = serde_json::to_string(&user).unwrap();
    println!("{}", json);  // {"name":"Alice","age":30}

    // 反序列化
    let user2: User = serde_json::from_str(&json).unwrap();
    println!("{:?}", user2);
}
```

**自定义序列化**：

```rust
#[derive(Serialize, Deserialize)]
struct User {
    #[serde(rename = "full_name")]  // JSON 中使用 "full_name"
    name: String,

    #[serde(skip_serializing_if = "Option::is_none")]  // None 时跳过
    email: Option<String>,
}
```

#### 4.5.4 推荐的 Derive 组合

```rust
// 通用数据结构（推荐）
#[derive(Debug, Clone, PartialEq, Eq)]
struct User {
    name: String,
    age: u32,
}

// 简单值类型
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
struct Point {
    x: i32,
    y: i32,
}

// 配置类型
#[derive(Debug, Clone, Default)]
struct Config {
    host: String,
    port: u32,
}

// API 数据类型（lumenium 项目中常见）
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
struct Page {
    id: String,
    title: String,
    content: String,
}
```

#### 4.5.5 Derive 的工作原理

编译时代码生成：

```rust
#[derive(Debug, Clone)]
struct Point {
    x: i32,
    y: i32,
}

// 编译器展开成（简化）：
impl std::fmt::Debug for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        f.debug_struct("Point")
            .field("x", &self.x)
            .field("y", &self.y)
            .finish()
    }
}

impl Clone for Point {
    fn clone(&self) -> Self {
        Point {
            x: self.x.clone(),
            y: self.y.clone(),
        }
    }
}
```

**查看生成的代码**：

```bash
cargo install cargo-expand
cargo expand
```

#### 4.5.6 何时使用 Derive vs 手动实现

**✅ 使用 Derive（推荐）**：

```rust
// 简单结构体，标准行为
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}
```

**⚠️ 手动实现（特殊需求）**：

```rust
// 自定义比较逻辑
struct User {
    id: u32,
    name: String,
}

// 只比较 id，忽略 name
impl PartialEq for User {
    fn eq(&self, other: &Self) -> bool {
        self.id == other.id
    }
}

// 自定义克隆行为
impl Clone for User {
    fn clone(&self) -> Self {
        User {
            id: self.id,
            name: format!("{} (copy)", self.name),
        }
    }
}
```

#### 4.5.7 常见错误和解决方案

**错误1：字段没有实现所需 trait**

```rust
struct MyType {
    value: SomeType,  // SomeType 没有实现 Clone
}

#[derive(Clone)]  // ❌ 编译错误
struct MyStruct {
    field: MyType,
}
```

**解决方案**：为 `MyType` 也添加 `#[derive(Clone)]`

**错误2：Copy 和非 Copy 类型混用**

```rust
#[derive(Copy, Clone)]  // ❌ 错误
struct BadStruct {
    id: i32,      // ✅ Copy
    name: String, // ❌ 不是 Copy
}
```

**解决方案**：去掉 `Copy`，只用 `Clone`

#### 4.5.8 lumenium 项目中的实际例子

```rust
// lumenium-core/src/models/page.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Page {
    pub id: PageId,
    pub title: String,
    pub collections: Vec<CollectionId>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub blocks: Vec<Block>,
}
```

**为什么这样组合**：
- `Debug`：调试和日志
- `Clone`：需要复制 Page 对象
- `PartialEq, Eq`：比较两个 Page 是否相等（测试中常用）

#### 4.5.9 总结表

| Trait | 作用 | 何时使用 | 示例 |
|-------|------|---------|------|
| `Debug` | 调试输出 | 几乎总是 | `println!("{:?}", x)` |
| `Clone` | 深拷贝 | 需要复制 | `let y = x.clone()` |
| `Copy` | 自动复制 | 简单类型 | `let y = x` |
| `PartialEq` | 相等比较 | 需要 `==` | `if x == y` |
| `Eq` | 完全相等 | 数学相等 | 用于 HashMap key |
| `PartialOrd` | 比较 | 需要 `<` | `if x < y` |
| `Ord` | 全序 | 需要排序 | `vec.sort()` |
| `Default` | 默认值 | 构造默认实例 | `Config::default()` |
| `Serialize` | 序列化 | JSON/API | `serde_json::to_string(&x)` |
| `Deserialize` | 反序列化 | JSON/API | `serde_json::from_str(s)` |

**核心要点**：
1. ✅ Derive 自动生成代码，避免重复劳动
2. ✅ 编译时生成，零运行时开销
3. ✅ 大多数情况使用 derive，特殊需求才手动实现
4. ✅ 组合使用多个 derive 获得完整功能

---

## Day 7+: Macro 系统

### 7.1 什么是 Macro？

**Macro（宏）** 是在**编译时**执行的代码生成工具。它在编译阶段展开成实际的 Rust 代码。

**对比 TypeScript**:

TypeScript 没有真正的宏，但有类似概念：

```typescript
// 泛型（编译时多态，但不是代码生成）
function identity<T>(x: T): T {
  return x;
}

// 模板字符串（运行时拼接）
const name = "Alice";
console.log(`Hello, ${name}!`);  // 运行时执行
```

**Rust Macro** 更强大：

```rust
// 编译时代码生成
println!("Hello, {}!", name);  // 编译时展开成多行代码

// vec! macro
let v = vec![1, 2, 3];
// 展开成：
let v = {
    let mut temp = Vec::new();
    temp.push(1);
    temp.push(2);
    temp.push(3);
    temp
};
```

### 7.2 为什么 `println!` 是 Macro？

#### 原因1：可变参数（Variadic Arguments）

Rust 的普通函数**不支持可变数量的参数**，但 `println!` 需要接受任意数量的参数：

```rust
println!("Hello");                    // 0 个参数
println!("Hello, {}!", name);         // 1 个参数
println!("{} + {} = {}", 1, 2, 3);   // 3 个参数
```

**如果是普通函数，你需要写无数个重载**：

```rust
// ❌ Rust 不允许这样
fn println(format: &str);
fn println(format: &str, arg1: ???);
fn println(format: &str, arg1: ???, arg2: ???);
// ...
```

**对比 C 语言的 printf**（使用 unsafe 的可变参数）：

```c
// C 语言使用 va_list，不是类型安全的
printf("%s %d", "hello", 42);
printf("%s %d", 42, "hello");  // ⚠️ 编译通过，运行时崩溃！
```

**Rust macro 是类型安全的**：

```rust
println!("{} {}", "hello", 42);   // ✅
println!("{} {}", 42, "hello");   // ✅ 类型安全
```

#### 原因2：编译时格式化字符串检查

`println!` 在**编译时**检查格式化字符串：

```rust
let x = 42;

println!("{} {}", x);        // ❌ 编译错误：参数不足
println!("{}", x, x);        // ❌ 编译错误：参数过多
println!("{:x}", "hello");   // ❌ 编译错误：字符串不能用十六进制格式化

println!("{}", x);           // ✅ 正确
```

#### 原因3：支持不同类型的参数

```rust
println!("{} {} {} {}",
    42,              // i32
    "hello",         // &str
    3.14,            // f64
    true             // bool
);
```

每个参数类型都不同！普通函数做不到这一点（Rust 不支持函数重载）。

### 7.3 声明宏（Declarative Macros）- `macro_rules!`

最常见的 macro 类型，通过模式匹配展开代码。

**简单例子**：

```rust
// 定义 macro
macro_rules! say_hello {
    () => {
        println!("Hello, world!");
    };
}

// 使用
say_hello!();  // 展开成 println!("Hello, world!");
```

**vec! macro 的简化实现**：

```rust
macro_rules! vec {
    // 匹配 vec![1, 2, 3] 这样的调用
    ( $( $x:expr ),* ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

// 使用
let v = vec![1, 2, 3, 4];

// 展开成：
let v = {
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec.push(4);
    temp_vec
};
```

**实用例子：创建 HashMap**

```rust
macro_rules! map {
    ( $( $key:expr => $value:expr ),* ) => {
        {
            let mut m = std::collections::HashMap::new();
            $(
                m.insert($key, $value);
            )*
            m
        }
    };
}

// 使用
let scores = map! {
    "Alice" => 100,
    "Bob" => 85,
    "Charlie" => 92
};

// 对比不用 macro
let mut scores = HashMap::new();
scores.insert("Alice", 100);
scores.insert("Bob", 85);
scores.insert("Charlie", 92);
```

**lumenium 项目中可能用到的例子**：

```rust
// 批量创建测试数据
macro_rules! test_page {
    ($id:expr, $title:expr) => {
        Page {
            id: $id.parse().unwrap(),
            title: $title.to_string(),
            collections: vec![],
            created_at: Utc::now(),
            updated_at: Utc::now(),
            blocks: vec![],
        }
    };
}

// 使用
let page1 = test_page!("550e8400-e29b-41d4-a716-446655440000", "Test Page 1");
let page2 = test_page!("550e8400-e29b-41d4-a716-446655440001", "Test Page 2");
```

### 7.4 过程宏（Procedural Macros）

更强大，可以操作 Rust 的抽象语法树（AST）。

**常见的 derive macros**：

```rust
#[derive(Debug, Clone, PartialEq)]
pub struct Page {
    pub id: PageId,
    pub title: String,
}

// #[derive(Debug)] 展开成：
impl std::fmt::Debug for Page {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        f.debug_struct("Page")
            .field("id", &self.id)
            .field("title", &self.title)
            .finish()
    }
}

// #[derive(Clone)] 展开成：
impl Clone for Page {
    fn clone(&self) -> Self {
        Page {
            id: self.id.clone(),
            title: self.title.clone(),
        }
    }
}
```

**serde 的强大之处**：

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
pub struct User {
    pub name: String,
    pub age: u32,
}

// 自动生成 JSON 序列化/反序列化代码！
let user = User { name: "Alice".to_string(), age: 30 };
let json = serde_json::to_string(&user).unwrap();
// {"name":"Alice","age":30}
```

### 7.5 常用内置 Macro

#### `println!` 和 `print!`

```rust
println!("Hello");                      // 带换行
print!("Hello");                        // 不带换行

// 格式化
println!("{}", 42);                     // Display trait
println!("{:?}", vec![1, 2, 3]);       // Debug trait
println!("{:#?}", complex_struct);     // Pretty Debug

// 命名参数
println!("{name} is {age} years old", name = "Alice", age = 30);

// 位置参数
println!("{0} {1} {0}", "A", "B");     // A B A
```

#### `format!` - 创建 String

```rust
let s = format!("Hello, {}!", "world");
// 等同于
let s = String::from("Hello, world!");

// 实用场景
let error_msg = format!(
    "Failed to load page {}: {}",
    page_id,
    error
);
```

#### `vec!` - 创建 Vec

```rust
let v = vec![1, 2, 3];

// 重复元素
let v = vec![0; 5];  // [0, 0, 0, 0, 0]
```

#### `panic!` - 程序崩溃

```rust
panic!("Something went wrong!");
panic!("Error: {}", error_message);

// 常见用法
match some_option {
    Some(value) => value,
    None => panic!("Expected a value!"),
}
```

#### `assert!` 系列 - 断言

```rust
assert!(x > 0);
assert_eq!(actual, expected);
assert_ne!(a, b);

// 自定义错误信息
assert!(x > 0, "x must be positive, got {}", x);
```

#### `dbg!` - 调试打印

```rust
let x = 5;
let y = dbg!(x * 2);  // 打印：[src/main.rs:2] x * 2 = 10
// y = 10

// 链式调用中使用
let result = some_value
    .map(|x| dbg!(x * 2))
    .filter(|x| dbg!(x > &10))
    .collect();
```

#### `todo!` 和 `unimplemented!`

```rust
fn future_feature() -> Result<Data> {
    todo!("Implement this later")
}

fn deprecated_api() -> Result<Data> {
    unimplemented!("This API is not implemented")
}
```

#### `matches!` - 模式匹配检查

```rust
let value = Some(42);

// 不用 macro
let is_some = match value {
    Some(_) => true,
    None => false,
};

// 用 macro（更简洁）
let is_some = matches!(value, Some(_));

// 复杂模式
let is_large = matches!(value, Some(x) if x > 100);
```

### 7.6 实战：为 lumenium 创建有用的 Macro

#### Macro 1: 简化测试 UUID 创建

```rust
macro_rules! uuid {
    ($s:expr) => {
        uuid::Uuid::parse_str($s).unwrap()
    };
}

// 使用
#[test]
fn test_page() {
    let page_id = uuid!("550e8400-e29b-41d4-a716-446655440000");
    let collection_id = uuid!("550e8400-e29b-41d4-a716-446655440001");
}
```

#### Macro 2: 批量创建测试 Blocks

```rust
macro_rules! blocks {
    ( $( ($id:expr, $content:expr) ),* ) => {
        vec![
            $(
                Block {
                    id: $id.parse().unwrap(),
                    kind: BlockKind::Note,
                    collections: vec![],
                    properties: HashMap::new(),
                    content: $content.to_string(),
                },
            )*
        ]
    };
}

// 使用
let blocks = blocks![
    ("id-1", "First block"),
    ("id-2", "Second block"),
    ("id-3", "Third block")
];
```

#### Macro 3: 简化错误返回

```rust
macro_rules! bail {
    ($msg:expr) => {
        return Err(anyhow::anyhow!($msg))
    };
    ($fmt:expr, $($arg:tt)*) => {
        return Err(anyhow::anyhow!($fmt, $($arg)*))
    };
}

// 使用
fn process_page(id: &str) -> Result<Page> {
    if id.is_empty() {
        bail!("Page ID cannot be empty");
    }

    if id.len() != 36 {
        bail!("Invalid UUID length: expected 36, got {}", id.len());
    }

    // ...
}
```

### 7.7 Macro 最佳实践

#### ✅ 适合使用 Macro 的场景

1. **消除重复代码**
   ```rust
   // 为多个类型实现相同的 trait
   macro_rules! impl_from_str {
       ($($t:ty),*) => {
           $(
               impl FromStr for $t {
                   // ...
               }
           )*
       }
   }
   ```

2. **DSL（领域特定语言）**
   ```rust
   // SQL 查询 DSL
   sql! {
       SELECT * FROM pages WHERE id = $id
   }
   ```

3. **编译时计算**
   ```rust
   // 生成常量数组
   const_array! {
       PRIMES = [2, 3, 5, 7, 11, 13]
   }
   ```

#### ❌ 不适合使用 Macro 的场景

1. **普通函数就能搞定的**
   ```rust
   // ❌ 不要这样
   macro_rules! add {
       ($a:expr, $b:expr) => { $a + $b };
   }

   // ✅ 用函数
   fn add(a: i32, b: i32) -> i32 {
       a + b
   }
   ```

2. **复杂逻辑**
   - Macro 难以调试
   - 错误信息不清晰
   - 优先考虑函数或 trait

### 7.8 调试 Macro

#### 查看 Macro 展开结果

```bash
# 使用 cargo-expand（需要先安装）
cargo install cargo-expand

# 查看展开后的代码
cargo expand

# 查看特定模块
cargo expand module_name
```

#### 例子

```rust
let v = vec![1, 2, 3];

// cargo expand 后看到：
let v = {
    let mut temp_vec = <[_]>::into_vec(box [1, 2, 3]);
    temp_vec
};
```

### 7.9 总结

#### 为什么 `println!` 是 Macro？

1. **可变参数** - Rust 函数不支持
2. **编译时检查** - 格式化字符串在编译时验证
3. **类型多态** - 接受任意实现 `Display` 的类型
4. **零成本抽象** - 编译时展开，无运行时开销

#### Macro vs 函数

| 特性 | Macro | 函数 |
|------|-------|------|
| 执行时间 | 编译时 | 运行时 |
| 参数数量 | 任意 | 固定 |
| 参数类型 | 任意 | 固定（需泛型） |
| 类型检查 | 展开后检查 | 定义时检查 |
| 调试难度 | 困难 | 简单 |
| 错误信息 | 复杂 | 清晰 |

#### 学习建议

1. **先学会使用**现有的 macro（`println!`, `vec!`, `assert!` 等）
2. **理解原理**（编译时代码生成）
3. **阅读简单的** `macro_rules!` 实现
4. **谨慎编写**自己的 macro（优先用函数）
5. 需要时**学习过程宏**（Procedural Macros）

---

## Day 7+: 属性系统（Attributes）

### 7.10 什么是属性？

`#[...]` 是 Rust 的**属性（Attribute）**语法，用于给代码元素添加**元数据（metadata）**或**指令（directives）**。

**这不是语法糖**，而是 Rust 核心的元编程机制。

#### 7.10.1 属性 vs TypeScript 装饰器

**TypeScript 装饰器**（运行时元编程）：

```typescript
function Component(target: any) {
    // 运行时执行
}

@Component
class MyComponent {
    @Input() name: string;
}
```

**Rust 属性**（编译时元编程）：

```rust
#[derive(Debug)]
#[allow(dead_code)]
struct MyStruct {
    name: String,
}
```

**关键区别**：

| 特性 | TypeScript 装饰器 | Rust 属性 |
|------|------------------|-----------|
| 执行时间 | 运行时 | 编译时 |
| 性能开销 | 有 | 无（零成本抽象） |
| 类型安全 | 弱 | 强 |
| 用途 | 依赖注入、元数据 | 编译控制、代码生成 |

#### 7.10.2 两种属性形式

**外部属性 `#[...]`** - 作用于其后的项：

```rust
#[derive(Debug)]
struct Point {
    x: i32,
    y: i32,
}
```

**内部属性 `#![...]`** - 作用于包含它的项：

```rust
// 作用于整个模块
#![allow(unused_variables)]

fn main() {
    let x = 5;  // ✅ 不会警告未使用
}
```

### 7.11 条件编译 - `#[cfg(...)]`

条件编译允许根据编译环境包含或排除代码。

#### 7.11.1 平台特定代码

```rust
// 仅在 Windows 编译
#[cfg(target_os = "windows")]
fn get_home_dir() -> String {
    std::env::var("USERPROFILE").unwrap()
}

// 仅在 Unix-like 系统编译
#[cfg(target_os = "linux")]
fn get_home_dir() -> String {
    std::env::var("HOME").unwrap()
}

#[cfg(target_os = "macos")]
fn get_home_dir() -> String {
    std::env::var("HOME").unwrap()
}

// 简化：Unix 家族
#[cfg(target_family = "unix")]
fn get_home_dir() -> String {
    std::env::var("HOME").unwrap()
}
```

**常见平台条件**：

```rust
#[cfg(target_os = "windows")]     // Windows
#[cfg(target_os = "linux")]       // Linux
#[cfg(target_os = "macos")]       // macOS
#[cfg(target_arch = "x86_64")]    // 64位 x86
#[cfg(target_arch = "aarch64")]   // ARM64
#[cfg(target_family = "unix")]    // Unix 家族
#[cfg(target_pointer_width = "64")] // 64位指针
```

#### 7.11.2 Feature 条件

```rust
// Cargo.toml
[features]
default = []
serde_support = ["serde", "serde_json"]
async_support = ["tokio"]
```

```rust
// 仅在启用 serde_support feature 时编译
#[cfg(feature = "serde_support")]
use serde::{Serialize, Deserialize};

#[cfg_attr(feature = "serde_support", derive(Serialize, Deserialize))]
pub struct Page {
    pub id: String,
    pub title: String,
}

// 多个条件
#[cfg(all(feature = "serde_support", target_os = "linux"))]
fn serialization_on_linux() {
    // 仅在 Linux 且启用 serde 时编译
}

// 任一条件
#[cfg(any(target_os = "windows", target_os = "macos"))]
fn desktop_only() {
    // Windows 或 macOS
}

// 否定条件
#[cfg(not(target_os = "windows"))]
fn non_windows() {
    // 非 Windows
}
```

#### 7.11.3 测试和调试

```rust
// 仅在测试时编译
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_something() {
        assert_eq!(2 + 2, 4);
    }
}

// 仅在 debug 模式
#[cfg(debug_assertions)]
fn debug_only() {
    println!("Debug mode enabled");
}

// 仅在 release 模式
#[cfg(not(debug_assertions))]
fn release_only() {
    // 生产环境优化
}
```

**实际应用**：

```rust
pub struct Logger {
    #[cfg(debug_assertions)]
    verbose: bool,
}

impl Logger {
    pub fn log(&self, message: &str) {
        #[cfg(debug_assertions)]
        {
            if self.verbose {
                println!("[VERBOSE] {}", message);
            }
        }

        #[cfg(not(debug_assertions))]
        {
            // Release 模式下不输出
        }
    }
}
```

### 7.12 Lint 控制

控制编译器的警告和错误。

#### 7.12.1 允许警告 - `#[allow(...)]`

```rust
// 允许未使用的代码
#[allow(dead_code)]
fn unused_function() {
    println!("Never called");
}

// 允许未使用的变量
#[allow(unused_variables)]
fn example() {
    let x = 5;
    let y = 10;
    // 只使用 x
    println!("{}", x);
}

// 允许未使用的导入
#[allow(unused_imports)]
use std::collections::HashMap;

// 允许多个 lint
#[allow(dead_code, unused_variables)]
fn multiple_allows() {
    let x = 5;
}

// 模块级别
#[allow(clippy::all)]
mod legacy_code {
    // 忽略所有 clippy 警告
}
```

#### 7.12.2 警告 - `#[warn(...)]`

```rust
// 警告缺失文档
#[warn(missing_docs)]
pub mod api {
    // pub fn undocumented() {}  // ⚠️ 警告

    /// This is documented
    pub fn documented() {}
}

// 警告不安全代码
#[warn(unsafe_code)]
mod careful {
    // unsafe { ... }  // ⚠️ 警告
}
```

#### 7.12.3 禁止 - `#[deny(...)]`

```rust
// 禁止不安全代码
#[deny(unsafe_code)]
mod safe_module {
    // unsafe { ... }  // ❌ 编译错误
}

// 禁止未使用的导入
#[deny(unused_imports)]
fn strict() {
    // use std::collections::HashMap;  // ❌ 编译错误（如果未使用）
}
```

#### 7.12.4 常见 Lint

```rust
// 代码质量
#[allow(dead_code)]           // 死代码
#[allow(unused_variables)]    // 未使用变量
#[allow(unused_imports)]      // 未使用导入
#[allow(unused_mut)]          // 不必要的 mut

// Clippy
#[allow(clippy::all)]                    // 所有 clippy
#[allow(clippy::needless_return)]        // 不必要的 return
#[allow(clippy::redundant_field_names)]  // 冗余字段名

// 文档
#[warn(missing_docs)]         // 缺失文档
#[warn(missing_debug_implementations)]  // 缺失 Debug

// 安全
#[deny(unsafe_code)]          // 禁止 unsafe
```

### 7.13 测试属性

#### 7.13.1 基础测试

```rust
#[test]
fn test_addition() {
    assert_eq!(2 + 2, 4);
}

#[test]
fn test_subtraction() {
    assert_eq!(5 - 3, 2);
}
```

#### 7.13.2 预期 Panic

```rust
#[test]
#[should_panic]
fn test_panic() {
    panic!("Expected panic");
}

#[test]
#[should_panic(expected = "division by zero")]
fn test_specific_panic() {
    let _ = 1 / 0;
}
```

#### 7.13.3 忽略测试

```rust
#[test]
#[ignore]
fn expensive_test() {
    // 默认不运行，需要 cargo test -- --ignored
    std::thread::sleep(std::time::Duration::from_secs(10));
}

#[test]
#[ignore = "not yet implemented"]
fn todo_test() {
    // 带说明的忽略
}
```

#### 7.13.4 测试模块

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_public_api() {
        let result = public_function();
        assert!(result.is_ok());
    }

    #[test]
    #[should_panic]
    fn test_error_case() {
        error_function().unwrap();
    }
}
```

### 7.14 文档属性

#### 7.14.1 文档注释

```rust
/// 这是一个函数
///
/// # Examples
///
/// ```
/// let result = add(2, 2);
/// assert_eq!(result, 4);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

// 等价于：
#[doc = "这是一个函数"]
#[doc = ""]
#[doc = "# Examples"]
#[doc = ""]
#[doc = "```"]
#[doc = "let result = add(2, 2);"]
#[doc = "assert_eq!(result, 4);"]
#[doc = "```"]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

#### 7.14.2 隐藏文档项

```rust
/// Public API
pub mod public {
    /// Visible in docs
    pub fn visible() {}

    #[doc(hidden)]
    pub fn internal_use_only() {
        // 在文档中隐藏，但仍是 public
    }
}
```

#### 7.14.3 文档别名

```rust
#[doc(alias = "remove")]
pub fn delete(id: u32) {
    // 可以通过搜索 "remove" 找到这个函数
}
```

### 7.15 性能优化属性

#### 7.15.1 内联控制

```rust
// 提示编译器内联
#[inline]
fn small_function(x: i32) -> i32 {
    x + 1
}

// 强制内联
#[inline(always)]
fn always_inline() -> i32 {
    42
}

// 禁止内联
#[inline(never)]
fn never_inline() {
    // 保持函数调用，方便调试
}
```

#### 7.15.2 冷热路径

```rust
// 标记为冷路径（不常执行）
#[cold]
fn error_handler() {
    eprintln!("Error occurred");
}

// 实际应用
fn process(value: i32) -> Result<i32, String> {
    if value > 0 {
        Ok(value * 2)  // 热路径
    } else {
        handle_error()  // 冷路径
    }
}

#[cold]
fn handle_error() -> Result<i32, String> {
    Err("Invalid value".to_string())
}
```

### 7.16 内存布局属性

#### 7.16.1 C 兼容布局

```rust
// C 兼容
#[repr(C)]
struct Point {
    x: f64,
    y: f64,
}

// 可以安全地传递给 C 代码
extern "C" {
    fn c_function(point: Point);
}
```

#### 7.16.2 枚举表示

```rust
// 指定枚举的底层类型
#[repr(u8)]
enum Color {
    Red = 1,
    Green = 2,
    Blue = 3,
}

// 节省内存
assert_eq!(std::mem::size_of::<Color>(), 1);
```

#### 7.16.3 透明包装

```rust
// 透明包装（零成本抽象）
#[repr(transparent)]
struct Wrapper(u32);

// Wrapper 和 u32 有相同的内存布局
```

### 7.17 过程宏属性

这些是第三方库提供的自定义属性。

#### 7.17.1 Serde 属性

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct User {
    // 重命名字段
    #[serde(rename = "full_name")]
    name: String,

    // 跳过序列化（如果为 None）
    #[serde(skip_serializing_if = "Option::is_none")]
    email: Option<String>,

    // 默认值
    #[serde(default)]
    active: bool,

    // 展平嵌套结构
    #[serde(flatten)]
    metadata: HashMap<String, String>,

    // 完全跳过
    #[serde(skip)]
    internal_id: u64,
}
```

#### 7.17.2 Tokio 异步属性

```rust
// 异步 main 函数
#[tokio::main]
async fn main() {
    let result = async_operation().await;
    println!("Result: {}", result);
}

async fn async_operation() -> i32 {
    42
}

// 异步测试
#[tokio::test]
async fn test_async() {
    let result = async_operation().await;
    assert_eq!(result, 42);
}
```

#### 7.17.3 其他常见过程宏

```rust
// clap - CLI 参数解析
#[derive(clap::Parser)]
struct Args {
    #[arg(short, long)]
    verbose: bool,
}

// thiserror - 错误定义
#[derive(thiserror::Error, Debug)]
enum MyError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Invalid input: {0}")]
    Invalid(String),
}
```

### 7.18 lumenium 项目中的实际应用

#### 7.18.1 模型定义

```rust
// lumenium-core/src/models/page.rs
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Page {
    pub id: PageId,
    pub title: String,
    pub collections: Vec<CollectionId>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub blocks: Vec<Block>,
}
```

#### 7.18.2 测试

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_page_from_syntax_success() {
        let syntax = sample_page_syntax();
        let page = Page::from_syntax(syntax).unwrap();

        assert_eq!(page.id.to_string(), "550e8400-e29b-41d4-a716-446655440000");
        assert_eq!(page.title, "Test Page");
    }

    #[test]
    fn test_page_from_syntax_invalid_id() {
        let mut syntax = sample_page_syntax();
        syntax.frontmatter.id = "invalid-uuid".to_string();

        let result = Page::from_syntax(syntax);
        assert!(result.is_err());
    }
}
```

#### 7.18.3 条件编译

```rust
// 仅在启用 serde feature 时
#[cfg(feature = "serde")]
use serde::{Serialize, Deserialize};

#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct Config {
    pub workspace_path: PathBuf,
    pub database_url: String,
}
```

#### 7.18.4 文档

```rust
/// Represents a page in the knowledge base
///
/// # Examples
///
/// ```
/// use lumenium_core::Page;
///
/// let page = Page::new("My Page");
/// ```
#[derive(Debug)]
pub struct Page {
    // ...
}
```

### 7.19 属性组合使用

多个属性可以同时使用：

```rust
#[derive(Debug, Clone, PartialEq)]
#[cfg(feature = "experimental")]
#[allow(dead_code)]
#[deprecated(since = "0.2.0", note = "use NewStruct instead")]
pub struct OldStruct {
    #[doc(hidden)]
    #[serde(skip)]
    internal_id: u64,

    #[serde(rename = "public_data")]
    pub data: String,
}
```

### 7.20 自定义属性（高级）

你可以定义自己的过程宏属性：

```rust
// 定义（在独立的 proc-macro crate 中）
use proc_macro::TokenStream;

#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
    // 解析 attr 和 item
    // 生成新的代码
    // 返回 TokenStream
}

// 使用
#[route(GET, "/users")]
fn get_users() -> String {
    "User list".to_string()
}

// 展开成：
fn get_users() -> String {
    "User list".to_string()
}

fn __route_get_users() {
    register_route("GET", "/users", get_users);
}
```

### 7.21 属性总结表

| 类别 | 属性 | 作用 | 示例 |
|------|------|------|------|
| 代码生成 | `#[derive(...)]` | 自动实现 trait | `#[derive(Debug)]` |
| 条件编译 | `#[cfg(...)]` | 条件包含代码 | `#[cfg(test)]` |
| | `#[cfg_attr(...)]` | 条件属性 | `#[cfg_attr(test, derive(Debug))]` |
| Lint | `#[allow(...)]` | 允许警告 | `#[allow(dead_code)]` |
| | `#[warn(...)]` | 警告 | `#[warn(missing_docs)]` |
| | `#[deny(...)]` | 错误 | `#[deny(unsafe_code)]` |
| 测试 | `#[test]` | 测试函数 | `#[test]` |
| | `#[should_panic]` | 预期 panic | `#[should_panic]` |
| | `#[ignore]` | 忽略测试 | `#[ignore]` |
| 文档 | `#[doc = "..."]` | 文档 | `///` 等价 |
| | `#[doc(hidden)]` | 隐藏项 | `#[doc(hidden)]` |
| 优化 | `#[inline]` | 内联 | `#[inline(always)]` |
| | `#[cold]` | 冷路径 | `#[cold]` |
| 内存 | `#[repr(...)]` | 内存布局 | `#[repr(C)]` |
| 弃用 | `#[deprecated]` | 标记弃用 | `#[deprecated(since = "1.0")]` |
| FFI | `#[no_mangle]` | 禁止名称改编 | `#[no_mangle]` |
| 宏 | `#[macro_export]` | 导出宏 | `#[macro_export]` |

### 7.22 核心要点

1. ✅ 属性是**编译时**元编程机制
2. ✅ 零运行时开销（编译时处理）
3. ✅ 用于控制编译、生成代码、添加元数据
4. ✅ 可以**组合使用**多个属性
5. ✅ 分为**内置属性**和**过程宏属性**
6. ✅ 与 TypeScript 装饰器不同（编译时 vs 运行时）

### 7.23 最佳实践

**推荐**：

```rust
// ✅ 清晰的条件编译
#[cfg(test)]
mod tests {
    #[test]
    fn test_something() {
        // ...
    }
}

// ✅ 合理的 lint 控制
#[allow(dead_code)]  // 有明确理由
fn helper_function() {
    // ...
}

// ✅ 完整的文档
/// Does something important
///
/// # Examples
/// ```
/// // example code
/// ```
pub fn important_function() {
    // ...
}
```

**避免**：

```rust
// ❌ 过度使用 allow
#[allow(warnings)]  // 太宽泛
fn bad_code() {
    // ...
}

// ❌ 不必要的属性
#[inline(always)]  // 让编译器决定
fn simple_getter(&self) -> i32 {
    self.value
}
```

---

## Day 8-10: lumenium 项目代码阅读

### 5.1 项目结构理解

```
lumenium/
├── crates/
│   ├── lumenium-syntax/    # 纯语法解析
│   ├── lumenium-core/      # 核心业务逻辑
│   ├── lumenium-cli/       # 命令行工具
│   └── lumenium-ui/        # GUI（使用 gpui）
```

### 5.2 阅读清单

**第 8 天：syntax 层**

1. 阅读 `lumenium-syntax/src/lib.rs`
2. 阅读 `lumenium-syntax/src/page.rs`
3. 理解 YAML frontmatter 解析

**第 9 天：core 层**

1. 阅读 `lumenium-core/src/models/` 下的所有文件
   - `page.rs` - Page 领域模型
   - `block.rs` - Block 领域模型
   - `collection.rs` - Collection 领域模型
2. 理解领域模型之间的关系

**第 10 天：命令系统**

1. 阅读 `lumenium-core/src/commands/` 下的文件
2. 理解命令模式的实现
3. 看测试用例理解用法

### 5.3 关键模式识别

**模式1：From/Into trait**

在 lumenium 中常见：

```rust
// lumenium-core/src/models/page.rs
impl Page {
    pub fn from_syntax(syntax: PageSyntax) -> Result<Self> {
        Ok(Self {
            id: syntax.frontmatter.id.parse()?,
            title: syntax.frontmatter.title,
            // ...
        })
    }

    pub fn to_syntax(&self) -> PageSyntax {
        PageSyntax {
            frontmatter: FrontmatterSyntax {
                id: self.id.to_string(),
                title: self.title.clone(),
                // ...
            },
            // ...
        }
    }
}
```

**模式2：Result 链式调用**

```rust
let collections: Result<Vec<CollectionId>> = syntax
    .frontmatter
    .collections
    .iter()
    .map(|s| s.parse())
    .collect();
```

**模式3：derive 宏**

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Page {
    // ...
}
```

常见 derive traits:
- `Debug` - 支持 `{:?}` 格式化
- `Clone` - 支持 `.clone()`
- `PartialEq, Eq` - 支持 `==` 比较
- `Default` - 提供默认值
- `Serialize, Deserialize` - serde 序列化

---

## Day 11-14: 实战练习

### 6.1 练习1：添加辅助方法（简单）

为 `Page` 添加一些实用方法：

```rust
impl Page {
    /// 检查 page 是否为空（没有 blocks）
    pub fn is_empty(&self) -> bool {
        self.blocks.is_empty()
    }

    /// 获取第一个 block
    pub fn first_block(&self) -> Option<&Block> {
        self.blocks.first()
    }

    /// 获取 block 数量
    pub fn block_count(&self) -> usize {
        self.blocks.len()
    }

    /// 查找包含特定文本的 blocks
    pub fn find_blocks_containing(&self, text: &str) -> Vec<&Block> {
        self.blocks
            .iter()
            .filter(|b| b.content.contains(text))
            .collect()
    }
}

// 测试
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_is_empty() {
        let page = Page {
            blocks: vec![],
            // ... 其他字段
        };
        assert!(page.is_empty());
    }
}
```

### 6.2 练习2：实现 Iterator（中级）

为 Page 实现一个遍历所有 blocks 的迭代器：

```rust
pub struct BlockIter<'a> {
    blocks: &'a [Block],
    index: usize,
}

impl<'a> Iterator for BlockIter<'a> {
    type Item = &'a Block;

    fn next(&mut self) -> Option<Self::Item> {
        if self.index < self.blocks.len() {
            let block = &self.blocks[self.index];
            self.index += 1;
            Some(block)
        } else {
            None
        }
    }
}

impl Page {
    pub fn iter_blocks(&self) -> BlockIter {
        BlockIter {
            blocks: &self.blocks,
            index: 0,
        }
    }
}

// 使用
for block in page.iter_blocks() {
    println!("{}", block.content);
}
```

### 6.3 练习3：错误处理（中级）

创建自定义错误类型：

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum PageError {
    #[error("Page not found: {0}")]
    NotFound(String),

    #[error("Invalid page format")]
    InvalidFormat,

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
}

pub type Result<T> = std::result::Result<T, PageError>;

// 使用
fn load_page(id: &str) -> Result<Page> {
    if id.is_empty() {
        return Err(PageError::InvalidFormat);
    }

    // ... 加载逻辑

    Ok(page)
}
```

### 6.4 练习4：实现一个完整功能（高级）

为 lumenium 添加一个"搜索功能"：

```rust
pub struct SearchQuery {
    pub text: String,
    pub case_sensitive: bool,
}

pub struct SearchResult {
    pub page_id: PageId,
    pub block_id: BlockId,
    pub matched_text: String,
}

impl Page {
    pub fn search(&self, query: &SearchQuery) -> Vec<SearchResult> {
        let mut results = Vec::new();

        for block in &self.blocks {
            let content = if query.case_sensitive {
                block.content.clone()
            } else {
                block.content.to_lowercase()
            };

            let search_text = if query.case_sensitive {
                query.text.clone()
            } else {
                query.text.to_lowercase()
            };

            if content.contains(&search_text) {
                results.push(SearchResult {
                    page_id: self.id,
                    block_id: block.id,
                    matched_text: block.content.clone(),
                });
            }
        }

        results
    }
}

// 测试
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_search_case_insensitive() {
        let page = create_sample_page();
        let query = SearchQuery {
            text: String::from("HELLO"),
            case_sensitive: false,
        };

        let results = page.search(&query);
        assert!(!results.is_empty());
    }
}
```

---

## 常用 Cargo 命令

```bash
# 创建新项目
cargo new my_project
cargo new --lib my_library

# 构建
cargo build              # debug 模式
cargo build --release    # release 模式（优化）

# 运行
cargo run
cargo run --bin my_binary

# 测试
cargo test               # 运行所有测试
cargo test test_name     # 运行特定测试
cargo test -- --nocapture  # 显示 println! 输出

# 检查（不生成二进制，速度快）
cargo check

# 格式化
cargo fmt

# Lint
cargo clippy

# 文档
cargo doc --open         # 生成并打开文档

# 更新依赖
cargo update

# 清理
cargo clean
```

---

## 常用库（Crates）

lumenium 项目使用的库：

```toml
[dependencies]
# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_yaml = "0.9"

# UUID
uuid = { version = "1.0", features = ["v4", "serde"] }

# 时间
chrono = { version = "0.4", features = ["serde"] }

# 数据库
rusqlite = { version = "0.31", features = ["bundled"] }

# 错误处理
thiserror = "1.0"
anyhow = "1.0"

# CLI
clap = { version = "4.0", features = ["derive"] }

# 测试
pretty_assertions = "1.0"
tempfile = "3.0"
```

---

## 学习资源

### 官方资源
- [The Rust Book](https://doc.rust-lang.org/book/) - 必读
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rustlings](https://github.com/rust-lang/rustlings) - 交互式练习
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)

### 进阶资源
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/) - Unsafe Rust
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
- [Async Book](https://rust-lang.github.io/async-book/)

### 练习项目建议
1. **命令行工具**: 实现一个简单的 grep/find 替代品
2. **REST API**: 使用 actix-web 或 axum
3. **解析器**: 实现一个简单的 JSON/Markdown 解析器
4. **贡献 lumenium**: 从小 feature 开始

---

## 常见问题

### Q1: 何时使用 `&str` vs `String`？

**规则**:
- 函数参数: 优先使用 `&str`（更灵活）
- 返回值: 如果是从参数借用，用 `&str`；如果新创建，用 `String`
- 结构体字段: 优先用 `String`（避免 lifetime 复杂度）

```rust
// ✅ 好的模式
fn process(input: &str) -> String {
    input.to_uppercase()
}

// ❌ 不够灵活
fn process(input: String) -> String {
    input.to_uppercase()
}
```

### Q2: 何时使用 `unwrap()` vs `?` vs `match`？

**规则**:
- `unwrap()`: 仅在你确定不会 panic 时，或在测试中
- `?`: 在函数中传播错误
- `match`: 需要精细错误处理时

```rust
// 测试中
#[test]
fn test() {
    let value = some_result.unwrap();  // ✅
}

// 函数中
fn load() -> Result<Data> {
    let data = read_file()?;  // ✅ 传播错误
    Ok(data)
}

// 精细处理
match read_file() {
    Ok(data) => process(data),
    Err(e) => {
        log::error!("Failed: {}", e);
        return default_value();
    }
}
```

### Q3: Vec vs Slice vs Array？

```rust
// Array: 固定大小，栈分配
let arr: [i32; 5] = [1, 2, 3, 4, 5];

// Vec: 动态大小，堆分配
let vec: Vec<i32> = vec![1, 2, 3, 4, 5];

// Slice: 数组或 Vec 的引用
let slice: &[i32] = &arr;
let slice: &[i32] = &vec;

// 函数参数优先使用 slice（最灵活）
fn sum(numbers: &[i32]) -> i32 {
    numbers.iter().sum()
}

sum(&arr);  // ✅
sum(&vec);  // ✅
```

### Q4: 何时使用 `clone()`？

**原则**: 尽量避免，除非：
1. 所有权语义不清晰时
2. 性能不是瓶颈
3. 代码简洁性更重要

```rust
// ❌ 不必要的 clone
fn process(s: String) -> String {
    s.clone()
}

// ✅ 直接返回
fn process(s: String) -> String {
    s
}

// ✅ 合理的 clone
#[derive(Clone)]
struct Config {
    settings: HashMap<String, String>,
}

// 将 config 传递给多个组件
let config = Config::default();
let service1 = Service::new(config.clone());
let service2 = Service::new(config.clone());
```

---

## 下一步

完成这个教程后，你应该能够：

1. ✅ 理解 Rust 的所有权系统
2. ✅ 编写安全的 Rust 代码
3. ✅ 阅读和理解 lumenium 项目代码
4. ✅ 实现简单的功能和修复 bug
5. ✅ 使用 Rust 的类型系统建模领域

**继续学习方向**:
- Async Rust (tokio, async-std)
- 宏系统 (macro_rules!, proc macros)
- Unsafe Rust
- 性能优化
- WebAssembly

**实战建议**:
1. 每天写一点 Rust 代码
2. 阅读优秀的 Rust 项目源码
3. 参与开源项目（从文档和小 PR 开始）
4. 在 lumenium 项目中实践

---

*教程创建时间: 2026-02-12*
*目标读者: TypeScript/React + 函数式编程背景*
*项目: lumenium knowledge management system*
