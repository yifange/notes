# 常见模式与最佳实践

> 本章汇总 Rust 中的常用设计模式和编程习惯

## 目录

- [1. 类型状态模式](#1-类型状态模式)
- [2. Builder 模式](#2-builder-模式)
- [3. Newtype 模式](#3-newtype-模式)
- [4. 扩展 Trait 模式](#4-扩展-trait-模式)
- [5. 命令模式](#5-命令模式)
- [6. 策略模式](#6-策略模式)
- [7. 访问者模式](#7-访问者模式)
- [8. RAII 模式](#8-raii-模式)
- [9. 惰性初始化](#9-惰性初始化)
- [10. 零拷贝解析](#10-零拷贝解析)
- [11. 错误处理模式](#11-错误处理模式)
- [12. API 设计模式](#12-api-设计模式)

---

## 1. 类型状态模式

使用类型系统在编译时强制状态机转换规则。

### 问题

```rust
// ❌ 运行时检查状态
struct Connection {
    state: ConnectionState,
}

enum ConnectionState {
    Disconnected,
    Connected,
}

impl Connection {
    fn send(&self, data: &[u8]) -> Result<(), Error> {
        if self.state != ConnectionState::Connected {
            return Err(Error::NotConnected);
        }
        // 发送数据
        Ok(())
    }
}
```

### 解决方案：类型状态

```rust
use std::marker::PhantomData;

// 状态标记类型
struct Disconnected;
struct Connected;

// 带状态的连接
struct Connection<State> {
    address: String,
    _state: PhantomData<State>,
}

// 只有 Disconnected 状态可以 connect
impl Connection<Disconnected> {
    fn new(address: &str) -> Self {
        Connection {
            address: address.to_string(),
            _state: PhantomData,
        }
    }

    fn connect(self) -> Result<Connection<Connected>, Error> {
        // 建立连接...
        Ok(Connection {
            address: self.address,
            _state: PhantomData,
        })
    }
}

// 只有 Connected 状态可以 send 和 disconnect
impl Connection<Connected> {
    fn send(&self, data: &[u8]) -> Result<(), Error> {
        // 发送数据
        Ok(())
    }

    fn disconnect(self) -> Connection<Disconnected> {
        Connection {
            address: self.address,
            _state: PhantomData,
        }
    }
}

// 使用
fn main() -> Result<(), Error> {
    let conn = Connection::new("localhost:8080");
    // conn.send(&[1, 2, 3]);  // ❌ 编译错误！

    let conn = conn.connect()?;
    conn.send(&[1, 2, 3])?;  // ✅

    let conn = conn.disconnect();
    // conn.send(&[1, 2, 3]);  // ❌ 编译错误！

    Ok(())
}
```

---

## 2. Builder 模式

用于构建复杂对象，特别是有多个可选参数时。

### 标准 Builder

```rust
#[derive(Debug)]
pub struct Server {
    host: String,
    port: u16,
    max_connections: usize,
    timeout: std::time::Duration,
    tls: bool,
}

#[derive(Default)]
pub struct ServerBuilder {
    host: Option<String>,
    port: Option<u16>,
    max_connections: Option<usize>,
    timeout: Option<std::time::Duration>,
    tls: Option<bool>,
}

impl ServerBuilder {
    pub fn new() -> Self {
        Self::default()
    }

    pub fn host(mut self, host: impl Into<String>) -> Self {
        self.host = Some(host.into());
        self
    }

    pub fn port(mut self, port: u16) -> Self {
        self.port = Some(port);
        self
    }

    pub fn max_connections(mut self, max: usize) -> Self {
        self.max_connections = Some(max);
        self
    }

    pub fn timeout(mut self, timeout: std::time::Duration) -> Self {
        self.timeout = Some(timeout);
        self
    }

    pub fn tls(mut self, enabled: bool) -> Self {
        self.tls = Some(enabled);
        self
    }

    pub fn build(self) -> Result<Server, BuildError> {
        Ok(Server {
            host: self.host.ok_or(BuildError::MissingHost)?,
            port: self.port.unwrap_or(8080),
            max_connections: self.max_connections.unwrap_or(1000),
            timeout: self.timeout.unwrap_or(std::time::Duration::from_secs(30)),
            tls: self.tls.unwrap_or(false),
        })
    }
}

// 使用
let server = ServerBuilder::new()
    .host("localhost")
    .port(3000)
    .tls(true)
    .build()?;
```

### 类型安全 Builder（强制必填字段）

```rust
use std::marker::PhantomData;

struct NoHost;
struct HasHost;

struct TypedBuilder<HostState> {
    host: Option<String>,
    port: u16,
    _marker: PhantomData<HostState>,
}

impl TypedBuilder<NoHost> {
    pub fn new() -> Self {
        TypedBuilder {
            host: None,
            port: 8080,
            _marker: PhantomData,
        }
    }

    pub fn host(self, host: impl Into<String>) -> TypedBuilder<HasHost> {
        TypedBuilder {
            host: Some(host.into()),
            port: self.port,
            _marker: PhantomData,
        }
    }
}

impl<S> TypedBuilder<S> {
    pub fn port(mut self, port: u16) -> Self {
        self.port = port;
        self
    }
}

// 只有设置了 host 才能 build
impl TypedBuilder<HasHost> {
    pub fn build(self) -> Server {
        Server {
            host: self.host.unwrap(),
            port: self.port,
            // ...
        }
    }
}

// 使用
let server = TypedBuilder::new()
    .port(3000)
    .host("localhost")  // 必须调用
    .build();

// TypedBuilder::new().build();  // ❌ 编译错误
```

---

## 3. Newtype 模式

用新类型包装现有类型，增加类型安全或实现外部 trait。

### 类型安全

```rust
// ❌ 容易混淆的参数
fn create_user(name: String, email: String, id: String) {
    // 参数顺序容易出错
}

// ✅ Newtype 增加类型安全
struct UserName(String);
struct Email(String);
struct UserId(String);

fn create_user(name: UserName, email: Email, id: UserId) {
    // 类型不同，不会混淆
}

// 带验证的 newtype
impl Email {
    pub fn new(email: &str) -> Result<Self, ValidationError> {
        if email.contains('@') {
            Ok(Email(email.to_string()))
        } else {
            Err(ValidationError::InvalidEmail)
        }
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}
```

### 实现外部 trait

```rust
use std::fmt;

// 包装 Vec 以实现 Display
struct DisplayVec<T>(Vec<T>);

impl<T: fmt::Display> fmt::Display for DisplayVec<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "[")?;
        for (i, item) in self.0.iter().enumerate() {
            if i > 0 {
                write!(f, ", ")?;
            }
            write!(f, "{}", item)?;
        }
        write!(f, "]")
    }
}

let v = DisplayVec(vec![1, 2, 3]);
println!("{}", v);  // [1, 2, 3]
```

### 透明 Newtype（Deref）

```rust
use std::ops::{Deref, DerefMut};

struct Wrapper(String);

impl Deref for Wrapper {
    type Target = String;
    fn deref(&self) -> &String {
        &self.0
    }
}

impl DerefMut for Wrapper {
    fn deref_mut(&mut self) -> &mut String {
        &mut self.0
    }
}

let mut w = Wrapper(String::from("hello"));
println!("{}", w.len());  // 5，通过 Deref 调用 String::len
w.push_str(" world");     // 通过 DerefMut 调用 String::push_str
```

---

## 4. 扩展 Trait 模式

为现有类型添加方法，不使用 newtype。

```rust
// 定义扩展 trait
pub trait StringExt {
    fn truncate_with_ellipsis(&self, max_len: usize) -> String;
    fn is_valid_identifier(&self) -> bool;
}

// 为 str 实现
impl StringExt for str {
    fn truncate_with_ellipsis(&self, max_len: usize) -> String {
        if self.len() <= max_len {
            self.to_string()
        } else if max_len <= 3 {
            ".".repeat(max_len)
        } else {
            format!("{}...", &self[..max_len - 3])
        }
    }

    fn is_valid_identifier(&self) -> bool {
        !self.is_empty()
            && self.chars().next().map_or(false, |c| c.is_alphabetic() || c == '_')
            && self.chars().all(|c| c.is_alphanumeric() || c == '_')
    }
}

// 使用
let s = "Hello, World!";
println!("{}", s.truncate_with_ellipsis(8));  // "Hello..."
println!("{}", "valid_name".is_valid_identifier());  // true
```

### 为泛型类型扩展

```rust
pub trait IteratorExt: Iterator {
    fn take_while_inclusive<P>(self, predicate: P) -> TakeWhileInclusive<Self, P>
    where
        Self: Sized,
        P: FnMut(&Self::Item) -> bool,
    {
        TakeWhileInclusive {
            iter: self,
            predicate,
            done: false,
        }
    }
}

// 为所有 Iterator 实现
impl<I: Iterator> IteratorExt for I {}

pub struct TakeWhileInclusive<I, P> {
    iter: I,
    predicate: P,
    done: bool,
}

impl<I: Iterator, P: FnMut(&I::Item) -> bool> Iterator for TakeWhileInclusive<I, P> {
    type Item = I::Item;

    fn next(&mut self) -> Option<Self::Item> {
        if self.done {
            return None;
        }

        let item = self.iter.next()?;

        if !(self.predicate)(&item) {
            self.done = true;
        }

        Some(item)
    }
}

// 使用
let nums: Vec<i32> = (0..10)
    .take_while_inclusive(|&x| x < 5)
    .collect();
// [0, 1, 2, 3, 4, 5]  包含第一个不满足条件的元素
```

---

## 5. 命令模式

将操作封装为对象，支持撤销、重做、日志等功能。

```rust
// 命令 trait
pub trait Command {
    type Output;
    type Error;

    fn execute(&self, ctx: &mut Context) -> Result<Self::Output, Self::Error>;
    fn undo(&self, ctx: &mut Context) -> Result<(), Self::Error>;
}

// 具体命令
pub struct CreatePageCommand {
    pub title: String,
    pub content: String,
    created_id: Option<PageId>,
}

impl Command for CreatePageCommand {
    type Output = PageId;
    type Error = AppError;

    fn execute(&self, ctx: &mut Context) -> Result<PageId, AppError> {
        let page = Page::new(&self.title, &self.content);
        let id = page.id.clone();
        ctx.storage.save_page(page)?;
        Ok(id)
    }

    fn undo(&self, ctx: &mut Context) -> Result<(), AppError> {
        if let Some(id) = &self.created_id {
            ctx.storage.delete_page(id)?;
        }
        Ok(())
    }
}

// 命令执行器
pub struct CommandExecutor {
    history: Vec<Box<dyn Command<Output = (), Error = AppError>>>,
    undo_stack: Vec<Box<dyn Command<Output = (), Error = AppError>>>,
}

impl CommandExecutor {
    pub fn execute<C: Command<Error = AppError> + 'static>(
        &mut self,
        cmd: C,
        ctx: &mut Context,
    ) -> Result<C::Output, AppError> {
        let result = cmd.execute(ctx)?;
        // 保存到历史记录用于撤销
        Ok(result)
    }

    pub fn undo(&mut self, ctx: &mut Context) -> Result<(), AppError> {
        if let Some(cmd) = self.history.pop() {
            cmd.undo(ctx)?;
            self.undo_stack.push(cmd);
        }
        Ok(())
    }
}
```

---

## 6. 策略模式

定义一系列算法，使它们可以互换。

```rust
// 策略 trait
pub trait CompressionStrategy {
    fn compress(&self, data: &[u8]) -> Vec<u8>;
    fn decompress(&self, data: &[u8]) -> Result<Vec<u8>, Error>;
}

// 具体策略
pub struct GzipCompression;
pub struct LzmaCompression;
pub struct NoCompression;

impl CompressionStrategy for GzipCompression {
    fn compress(&self, data: &[u8]) -> Vec<u8> {
        // gzip 压缩实现
        todo!()
    }

    fn decompress(&self, data: &[u8]) -> Result<Vec<u8>, Error> {
        // gzip 解压实现
        todo!()
    }
}

impl CompressionStrategy for NoCompression {
    fn compress(&self, data: &[u8]) -> Vec<u8> {
        data.to_vec()
    }

    fn decompress(&self, data: &[u8]) -> Result<Vec<u8>, Error> {
        Ok(data.to_vec())
    }
}

// 使用策略
pub struct FileStorage<C: CompressionStrategy> {
    compression: C,
}

impl<C: CompressionStrategy> FileStorage<C> {
    pub fn new(compression: C) -> Self {
        FileStorage { compression }
    }

    pub fn save(&self, path: &str, data: &[u8]) -> Result<(), Error> {
        let compressed = self.compression.compress(data);
        std::fs::write(path, compressed)?;
        Ok(())
    }

    pub fn load(&self, path: &str) -> Result<Vec<u8>, Error> {
        let compressed = std::fs::read(path)?;
        self.compression.decompress(&compressed)
    }
}

// 使用
let storage = FileStorage::new(GzipCompression);
storage.save("data.gz", b"hello world")?;
```

---

## 7. 访问者模式

分离算法和对象结构。

```rust
// 文档元素
pub enum Element {
    Text(String),
    Bold(Vec<Element>),
    Link { text: String, url: String },
    List(Vec<Element>),
}

// 访问者 trait
pub trait Visitor {
    fn visit_text(&mut self, text: &str);
    fn visit_bold(&mut self, children: &[Element]);
    fn visit_link(&mut self, text: &str, url: &str);
    fn visit_list(&mut self, items: &[Element]);
}

impl Element {
    pub fn accept(&self, visitor: &mut dyn Visitor) {
        match self {
            Element::Text(text) => visitor.visit_text(text),
            Element::Bold(children) => visitor.visit_bold(children),
            Element::Link { text, url } => visitor.visit_link(text, url),
            Element::List(items) => visitor.visit_list(items),
        }
    }
}

// HTML 渲染访问者
pub struct HtmlRenderer {
    output: String,
}

impl Visitor for HtmlRenderer {
    fn visit_text(&mut self, text: &str) {
        self.output.push_str(text);
    }

    fn visit_bold(&mut self, children: &[Element]) {
        self.output.push_str("<b>");
        for child in children {
            child.accept(self);
        }
        self.output.push_str("</b>");
    }

    fn visit_link(&mut self, text: &str, url: &str) {
        self.output.push_str(&format!("<a href=\"{}\">{}</a>", url, text));
    }

    fn visit_list(&mut self, items: &[Element]) {
        self.output.push_str("<ul>");
        for item in items {
            self.output.push_str("<li>");
            item.accept(self);
            self.output.push_str("</li>");
        }
        self.output.push_str("</ul>");
    }
}

// Markdown 渲染访问者
pub struct MarkdownRenderer {
    output: String,
}

impl Visitor for MarkdownRenderer {
    fn visit_text(&mut self, text: &str) {
        self.output.push_str(text);
    }

    fn visit_bold(&mut self, children: &[Element]) {
        self.output.push_str("**");
        for child in children {
            child.accept(self);
        }
        self.output.push_str("**");
    }

    fn visit_link(&mut self, text: &str, url: &str) {
        self.output.push_str(&format!("[{}]({})", text, url));
    }

    fn visit_list(&mut self, items: &[Element]) {
        for item in items {
            self.output.push_str("- ");
            item.accept(self);
            self.output.push('\n');
        }
    }
}
```

---

## 8. RAII 模式

资源获取即初始化，利用 Drop 自动清理资源。

```rust
use std::fs::File;
use std::io::Write;

// 临时文件，离开作用域自动删除
pub struct TempFile {
    path: std::path::PathBuf,
    file: File,
}

impl TempFile {
    pub fn new(prefix: &str) -> std::io::Result<Self> {
        let path = std::env::temp_dir().join(format!("{}-{}", prefix, uuid::Uuid::new_v4()));
        let file = File::create(&path)?;
        Ok(TempFile { path, file })
    }

    pub fn path(&self) -> &std::path::Path {
        &self.path
    }

    pub fn write_all(&mut self, data: &[u8]) -> std::io::Result<()> {
        self.file.write_all(data)
    }
}

impl Drop for TempFile {
    fn drop(&mut self) {
        if let Err(e) = std::fs::remove_file(&self.path) {
            eprintln!("Failed to remove temp file: {}", e);
        }
    }
}

// 使用
fn process_data() -> std::io::Result<()> {
    let mut temp = TempFile::new("data")?;
    temp.write_all(b"temporary data")?;
    // 处理...
    Ok(())
}  // temp 自动删除

// 事务 guard
pub struct Transaction<'a> {
    conn: &'a mut Connection,
    committed: bool,
}

impl<'a> Transaction<'a> {
    pub fn begin(conn: &'a mut Connection) -> Result<Self, Error> {
        conn.execute("BEGIN")?;
        Ok(Transaction { conn, committed: false })
    }

    pub fn commit(mut self) -> Result<(), Error> {
        self.conn.execute("COMMIT")?;
        self.committed = true;
        Ok(())
    }
}

impl<'a> Drop for Transaction<'a> {
    fn drop(&mut self) {
        if !self.committed {
            let _ = self.conn.execute("ROLLBACK");
        }
    }
}
```

---

## 9. 惰性初始化

延迟初始化直到首次使用。

### OnceCell / OnceLock

```rust
use std::sync::OnceLock;

// 全局惰性初始化
static CONFIG: OnceLock<Config> = OnceLock::new();

fn get_config() -> &'static Config {
    CONFIG.get_or_init(|| {
        // 只执行一次
        Config::load_from_file("config.toml").unwrap()
    })
}

// 结构体中的惰性字段
use std::cell::OnceCell;

struct Expensive {
    data: OnceCell<Vec<u8>>,
}

impl Expensive {
    fn new() -> Self {
        Expensive { data: OnceCell::new() }
    }

    fn get_data(&self) -> &Vec<u8> {
        self.data.get_or_init(|| {
            // 昂贵的计算
            (0..1000000).map(|i| i as u8).collect()
        })
    }
}
```

### LazyLock / LazyCell

```rust
use std::sync::LazyLock;

// 全局惰性值
static REGEX: LazyLock<regex::Regex> = LazyLock::new(|| {
    regex::Regex::new(r"\d+").unwrap()
});

fn find_numbers(text: &str) -> Vec<&str> {
    REGEX.find_iter(text).map(|m| m.as_str()).collect()
}
```

---

## 10. 零拷贝解析

避免不必要的内存分配。

```rust
use std::borrow::Cow;

// 解析器返回借用的数据
#[derive(Debug)]
pub struct ParsedLine<'a> {
    pub key: &'a str,
    pub value: &'a str,
}

pub fn parse_line(line: &str) -> Option<ParsedLine<'_>> {
    let mut parts = line.splitn(2, '=');
    let key = parts.next()?.trim();
    let value = parts.next()?.trim();
    Some(ParsedLine { key, value })
}

// 有条件的零拷贝
pub fn normalize<'a>(s: &'a str) -> Cow<'a, str> {
    if s.chars().all(|c| c.is_lowercase()) {
        Cow::Borrowed(s)  // 不需要修改，零拷贝
    } else {
        Cow::Owned(s.to_lowercase())  // 需要修改，分配新内存
    }
}

// 使用
fn main() {
    let line = "name = value";
    let parsed = parse_line(line).unwrap();
    println!("{}: {}", parsed.key, parsed.value);

    // 大多数情况下零拷贝
    let result = normalize("hello");  // Borrowed
    let result = normalize("HELLO");  // Owned
}
```

---

## 11. 错误处理模式

### 错误类型层次

```rust
use thiserror::Error;

// 底层错误
#[derive(Error, Debug)]
pub enum IoError {
    #[error("File not found: {0}")]
    NotFound(String),

    #[error("Permission denied: {0}")]
    PermissionDenied(String),

    #[error("IO error: {0}")]
    Other(#[from] std::io::Error),
}

// 业务逻辑错误
#[derive(Error, Debug)]
pub enum ServiceError {
    #[error("Storage error: {0}")]
    Storage(#[from] IoError),

    #[error("Validation error: {0}")]
    Validation(String),

    #[error("Not found: {entity} with id {id}")]
    NotFound { entity: &'static str, id: String },
}

// API 错误（面向用户）
#[derive(Error, Debug)]
pub enum ApiError {
    #[error("Internal error")]
    Internal(#[source] ServiceError),

    #[error("Bad request: {0}")]
    BadRequest(String),

    #[error("Unauthorized")]
    Unauthorized,
}

// 错误转换
impl From<ServiceError> for ApiError {
    fn from(e: ServiceError) -> Self {
        match e {
            ServiceError::Validation(msg) => ApiError::BadRequest(msg),
            ServiceError::NotFound { .. } => ApiError::BadRequest(e.to_string()),
            other => ApiError::Internal(other),
        }
    }
}
```

### 上下文模式

```rust
use anyhow::{Context, Result};

fn read_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("Failed to read config from {}", path))?;

    let config: Config = toml::from_str(&content)
        .with_context(|| format!("Failed to parse config from {}", path))?;

    Ok(config)
}
```

---

## 12. API 设计模式

### 灵活的参数类型

```rust
// 使用 impl Into<T>
pub fn set_name(&mut self, name: impl Into<String>) {
    self.name = name.into();
}

// 使用 impl AsRef<T>
pub fn read_file(path: impl AsRef<std::path::Path>) -> std::io::Result<String> {
    std::fs::read_to_string(path.as_ref())
}

// 使用 impl IntoIterator
pub fn extend<I>(&mut self, items: I)
where
    I: IntoIterator<Item = T>,
{
    for item in items {
        self.push(item);
    }
}
```

### 提供多种 API 风格

```rust
impl MyCollection {
    // 返回 Option
    pub fn get(&self, index: usize) -> Option<&T> {
        self.items.get(index)
    }

    // 返回 Result
    pub fn try_get(&self, index: usize) -> Result<&T, Error> {
        self.items.get(index).ok_or(Error::IndexOutOfBounds)
    }

    // panic 版本（用于已知安全的情况）
    pub fn get_unchecked(&self, index: usize) -> &T {
        &self.items[index]
    }
}
```

### 文档化 API

```rust
/// 计算两个向量的点积。
///
/// # Arguments
///
/// * `a` - 第一个向量
/// * `b` - 第二个向量
///
/// # Returns
///
/// 返回点积结果。如果向量长度不同，返回 `None`。
///
/// # Examples
///
/// ```
/// let a = vec![1.0, 2.0, 3.0];
/// let b = vec![4.0, 5.0, 6.0];
/// assert_eq!(dot_product(&a, &b), Some(32.0));
/// ```
///
/// # Panics
///
/// 此函数不会 panic。
pub fn dot_product(a: &[f64], b: &[f64]) -> Option<f64> {
    if a.len() != b.len() {
        return None;
    }
    Some(a.iter().zip(b.iter()).map(|(x, y)| x * y).sum())
}
```

---

## 总结

### 模式选择指南

| 需求 | 推荐模式 |
|------|----------|
| 构建复杂对象 | Builder |
| 增加类型安全 | Newtype |
| 为外部类型添加方法 | 扩展 Trait |
| 编译时状态检查 | 类型状态 |
| 支持撤销/重做 | 命令模式 |
| 算法可互换 | 策略模式 |
| 自动资源清理 | RAII |
| 延迟初始化 | OnceCell/LazyLock |
| 避免拷贝 | Cow/零拷贝解析 |

### 下一步

- [09-pitfalls.md](09-pitfalls.md) - 常见陷阱汇总
- [10-case-studies.md](10-case-studies.md) - 实战案例

---

*上一章：[07-concurrency.md](07-concurrency.md) | 下一章：[09-pitfalls.md](09-pitfalls.md)*
