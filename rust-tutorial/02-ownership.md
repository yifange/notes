# 所有权、借用与生命周期

> 这是 Rust 最核心也最独特的概念。理解它需要时间，但一旦理解，你会发现它非常优雅。

## 目录

- [1. 为什么需要所有权](#1-为什么需要所有权)
- [2. 所有权规则](#2-所有权规则)
- [3. Move 语义](#3-move-语义)
- [4. 借用与引用](#4-借用与引用)
- [5. 可变借用](#5-可变借用)
- [6. 借用规则](#6-借用规则)
- [7. 切片（Slice）](#7-切片slice)
- [8. 生命周期（Lifetime）](#8-生命周期lifetime)
- [9. 生命周期省略规则](#9-生命周期省略规则)
- [10. 深入理解 mut](#10-深入理解-mut)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. 为什么需要所有权

### TypeScript 的内存管理

```typescript
function createUser() {
    const user = { name: "Alice" };  // 分配在堆上
    return user;  // 返回引用
}  // 函数结束，user 变量消失，但对象还在

const u = createUser();
console.log(u.name);  // ✅ GC 保证对象还在

// 随时都可能发生 GC，回收不再使用的内存
// 程序员不需要（也不能）手动管理内存
```

### C/C++ 的内存管理

```c
// C - 手动管理
char* str = malloc(100);
strcpy(str, "hello");
// ...使用 str
free(str);  // 必须手动释放
str = NULL; // 避免悬垂指针（但编译器不强制）

// 忘记 free？内存泄漏
// free 两次？程序崩溃
// free 后继续使用？未定义行为
```

### Rust 的解决方案：所有权

```rust
fn create_string() -> String {
    let s = String::from("hello");  // s 拥有这个 String
    s  // 所有权转移给调用者
}  // s 离开作用域，但所有权已转移，不会释放

fn main() {
    let s = create_string();
    println!("{}", s);  // ✅
}  // s 离开作用域，String 被释放
```

**Rust 的核心思想**：
- 每个值有且只有一个所有者
- 编译时跟踪所有权
- 所有者离开作用域时，值被释放
- **零运行时开销**，没有 GC

---

## 2. 所有权规则

### 三条核心规则

1. **每个值都有一个所有者（owner）**
2. **同一时间只能有一个所有者**
3. **当所有者离开作用域，值被释放（drop）**

```rust
{
    let s = String::from("hello");  // s 是所有者
    // 使用 s
}  // s 离开作用域，String::drop() 被调用，内存释放
```

### 作用域和 Drop

```rust
fn main() {
    let outer = String::from("outer");

    {
        let inner = String::from("inner");
        println!("{}", inner);  // ✅
    }  // inner 被 drop

    // println!("{}", inner);  // ❌ 编译错误：inner 已经不存在
    println!("{}", outer);  // ✅
}  // outer 被 drop
```

---

## 3. Move 语义

### 默认行为：Move

```rust
let s1 = String::from("hello");
let s2 = s1;  // 所有权从 s1 移动到 s2

// println!("{}", s1);  // ❌ 编译错误：value borrowed after move
println!("{}", s2);  // ✅
```

**内存布局理解**：

```
s1:                    s2:
┌──────────────┐       ┌──────────────┐
│ ptr ─────────┼───┐   │ ptr ─────────┼───┐
│ len: 5       │   │   │ len: 5       │   │
│ capacity: 5  │   │   │ capacity: 5  │   │
└──────────────┘   │   └──────────────┘   │
      (无效)       │         (有效)       │
                   │                      │
                   └───────┬──────────────┘
                           ▼
                    ┌─────────────┐
                    │ h│e│l│l│o  │  堆上数据
                    └─────────────┘
```

Move 后，`s1` 被标记为无效，只有 `s2` 指向堆数据。

### 对比 TypeScript

```typescript
const s1 = "hello";
const s2 = s1;  // 两个引用指向同一值
console.log(s1);  // ✅ 都能用
console.log(s2);  // ✅
```

TypeScript 的引用共享，Rust 的所有权转移 —— 这是根本区别。

### Copy trait：自动复制

简单的、栈上的类型实现了 `Copy` trait，赋值时自动复制：

```rust
let x = 5;
let y = x;  // 复制，不是 move
println!("{}", x);  // ✅ 两个都能用
println!("{}", y);  // ✅
```

**实现 `Copy` 的类型**：
- 所有整数类型（`i32`, `u64`, etc.）
- 布尔类型 `bool`
- 浮点类型（`f32`, `f64`）
- 字符类型 `char`
- 只包含 `Copy` 类型的元组 `(i32, i32)`
- 不可变引用 `&T`

**不能 `Copy` 的类型**：
- `String`
- `Vec<T>`
- `Box<T>`
- 任何拥有堆数据的类型

### Clone：显式深拷贝

```rust
let s1 = String::from("hello");
let s2 = s1.clone();  // 显式深拷贝

println!("{}", s1);  // ✅
println!("{}", s2);  // ✅ 两个独立的 String
```

---

## 4. 借用与引用

### 问题：如何在不转移所有权的情况下使用值？

```rust
fn calculate_length(s: String) -> usize {
    s.len()
}  // s 被 drop！

fn main() {
    let s = String::from("hello");
    let len = calculate_length(s);
    // println!("{}", s);  // ❌ s 已经 move 了
}
```

### 解决方案：借用

```rust
fn calculate_length(s: &String) -> usize {  // 借用
    s.len()
}  // s 是借用，不会 drop 原值

fn main() {
    let s = String::from("hello");
    let len = calculate_length(&s);  // 创建引用
    println!("{} has length {}", s, len);  // ✅ s 仍然有效
}
```

### 引用就像指针，但更安全

```rust
let s = String::from("hello");
let r = &s;  // r 是对 s 的引用

// 引用不拥有数据，只是借用
```

**内存布局**：

```
s:                     r:
┌──────────────┐       ┌─────┐
│ ptr ─────────┼───┐   │ ptr │────┐
│ len: 5       │   │   └─────┘    │
│ capacity: 5  │   │              │
└──────────────┘   │              │
       ↑           │              │
       └───────────┼──────────────┘
                   │
                   ▼
            ┌─────────────┐
            │ h│e│l│l│o  │
            └─────────────┘
```

---

## 5. 可变借用

### 不可变借用不能修改

```rust
fn change(s: &String) {
    // s.push_str(" world");  // ❌ 编译错误：cannot borrow as mutable
}
```

### 可变借用

```rust
fn change(s: &mut String) {  // 可变借用
    s.push_str(" world");  // ✅
}

fn main() {
    let mut s = String::from("hello");  // 必须是 mut
    change(&mut s);  // 传递可变引用
    println!("{}", s);  // "hello world"
}
```

---

## 6. 借用规则

### 两条核心规则

1. **同一时间，要么有一个可变引用，要么有任意多个不可变引用**
2. **引用必须总是有效的（不能悬垂）**

### 规则 1：防止数据竞争

```rust
let mut s = String::from("hello");

// ✅ 多个不可变引用
let r1 = &s;
let r2 = &s;
println!("{} {}", r1, r2);

// ❌ 不能同时有可变和不可变引用
// let r3 = &mut s;  // 编译错误

// ✅ 但是 r1, r2 不再使用后，可以创建可变引用
let r3 = &mut s;
r3.push_str(" world");

// ❌ 不能同时有两个可变引用
let mut s = String::from("hello");
let r1 = &mut s;
// let r2 = &mut s;  // 编译错误：cannot borrow as mutable more than once
```

### 规则 2：不能悬垂引用

```rust
fn dangle() -> &String {  // ❌ 编译错误
    let s = String::from("hello");
    &s  // 返回对局部变量的引用
}  // s 被 drop，引用悬垂！

// ✅ 正确做法：返回所有权
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // 所有权转移给调用者
}
```

### 非词法作用域生命周期（NLL）

Rust 的借用检查器很智能：

```rust
let mut s = String::from("hello");

let r1 = &s;
let r2 = &s;
println!("{} {}", r1, r2);
// r1, r2 的生命周期在这里结束（最后一次使用）

let r3 = &mut s;  // ✅ 可以了！
println!("{}", r3);
```

---

## 7. 切片（Slice）

### 字符串切片

```rust
let s = String::from("hello world");

let hello: &str = &s[0..5];   // "hello"
let world: &str = &s[6..11];  // "world"

// 语法糖
let hello = &s[..5];   // 从开头
let world = &s[6..];   // 到结尾
let whole = &s[..];    // 整个字符串
```

### 字符串字面量就是切片

```rust
let s: &str = "hello world";  // &'static str

// 字符串字面量存储在程序二进制中，是不可变的
```

### 更好的函数签名

```rust
// ❌ 只能接受 &String
fn first_word(s: &String) -> &str { ... }

// ✅ 可以接受 &String 和 &str
fn first_word(s: &str) -> &str {
    for (i, c) in s.chars().enumerate() {
        if c == ' ' {
            return &s[..i];
        }
    }
    s
}

// 使用
let s = String::from("hello world");
let word = first_word(&s);
let word = first_word("hello world");  // 也可以
```

### 数组切片

```rust
let arr = [1, 2, 3, 4, 5];
let slice: &[i32] = &arr[1..3];  // [2, 3]
```

---

## 8. 生命周期（Lifetime）

### 为什么需要生命周期

```rust
// ❌ 编译器不知道返回的引用应该活多久
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}

// 问题：返回的是 x 还是 y？
// 它们可能有不同的生命周期！
```

### 生命周期标注

```rust
// 'a 是生命周期参数
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

// 含义：返回值的生命周期是 x 和 y 中较短的那个
```

### 生命周期是约束，不是控制

```rust
fn main() {
    let string1 = String::from("long");
    let result;
    {
        let string2 = String::from("short");
        result = longest(&string1, &string2);
        // ❌ 编译错误：string2 的生命周期不够长
    }
    // println!("{}", result);  // result 可能引用已释放的 string2
}
```

### 结构体中的生命周期

```rust
// 结构体持有引用时，必须标注生命周期
struct Excerpt<'a> {
    part: &'a str,
}

impl<'a> Excerpt<'a> {
    fn new(text: &'a str) -> Self {
        Excerpt { part: text }
    }

    fn part(&self) -> &str {
        self.part
    }
}

fn main() {
    let text = String::from("Hello world. How are you?");
    let first_sentence = text.split('.').next().unwrap();
    let excerpt = Excerpt::new(first_sentence);

    println!("{}", excerpt.part());
}
```

---

## 9. 生命周期省略规则

编译器在某些情况下可以自动推导生命周期：

### 规则 1：每个引用参数有独立生命周期

```rust
fn foo(x: &str) -> ...
// 推导为
fn foo<'a>(x: &'a str) -> ...

fn foo(x: &str, y: &str) -> ...
// 推导为
fn foo<'a, 'b>(x: &'a str, y: &'b str) -> ...
```

### 规则 2：只有一个输入生命周期，输出继承它

```rust
fn first_word(s: &str) -> &str
// 推导为
fn first_word<'a>(s: &'a str) -> &'a str
```

### 规则 3：有 `&self` 或 `&mut self`，输出继承 self

```rust
impl Foo {
    fn method(&self, x: &str) -> &str
    // 推导为
    fn method<'a, 'b>(&'a self, x: &'b str) -> &'a str
}
```

### 何时必须显式标注

```rust
// 多个引用参数，返回引用 → 必须标注
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str

// 结构体持有引用 → 必须标注
struct Excerpt<'a> {
    part: &'a str,
}
```

---

## 10. 深入理解 mut

### 变量绑定的可变性 vs 引用的可变性

```rust
// let mut x - 变量可以重新赋值
let mut x = 5;
x = 6;  // ✅

// &mut x - 可以通过引用修改值
let mut x = 5;
let r = &mut x;
*r = 6;  // ✅ 修改 x 的值
```

### 深层可变性 vs 浅层可变性

**TypeScript（浅层不可变）**：
```typescript
const obj = { foo: 5 };
obj.foo = 6;  // ✅ 可以修改字段！
// obj = {}  // ❌ 不能重新赋值
```

**Rust（深层不可变）**：
```rust
let obj = MyStruct { foo: 5 };
// obj.foo = 6;  // ❌ 不能修改字段

let mut obj = MyStruct { foo: 5 };
obj.foo = 6;  // ✅ 需要 mut
```

### 常见组合

| 代码 | 能重新绑定变量？ | 能通过引用修改值？ |
|------|-----------------|-------------------|
| `let x = 5` | ❌ | N/A |
| `let mut x = 5` | ✅ | N/A |
| `let r = &x` | ❌ | ❌ |
| `let r = &mut x` | ❌ | ✅ |
| `let mut r = &mut x` | ✅ | ✅ |

---

## Pitfalls 陷阱

### 陷阱 1：Move 后使用

```rust
let s = String::from("hello");
let s2 = s;
// println!("{}", s);  // ❌ value borrowed after move

// 解决方案
// 1. Clone
let s2 = s.clone();
// 2. 借用
let s2 = &s;
```

### 陷阱 2：借用和 Move 混淆

```rust
fn take_ownership(s: String) {
    println!("{}", s);
}

let s = String::from("hello");
let r = &s;
// take_ownership(s);  // ❌ 不能 move，因为 r 还在借用
println!("{}", r);

// 解决：调整代码顺序或使用 clone
```

### 陷阱 3：在循环中借用

```rust
let mut vec = vec![1, 2, 3];

// ❌ 不能在遍历时修改
// for item in &vec {
//     vec.push(*item);  // 编译错误
// }

// 解决方案 1：先收集，后修改
let items: Vec<_> = vec.iter().cloned().collect();
for item in items {
    vec.push(item);
}

// 解决方案 2：使用索引
for i in 0..vec.len() {
    vec.push(vec[i]);
}
```

### 陷阱 4：返回局部变量的引用

```rust
// ❌
fn get_str() -> &str {
    let s = String::from("hello");
    &s  // s 在函数结束时被 drop
}

// ✅ 返回所有权
fn get_str() -> String {
    String::from("hello")
}

// ✅ 返回静态生命周期
fn get_str() -> &'static str {
    "hello"  // 字符串字面量
}
```

### 陷阱 5：字符串切片和 UTF-8

```rust
let s = "你好世界";

// ❌ panic：不是字符边界
// let slice = &s[0..1];

// ✅ 正确方式
let slice = &s[0..3];  // "你"（一个中文字符 3 字节）

// 更安全：按字符处理
let first_char = s.chars().next();
```

### 陷阱 6：生命周期不匹配

```rust
struct Container<'a> {
    data: &'a str,
}

impl<'a> Container<'a> {
    // ❌ 返回了一个生命周期比 self 短的引用
    fn get_external(&self, external: &str) -> &str {
        external  // external 的生命周期和 'a 无关！
    }

    // ✅ 正确标注
    fn get_external<'b>(&self, external: &'b str) -> &'b str {
        external
    }

    // 或者返回 self 的数据
    fn get_data(&self) -> &str {
        self.data  // 继承 'a
    }
}
```

### 陷阱 7：可变借用的隐藏规则

```rust
let mut data = vec![1, 2, 3];

// ❌ 看起来应该可以，但不行
let first = &data[0];
data.push(4);  // push 需要 &mut data
// println!("{}", first);  // first 还在使用！

// 原因：push 可能触发重新分配，first 就悬垂了

// ✅ 先用完 first
let first = &data[0];
println!("{}", first);  // 用完了
data.push(4);  // 现在可以了
```

### 陷阱 8：impl 块中的生命周期

```rust
// ❌ 忘记在 impl 上声明生命周期
// impl Excerpt {
//     fn part(&self) -> &str {
//         self.part
//     }
// }

// ✅ 正确
impl<'a> Excerpt<'a> {
    fn part(&self) -> &str {
        self.part
    }
}
```

---

## Best Practices 最佳实践

### 1. 函数参数优先使用借用

```rust
// ❌ 除非需要所有权，否则不要 take ownership
fn print_string(s: String) {
    println!("{}", s);
}

// ✅ 借用就够了
fn print_string(s: &str) {
    println!("{}", s);
}
```

### 2. 使用 &str 而不是 &String

```rust
// ❌ 限制了只能传 &String
fn process(s: &String) { ... }

// ✅ &str 更灵活，既可以传 &String 也可以传 &str
fn process(s: &str) { ... }
```

### 3. 结构体字段优先使用所有权类型

```rust
// ❌ 引入生命周期复杂度
struct User<'a> {
    name: &'a str,
}

// ✅ 简单直接
struct User {
    name: String,
}

// 只有在确实需要避免拷贝的性能关键场景才用引用
```

### 4. 使用 Cow 实现零拷贝优化

```rust
use std::borrow::Cow;

fn process(input: &str) -> Cow<str> {
    if input.contains("bad") {
        Cow::Owned(input.replace("bad", "good"))
    } else {
        Cow::Borrowed(input)  // 不需要修改，零拷贝
    }
}
```

### 5. 利用 NLL 减少 clone

```rust
// ❌ 不必要的 clone
let map = HashMap::new();
let key = "foo".to_string();
let value = map.get(&key).cloned();  // 不需要 clone

// ✅ 借用检查器足够聪明
let map = HashMap::new();
let value = map.get("foo");  // 直接用 &str
// 用完 value 后可以修改 map
```

### 6. 拆分方法避免借用冲突

```rust
struct Data {
    a: Vec<i32>,
    b: Vec<i32>,
}

impl Data {
    // ❌ 无法同时借用 a 和 b
    fn process(&mut self) {
        for item in &self.a {
            self.b.push(*item);  // 编译错误
        }
    }

    // ✅ 直接借用字段
    fn process(&mut self) {
        let a = &self.a;
        let b = &mut self.b;
        for item in a {
            b.push(*item);
        }
    }
}
```

---

## Case Studies 案例研究

### 案例 1：迭代器与所有权

**问题**：实现一个函数，返回 Vec 中的最大元素

```rust
// 版本 1：返回 Option<T>（需要 Clone）
fn find_max<T: Ord + Clone>(vec: &[T]) -> Option<T> {
    vec.iter().max().cloned()
}

// 版本 2：返回 Option<&T>（更高效）
fn find_max<T: Ord>(vec: &[T]) -> Option<&T> {
    vec.iter().max()
}

// 版本 3：take ownership（某些场景需要）
fn find_max<T: Ord>(vec: Vec<T>) -> Option<T> {
    vec.into_iter().max()
}
```

### 案例 2：Builder 模式

```rust
pub struct PageBuilder {
    title: Option<String>,
    content: Option<String>,
}

impl PageBuilder {
    pub fn new() -> Self {
        Self { title: None, content: None }
    }

    // 使用 &mut self 链式调用
    pub fn title(&mut self, title: impl Into<String>) -> &mut Self {
        self.title = Some(title.into());
        self
    }

    pub fn content(&mut self, content: impl Into<String>) -> &mut Self {
        self.content = Some(content.into());
        self
    }

    pub fn build(self) -> Result<Page, Error> {
        Ok(Page {
            title: self.title.ok_or(Error::MissingTitle)?,
            content: self.content.unwrap_or_default(),
        })
    }
}

// 使用
let page = PageBuilder::new()
    .title("Hello")
    .content("World")
    .build()?;
```

### 案例 3：lumenium 项目中的所有权模式

```rust
// 从语法模型转换到领域模型
impl Page {
    pub fn from_syntax(syntax: PageSyntax) -> Result<Self> {
        // syntax 的所有权被转移进来
        Ok(Page {
            id: syntax.frontmatter.id.parse()?,  // 转换所有权
            title: syntax.frontmatter.title,      // move 字段
            blocks: syntax.blocks
                .into_iter()  // 消费 Vec
                .map(Block::from_syntax)
                .collect::<Result<Vec<_>>>()?,
        })
    }

    // 转换回语法模型
    pub fn to_syntax(&self) -> PageSyntax {
        PageSyntax {
            frontmatter: FrontmatterSyntax {
                id: self.id.to_string(),
                title: self.title.clone(),  // 需要 clone，因为是 &self
            },
            blocks: self.blocks
                .iter()
                .map(Block::to_syntax)
                .collect(),
        }
    }
}
```

### 案例 4：缓存模式

```rust
use std::collections::HashMap;

pub struct PageCache {
    cache: HashMap<PageId, Page>,
}

impl PageCache {
    pub fn new() -> Self {
        Self { cache: HashMap::new() }
    }

    // 返回引用（借用）
    pub fn get(&self, id: &PageId) -> Option<&Page> {
        self.cache.get(id)
    }

    // 插入（获取所有权）
    pub fn insert(&mut self, page: Page) {
        self.cache.insert(page.id, page);
    }

    // 获取或创建
    pub fn get_or_create<F>(&mut self, id: PageId, create: F) -> &Page
    where
        F: FnOnce() -> Page,
    {
        self.cache.entry(id).or_insert_with(create)
    }

    // 移除并返回（返回所有权）
    pub fn remove(&mut self, id: &PageId) -> Option<Page> {
        self.cache.remove(id)
    }
}
```

### 案例 5：回调与闭包

```rust
// 问题：回调需要在之后执行，但可能引用局部变量

// ❌ 引用局部变量
fn setup_callback() -> impl Fn() {
    let message = String::from("hello");
    || println!("{}", message)  // 编译错误：message 被 drop
}

// ✅ move 语义
fn setup_callback() -> impl Fn() {
    let message = String::from("hello");
    move || println!("{}", message)  // message 的所有权移动到闭包
}

// 需要多次调用？Clone
fn setup_callbacks() -> (impl Fn(), impl Fn()) {
    let message = String::from("hello");
    let m1 = message.clone();
    let m2 = message;
    (move || println!("{}", m1), move || println!("{}", m2))
}

// 或者使用 Rc/Arc
use std::rc::Rc;
fn setup_callbacks() -> (impl Fn(), impl Fn()) {
    let message = Rc::new(String::from("hello"));
    let m1 = Rc::clone(&message);
    let m2 = Rc::clone(&message);
    (move || println!("{}", m1), move || println!("{}", m2))
}
```

---

## 总结

### 核心规则记忆

1. **所有权**：一个值只能有一个所有者
2. **借用**：可以创建引用来借用值
3. **可变性**：同一时间，要么一个 `&mut`，要么多个 `&`
4. **生命周期**：引用不能比被引用的值活得更久

### 思维模式转换

| 从 TypeScript | 到 Rust |
|---------------|---------|
| 所有值都是引用 | 区分所有权和借用 |
| GC 自动管理 | 编译时静态分析 |
| 随时可以共享 | 需要考虑借用规则 |
| `null` 随处可见 | `Option` 强制处理 |

### 下一步

理解了所有权后，可以继续学习：
- [03-types-enums.md](03-types-enums.md) - 类型系统和枚举
- [05-smart-pointers.md](05-smart-pointers.md) - 智能指针（突破所有权限制）

---

*上一章：[01-basics.md](01-basics.md) | 下一章：[03-types-enums.md](03-types-enums.md)*
