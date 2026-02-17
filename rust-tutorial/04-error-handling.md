# 错误处理深入

> Rust 的错误处理哲学：显式、类型安全、零成本抽象

## 目录

- [1. Rust 错误处理哲学](#1-rust-错误处理哲学)
- [2. panic! 和不可恢复错误](#2-panic-和不可恢复错误)
- [3. Result 详解](#3-result-详解)
- [4. ? 操作符深入](#4--操作符深入)
- [5. 自定义错误类型](#5-自定义错误类型)
- [6. anyhow 和 thiserror](#6-anyhow-和-thiserror)
- [7. 错误转换](#7-错误转换)
- [8. 错误上下文](#8-错误上下文)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. Rust 错误处理哲学

### 对比其他语言

**TypeScript/JavaScript - 异常机制**：

```typescript
function readFile(path: string): string {
    const content = fs.readFileSync(path, 'utf-8');
    return content;
}

try {
    const data = readFile('config.json');
    console.log(data);
} catch (error) {
    console.error('Failed to read file:', error);
}
```

问题：
- 函数签名不显示可能的错误
- 任何代码都可能抛出异常
- 容易忘记处理错误

**Rust - Result 类型**：

```rust
fn read_file(path: &str) -> Result<String, std::io::Error> {
    std::fs::read_to_string(path)
}

match read_file("config.json") {
    Ok(data) => println!("{}", data),
    Err(error) => eprintln!("Failed to read file: {}", error),
}
```

优点：
- 函数签名明确显示可能的错误
- 编译器强制处理错误
- 没有隐藏的控制流

### 两类错误

| 类型 | 机制 | 用途 |
|------|------|------|
| **可恢复错误** | `Result<T, E>` | 文件不存在、网络超时、解析失败 |
| **不可恢复错误** | `panic!` | 程序 bug、数组越界、断言失败 |

---

## 2. panic! 和不可恢复错误

### 何时使用 panic

```rust
// 1. 程序 bug（不应该发生的情况）
fn get_element(arr: &[i32], index: usize) -> i32 {
    if index >= arr.len() {
        panic!("Index {} out of bounds for array of length {}", index, arr.len());
    }
    arr[index]
}

// 2. 原型开发
fn not_implemented() {
    todo!("implement this later")
}

// 3. 测试中
#[test]
fn test_something() {
    assert_eq!(2 + 2, 4);
    assert!(true);
}

// 4. 不可能的情况
fn process(value: Option<i32>) {
    let v = value.expect("Value should always be Some at this point");
    // ...
}
```

### panic 的行为

```rust
// 默认行为：栈展开（unwinding）
panic!("Something went wrong!");

// 可以配置为直接终止（abort）
// Cargo.toml:
// [profile.release]
// panic = 'abort'
```

### panic 和 catch_unwind

```rust
use std::panic;

let result = panic::catch_unwind(|| {
    panic!("oh no!");
});

match result {
    Ok(_) => println!("No panic"),
    Err(_) => println!("Caught a panic"),
}

// 注意：catch_unwind 不是异常处理！
// 只应用于：
// - FFI 边界（防止 panic 跨 FFI 传播）
// - 线程隔离（防止一个线程的 panic 影响其他线程）
```

---

## 3. Result 详解

### Result 的定义

```rust
enum Result<T, E> {
    Ok(T),   // 成功，包含值
    Err(E),  // 失败，包含错误
}
```

### 基础操作

```rust
let result: Result<i32, String> = Ok(42);

// 判断
result.is_ok()   // true
result.is_err()  // false

// 获取内部引用
result.as_ref()  // Result<&i32, &String>
result.as_mut()  // Result<&mut i32, &mut String>

// 解包（可能 panic）
result.unwrap()         // 42
result.expect("msg")    // 42，失败时显示 "msg"

// 安全解包
result.unwrap_or(0)              // 42，Err 时返回 0
result.unwrap_or_default()       // 42，Err 时返回 T::default()
result.unwrap_or_else(|e| {      // 42，Err 时调用闭包
    eprintln!("Error: {}", e);
    0
})

// 转换为 Option
result.ok()   // Some(42)
result.err()  // None
```

### map 和 map_err

```rust
let result: Result<i32, &str> = Ok(2);

// map：转换成功值
let doubled = result.map(|x| x * 2);  // Ok(4)

// map_err：转换错误
let result: Result<i32, &str> = Err("error");
let new_err = result.map_err(|e| format!("Wrapped: {}", e));
// Err("Wrapped: error")
```

### and_then（链式 Result）

```rust
fn parse_number(s: &str) -> Result<i32, String> {
    s.parse().map_err(|_| format!("Cannot parse '{}'", s))
}

fn double(n: i32) -> Result<i32, String> {
    if n > 1000 {
        Err("Number too large".to_string())
    } else {
        Ok(n * 2)
    }
}

// 链式调用
let result = parse_number("42")
    .and_then(double)
    .and_then(double);
// Ok(168)

let result = parse_number("abc")
    .and_then(double);
// Err("Cannot parse 'abc'")
```

### or 和 or_else

```rust
let x: Result<i32, &str> = Err("error");
let y: Result<i32, &str> = Ok(2);

// or：第一个是 Err 时使用第二个
x.or(y)  // Ok(2)

// or_else：第一个是 Err 时调用闭包
x.or_else(|e| {
    eprintln!("First failed: {}", e);
    Ok(0)
})
```

---

## 4. ? 操作符深入

### 基本用法

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// ? 等价于：
fn read_file_verbose(path: &str) -> Result<String, io::Error> {
    let mut file = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => (),
        Err(e) => return Err(e),
    };
    Ok(contents)
}
```

### ? 用于 Option

```rust
fn get_first_char(s: &str) -> Option<char> {
    let c = s.chars().next()?;
    Some(c)
}

// 链式 Option
fn get_nested_value(data: &Data) -> Option<&str> {
    let inner = data.inner.as_ref()?;
    let value = inner.value.as_ref()?;
    Some(value.as_str())
}
```

### ? 的自动转换

```rust
use std::io;
use std::num::ParseIntError;

// 定义可以从其他错误转换的错误类型
#[derive(Debug)]
enum MyError {
    Io(io::Error),
    Parse(ParseIntError),
}

impl From<io::Error> for MyError {
    fn from(e: io::Error) -> Self {
        MyError::Io(e)
    }
}

impl From<ParseIntError> for MyError {
    fn from(e: ParseIntError) -> Self {
        MyError::Parse(e)
    }
}

// 现在 ? 可以自动转换
fn process() -> Result<i32, MyError> {
    let content = std::fs::read_to_string("number.txt")?;  // io::Error -> MyError
    let number: i32 = content.trim().parse()?;  // ParseIntError -> MyError
    Ok(number)
}
```

### main 函数中使用 ?

```rust
// 方法 1：返回 Result
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let content = std::fs::read_to_string("config.txt")?;
    println!("{}", content);
    Ok(())
}

// 方法 2：使用 anyhow
use anyhow::Result;

fn main() -> Result<()> {
    let content = std::fs::read_to_string("config.txt")?;
    println!("{}", content);
    Ok(())
}
```

---

## 5. 自定义错误类型

### 手动实现

```rust
use std::fmt;
use std::error::Error;

#[derive(Debug)]
pub enum ConfigError {
    IoError(std::io::Error),
    ParseError { line: usize, message: String },
    MissingField(String),
}

// 实现 Display
impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::IoError(e) => write!(f, "IO error: {}", e),
            ConfigError::ParseError { line, message } => {
                write!(f, "Parse error at line {}: {}", line, message)
            }
            ConfigError::MissingField(field) => {
                write!(f, "Missing required field: {}", field)
            }
        }
    }
}

// 实现 Error trait
impl Error for ConfigError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ConfigError::IoError(e) => Some(e),
            _ => None,
        }
    }
}

// 实现 From 以支持 ?
impl From<std::io::Error> for ConfigError {
    fn from(e: std::io::Error) -> Self {
        ConfigError::IoError(e)
    }
}
```

### 使用 thiserror（推荐）

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ConfigError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error at line {line}: {message}")]
    Parse { line: usize, message: String },

    #[error("Missing required field: {0}")]
    MissingField(String),

    #[error("Invalid value for {field}: {value}")]
    InvalidValue { field: String, value: String },
}

// thiserror 自动实现：
// - Display trait（使用 #[error(...)] 的内容）
// - Error trait
// - From trait（使用 #[from]）
```

### 错误类型设计原则

```rust
// 1. 每个 crate 定义自己的错误类型
pub mod syntax {
    #[derive(Error, Debug)]
    pub enum ParseError {
        #[error("Invalid syntax at {0}:{1}")]
        InvalidSyntax(usize, usize),
        // ...
    }
}

pub mod core {
    #[derive(Error, Debug)]
    pub enum CoreError {
        #[error("Parse error: {0}")]
        Parse(#[from] super::syntax::ParseError),

        #[error("Not found: {0}")]
        NotFound(String),
        // ...
    }
}

// 2. 公共 API 使用 Result 类型别名
pub type Result<T> = std::result::Result<T, CoreError>;
```

---

## 6. anyhow 和 thiserror

### 何时使用哪个

| 库 | 用途 | 场景 |
|---|------|------|
| **thiserror** | 定义自己的错误类型 | 库开发 |
| **anyhow** | 快速错误处理 | 应用开发 |

### thiserror 详解

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum DataError {
    // 简单消息
    #[error("data not found")]
    NotFound,

    // 带参数
    #[error("invalid data: {0}")]
    Invalid(String),

    // 命名字段
    #[error("validation failed for {field}: {reason}")]
    Validation { field: String, reason: String },

    // 包装其他错误（自动实现 From）
    #[error("IO error")]
    Io(#[from] std::io::Error),

    // 透明包装（直接显示内部错误）
    #[error(transparent)]
    Other(#[from] anyhow::Error),
}
```

### anyhow 详解

```rust
use anyhow::{anyhow, bail, Context, Result};

// 基本用法
fn process() -> Result<()> {
    let file = std::fs::read_to_string("config.txt")?;
    Ok(())
}

// 创建错误
fn validate(value: i32) -> Result<()> {
    if value < 0 {
        return Err(anyhow!("Value must be non-negative, got {}", value));
    }
    Ok(())
}

// bail! 宏（快速返回错误）
fn check(value: i32) -> Result<()> {
    if value < 0 {
        bail!("Value must be non-negative");
    }
    Ok(())
}

// 添加上下文
fn load_config() -> Result<Config> {
    let content = std::fs::read_to_string("config.toml")
        .context("Failed to read config file")?;

    let config: Config = toml::from_str(&content)
        .context("Failed to parse config")?;

    Ok(config)
}

// with_context（延迟计算）
fn load_user(id: u64) -> Result<User> {
    get_user_from_db(id)
        .with_context(|| format!("Failed to load user {}", id))?
}
```

---

## 7. 错误转换

### From trait

```rust
use std::io;
use std::num::ParseIntError;

#[derive(Debug)]
enum AppError {
    Io(io::Error),
    Parse(ParseIntError),
    Custom(String),
}

// 实现 From 允许 ? 自动转换
impl From<io::Error> for AppError {
    fn from(e: io::Error) -> Self {
        AppError::Io(e)
    }
}

impl From<ParseIntError> for AppError {
    fn from(e: ParseIntError) -> Self {
        AppError::Parse(e)
    }
}

// 现在可以这样使用
fn process() -> Result<i32, AppError> {
    let content = std::fs::read_to_string("number.txt")?;  // 自动转换
    let number: i32 = content.trim().parse()?;  // 自动转换
    Ok(number)
}
```

### map_err 手动转换

```rust
fn process() -> Result<i32, String> {
    let content = std::fs::read_to_string("number.txt")
        .map_err(|e| format!("Failed to read file: {}", e))?;

    let number: i32 = content.trim().parse()
        .map_err(|e| format!("Failed to parse number: {}", e))?;

    Ok(number)
}
```

### 错误类型层次

```rust
// 底层错误
mod storage {
    use thiserror::Error;

    #[derive(Error, Debug)]
    pub enum StorageError {
        #[error("IO error: {0}")]
        Io(#[from] std::io::Error),

        #[error("Data corruption")]
        Corruption,
    }
}

// 中层错误
mod service {
    use thiserror::Error;

    #[derive(Error, Debug)]
    pub enum ServiceError {
        #[error("Storage error: {0}")]
        Storage(#[from] super::storage::StorageError),

        #[error("Validation error: {0}")]
        Validation(String),
    }
}

// 顶层错误
mod api {
    use thiserror::Error;

    #[derive(Error, Debug)]
    pub enum ApiError {
        #[error("Internal error")]
        Internal(#[from] super::service::ServiceError),

        #[error("Bad request: {0}")]
        BadRequest(String),

        #[error("Not found")]
        NotFound,
    }
}
```

---

## 8. 错误上下文

### 使用 anyhow::Context

```rust
use anyhow::{Context, Result};

fn read_config() -> Result<Config> {
    let path = "config.toml";

    let content = std::fs::read_to_string(path)
        .with_context(|| format!("Failed to read {}", path))?;

    let config: Config = toml::from_str(&content)
        .with_context(|| format!("Failed to parse {}", path))?;

    Ok(config)
}

// 错误输出会包含完整上下文链：
// Error: Failed to parse config.toml
//
// Caused by:
//     expected `=`, found `]` at line 10 column 5
```

### 自定义上下文

```rust
use std::error::Error;
use std::fmt;

#[derive(Debug)]
pub struct ContextError<E> {
    context: String,
    source: E,
}

impl<E: Error> fmt::Display for ContextError<E> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.context)
    }
}

impl<E: Error + 'static> Error for ContextError<E> {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(&self.source)
    }
}

// 扩展 Result
trait ResultExt<T, E> {
    fn with_context<F, S>(self, f: F) -> Result<T, ContextError<E>>
    where
        F: FnOnce() -> S,
        S: Into<String>;
}

impl<T, E> ResultExt<T, E> for Result<T, E> {
    fn with_context<F, S>(self, f: F) -> Result<T, ContextError<E>>
    where
        F: FnOnce() -> S,
        S: Into<String>,
    {
        self.map_err(|e| ContextError {
            context: f().into(),
            source: e,
        })
    }
}
```

---

## Pitfalls 陷阱

### 陷阱 1：忽略 Result

```rust
// ❌ 编译器警告：unused Result
std::fs::remove_file("temp.txt");

// ✅ 显式忽略
let _ = std::fs::remove_file("temp.txt");

// ✅ 或者处理
std::fs::remove_file("temp.txt").ok();

// ✅ 最好还是处理错误
if let Err(e) = std::fs::remove_file("temp.txt") {
    eprintln!("Warning: failed to remove temp file: {}", e);
}
```

### 陷阱 2：在库中使用 unwrap

```rust
// ❌ 库代码不应该 panic
pub fn parse_config(s: &str) -> Config {
    serde_json::from_str(s).unwrap()  // 可能 panic！
}

// ✅ 返回 Result
pub fn parse_config(s: &str) -> Result<Config, serde_json::Error> {
    serde_json::from_str(s)
}
```

### 陷阱 3：错误类型过于宽泛

```rust
// ❌ 不好：错误类型太宽泛
fn process() -> Result<(), Box<dyn Error>> {
    // ...
}

// ✅ 好：使用具体的错误类型
fn process() -> Result<(), ProcessError> {
    // ...
}
```

### 陷阱 4：丢失错误链

```rust
// ❌ 丢失了原始错误
fn load_user(id: u64) -> Result<User, String> {
    get_from_db(id).map_err(|_| "Failed to load user".to_string())
}

// ✅ 保留错误链
fn load_user(id: u64) -> Result<User, anyhow::Error> {
    get_from_db(id).context("Failed to load user")
}

// ✅ 或使用嵌套错误
#[derive(Error, Debug)]
enum UserError {
    #[error("Database error")]
    Database(#[from] DbError),
}
```

### 陷阱 5：? 在闭包中的限制

```rust
// ❌ ? 不能用于返回 Option 的闭包（在返回 Result 的函数中）
fn process(items: Vec<String>) -> Result<Vec<i32>, ParseError> {
    items.iter()
        .map(|s| s.parse()?)  // 错误：? 在这里不工作
        .collect()
}

// ✅ 使用 map + collect::<Result<...>>
fn process(items: Vec<String>) -> Result<Vec<i32>, ParseIntError> {
    items.iter()
        .map(|s| s.parse())
        .collect()  // collect 可以收集 Result
}

// ✅ 或者使用 try_fold
fn process(items: Vec<String>) -> Result<Vec<i32>, ParseIntError> {
    items.iter().try_fold(Vec::new(), |mut acc, s| {
        acc.push(s.parse()?);
        Ok(acc)
    })
}
```

### 陷阱 6：expect 消息方向错误

```rust
// ❌ 消息描述了错误情况
let file = File::open("config.txt")
    .expect("File not found");  // 不好：描述了失败

// ✅ 消息描述了期望的状态
let file = File::open("config.txt")
    .expect("config.txt should exist and be readable");  // 好：描述了期望
```

### 陷阱 7：unwrap_or_default 的陷阱

```rust
// ⚠️ 可能不是你想要的
let value: i32 = some_result.unwrap_or_default();  // 错误时返回 0

// 这可能隐藏了错误！
// 0 可能是有效值，你无法区分

// ✅ 更明确的处理
let value = match some_result {
    Ok(v) => v,
    Err(e) => {
        log::warn!("Using default due to: {}", e);
        0
    }
};
```

---

## Best Practices 最佳实践

### 1. 库 vs 应用的错误处理

```rust
// 库：使用 thiserror，定义具体错误类型
// my_lib/src/error.rs
use thiserror::Error;

#[derive(Error, Debug)]
pub enum LibError {
    #[error("Invalid input: {0}")]
    InvalidInput(String),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
}

pub type Result<T> = std::result::Result<T, LibError>;

// 应用：使用 anyhow，快速处理错误
// my_app/src/main.rs
use anyhow::{Context, Result};

fn main() -> Result<()> {
    let config = load_config()
        .context("Failed to load configuration")?;

    run_app(config)?;
    Ok(())
}
```

### 2. 错误消息风格

```rust
// ❌ 不好的错误消息
#[error("error")]
#[error("Something went wrong")]
#[error("Failed")]

// ✅ 好的错误消息
#[error("failed to parse configuration file: {0}")]
#[error("user {id} not found in database")]
#[error("connection timeout after {timeout:?}")]

// 原则：
// - 小写开头（因为可能被嵌套）
// - 包含具体信息
// - 不以句号结尾
```

### 3. 优雅降级

```rust
fn load_config() -> Config {
    match try_load_config() {
        Ok(config) => config,
        Err(e) => {
            log::warn!("Failed to load config: {}, using defaults", e);
            Config::default()
        }
    }
}

fn get_user_avatar(user_id: u64) -> String {
    get_avatar_from_db(user_id)
        .unwrap_or_else(|_| default_avatar_url())
}
```

### 4. 错误日志和报告

```rust
use anyhow::{Context, Result};
use tracing::{error, warn};

fn process_request(req: Request) -> Result<Response> {
    let user = get_user(&req)
        .context("Failed to get user")?;

    let result = process(&user, &req)
        .context("Failed to process request")?;

    Ok(result)
}

// 在顶层处理错误
fn handle_request(req: Request) -> Response {
    match process_request(req) {
        Ok(response) => response,
        Err(e) => {
            // 记录完整错误链
            error!("Request failed: {:?}", e);

            // 返回用户友好的错误
            Response::error("Internal server error")
        }
    }
}
```

### 5. 使用 Result 组合子

```rust
// ❌ 过多嵌套
fn process(input: &str) -> Result<Output, Error> {
    match parse(input) {
        Ok(parsed) => {
            match validate(parsed) {
                Ok(valid) => {
                    match transform(valid) {
                        Ok(output) => Ok(output),
                        Err(e) => Err(e),
                    }
                }
                Err(e) => Err(e),
            }
        }
        Err(e) => Err(e),
    }
}

// ✅ 使用 ? 和组合子
fn process(input: &str) -> Result<Output, Error> {
    parse(input)
        .and_then(validate)
        .and_then(transform)
}

// ✅ 或者直接用 ?
fn process(input: &str) -> Result<Output, Error> {
    let parsed = parse(input)?;
    let valid = validate(parsed)?;
    let output = transform(valid)?;
    Ok(output)
}
```

### 6. 测试错误情况

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_valid() {
        let result = parse("42");
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), 42);
    }

    #[test]
    fn test_parse_invalid() {
        let result = parse("not a number");
        assert!(result.is_err());

        // 验证错误类型
        let err = result.unwrap_err();
        assert!(matches!(err, ParseError::InvalidFormat(_)));
    }

    #[test]
    fn test_error_message() {
        let err = ParseError::InvalidFormat("bad input".to_string());
        assert_eq!(err.to_string(), "Invalid format: bad input");
    }
}
```

---

## Case Studies 案例研究

### 案例 1：文件处理的完整错误处理

```rust
use std::fs::File;
use std::io::{BufRead, BufReader};
use std::path::Path;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum FileProcessError {
    #[error("Failed to open file '{path}': {source}")]
    Open {
        path: String,
        source: std::io::Error,
    },

    #[error("Failed to read line {line_number} in '{path}': {source}")]
    Read {
        path: String,
        line_number: usize,
        source: std::io::Error,
    },

    #[error("Invalid data at line {line_number} in '{path}': {message}")]
    InvalidData {
        path: String,
        line_number: usize,
        message: String,
    },
}

pub fn process_file(path: impl AsRef<Path>) -> Result<Vec<Record>, FileProcessError> {
    let path = path.as_ref();
    let path_str = path.display().to_string();

    let file = File::open(path).map_err(|e| FileProcessError::Open {
        path: path_str.clone(),
        source: e,
    })?;

    let reader = BufReader::new(file);
    let mut records = Vec::new();

    for (index, line_result) in reader.lines().enumerate() {
        let line_number = index + 1;

        let line = line_result.map_err(|e| FileProcessError::Read {
            path: path_str.clone(),
            line_number,
            source: e,
        })?;

        let record = parse_line(&line).map_err(|msg| FileProcessError::InvalidData {
            path: path_str.clone(),
            line_number,
            message: msg,
        })?;

        records.push(record);
    }

    Ok(records)
}
```

### 案例 2：API 客户端错误处理

```rust
use reqwest::StatusCode;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ApiError {
    #[error("Network error: {0}")]
    Network(#[from] reqwest::Error),

    #[error("Authentication failed")]
    Unauthorized,

    #[error("Resource not found: {0}")]
    NotFound(String),

    #[error("Rate limit exceeded, retry after {retry_after} seconds")]
    RateLimited { retry_after: u64 },

    #[error("Server error: {status}")]
    Server { status: StatusCode },

    #[error("Invalid response: {0}")]
    InvalidResponse(String),
}

pub async fn fetch_user(id: u64) -> Result<User, ApiError> {
    let response = reqwest::get(format!("https://api.example.com/users/{}", id))
        .await?;

    match response.status() {
        StatusCode::OK => {
            let user: User = response.json().await
                .map_err(|e| ApiError::InvalidResponse(e.to_string()))?;
            Ok(user)
        }
        StatusCode::UNAUTHORIZED => Err(ApiError::Unauthorized),
        StatusCode::NOT_FOUND => Err(ApiError::NotFound(format!("User {}", id))),
        StatusCode::TOO_MANY_REQUESTS => {
            let retry_after = response
                .headers()
                .get("Retry-After")
                .and_then(|v| v.to_str().ok())
                .and_then(|s| s.parse().ok())
                .unwrap_or(60);
            Err(ApiError::RateLimited { retry_after })
        }
        status if status.is_server_error() => {
            Err(ApiError::Server { status })
        }
        _ => Err(ApiError::InvalidResponse(
            format!("Unexpected status: {}", response.status())
        )),
    }
}
```

### 案例 3：命令模式中的错误处理

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum CommandError {
    #[error("Validation error: {0}")]
    Validation(String),

    #[error("Entity not found: {entity_type} with id {id}")]
    NotFound { entity_type: &'static str, id: String },

    #[error("Conflict: {0}")]
    Conflict(String),

    #[error("Storage error: {0}")]
    Storage(#[from] StorageError),
}

pub type CommandResult<T> = Result<T, CommandError>;

// 命令 trait
pub trait Command {
    type Output;

    fn validate(&self) -> CommandResult<()>;
    fn execute(self, ctx: &mut Context) -> CommandResult<Self::Output>;
}

// 具体命令实现
pub struct CreatePageCommand {
    pub title: String,
    pub parent_id: Option<PageId>,
}

impl Command for CreatePageCommand {
    type Output = Page;

    fn validate(&self) -> CommandResult<()> {
        if self.title.trim().is_empty() {
            return Err(CommandError::Validation(
                "Title cannot be empty".to_string()
            ));
        }
        if self.title.len() > 200 {
            return Err(CommandError::Validation(
                "Title too long (max 200 characters)".to_string()
            ));
        }
        Ok(())
    }

    fn execute(self, ctx: &mut Context) -> CommandResult<Page> {
        self.validate()?;

        // 检查父页面存在
        if let Some(parent_id) = &self.parent_id {
            ctx.storage.get_page(parent_id)?
                .ok_or_else(|| CommandError::NotFound {
                    entity_type: "Page",
                    id: parent_id.to_string(),
                })?;
        }

        // 创建页面
        let page = Page::new(self.title, self.parent_id);
        ctx.storage.save_page(&page)?;

        Ok(page)
    }
}

// 命令执行器
pub struct CommandExecutor {
    context: Context,
}

impl CommandExecutor {
    pub fn execute<C: Command>(&mut self, command: C) -> CommandResult<C::Output> {
        command.execute(&mut self.context)
    }
}
```

### 案例 4：重试逻辑

```rust
use std::time::Duration;
use tokio::time::sleep;

pub async fn with_retry<T, E, F, Fut>(
    max_attempts: usize,
    initial_delay: Duration,
    mut f: F,
) -> Result<T, E>
where
    F: FnMut() -> Fut,
    Fut: std::future::Future<Output = Result<T, E>>,
    E: std::fmt::Display,
{
    let mut attempts = 0;
    let mut delay = initial_delay;

    loop {
        attempts += 1;

        match f().await {
            Ok(value) => return Ok(value),
            Err(e) if attempts < max_attempts => {
                log::warn!(
                    "Attempt {} failed: {}, retrying in {:?}",
                    attempts, e, delay
                );
                sleep(delay).await;
                delay *= 2; // 指数退避
            }
            Err(e) => {
                log::error!("All {} attempts failed, last error: {}", attempts, e);
                return Err(e);
            }
        }
    }
}

// 使用
async fn fetch_with_retry(url: &str) -> Result<String, reqwest::Error> {
    with_retry(3, Duration::from_secs(1), || async {
        reqwest::get(url).await?.text().await
    }).await
}
```

---

## 总结

### 核心原则

1. **显式错误**：函数签名必须显示可能的错误
2. **类型安全**：编译器强制处理错误
3. **错误上下文**：保留完整的错误链
4. **优雅降级**：能恢复的就恢复，不能恢复的才 panic

### 选择指南

```
需要定义库的公共 API？
  └─> thiserror：定义具体错误类型

开发应用程序？
  └─> anyhow：快速处理，丰富上下文

生产代码中？
  └─> 永远不要 unwrap，使用 ? 或显式处理

测试代码中？
  └─> unwrap/expect 可以接受
```

### 下一步

学习完错误处理后，继续学习：
- [05-smart-pointers.md](05-smart-pointers.md) - 智能指针
- [06-traits-generics.md](06-traits-generics.md) - Trait 和泛型

---

*上一章：[03-types-enums.md](03-types-enums.md) | 下一章：[05-smart-pointers.md](05-smart-pointers.md)*
