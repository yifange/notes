# 实战案例研究

> 本章通过完整的案例展示如何综合运用 Rust 的各种特性

## 目录

- [案例 1：CLI 应用架构](#案例-1cli-应用架构)
- [案例 2：文件解析器](#案例-2文件解析器)
- [案例 3：缓存系统](#案例-3缓存系统)
- [案例 4：事件系统](#案例-4事件系统)
- [案例 5：HTTP 客户端](#案例-5http-客户端)
- [案例 6：配置管理](#案例-6配置管理)
- [案例 7：命令系统](#案例-7命令系统)
- [案例 8：插件系统](#案例-8插件系统)

---

## 案例 1：CLI 应用架构

一个完整的命令行应用结构，展示 clap、错误处理和模块化。

### 项目结构

```
my-cli/
├── src/
│   ├── main.rs
│   ├── cli.rs
│   ├── commands/
│   │   ├── mod.rs
│   │   ├── create.rs
│   │   └── list.rs
│   ├── config.rs
│   └── error.rs
└── Cargo.toml
```

### 错误处理 (error.rs)

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Config error: {0}")]
    Config(String),

    #[error("Invalid input: {0}")]
    InvalidInput(String),

    #[error("Not found: {entity} with id '{id}'")]
    NotFound {
        entity: &'static str,
        id: String,
    },

    #[error("Database error: {0}")]
    Database(#[from] rusqlite::Error),
}

pub type Result<T> = std::result::Result<T, AppError>;
```

### CLI 定义 (cli.rs)

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "my-cli")]
#[command(about = "A sample CLI application")]
pub struct Cli {
    /// Config file path
    #[arg(short, long, default_value = "config.toml")]
    pub config: String,

    /// Verbose output
    #[arg(short, long)]
    pub verbose: bool,

    #[command(subcommand)]
    pub command: Commands,
}

#[derive(Subcommand)]
pub enum Commands {
    /// Create a new item
    Create {
        /// Item name
        #[arg(short, long)]
        name: String,

        /// Item type
        #[arg(short, long, default_value = "default")]
        item_type: String,
    },

    /// List all items
    List {
        /// Filter by type
        #[arg(short, long)]
        filter: Option<String>,

        /// Output format
        #[arg(short, long, default_value = "table")]
        format: OutputFormat,
    },

    /// Delete an item
    Delete {
        /// Item ID
        id: String,
    },
}

#[derive(Clone, clap::ValueEnum)]
pub enum OutputFormat {
    Table,
    Json,
    Csv,
}
```

### 主入口 (main.rs)

```rust
mod cli;
mod commands;
mod config;
mod error;

use clap::Parser;
use cli::{Cli, Commands};
use error::Result;

fn main() {
    if let Err(e) = run() {
        eprintln!("Error: {}", e);

        // 打印错误链
        let mut source = std::error::Error::source(&e);
        while let Some(s) = source {
            eprintln!("  Caused by: {}", s);
            source = std::error::Error::source(s);
        }

        std::process::exit(1);
    }
}

fn run() -> Result<()> {
    let cli = Cli::parse();

    // 加载配置
    let config = config::Config::load(&cli.config)?;

    // 设置日志
    if cli.verbose {
        env_logger::Builder::from_env(
            env_logger::Env::default().default_filter_or("debug")
        ).init();
    }

    // 执行命令
    match cli.command {
        Commands::Create { name, item_type } => {
            commands::create::execute(&config, &name, &item_type)
        }
        Commands::List { filter, format } => {
            commands::list::execute(&config, filter.as_deref(), format)
        }
        Commands::Delete { id } => {
            commands::delete::execute(&config, &id)
        }
    }
}
```

---

## 案例 2：文件解析器

一个支持多种格式的文件解析器，展示 trait、泛型和错误处理。

### 解析器 Trait

```rust
use std::io::Read;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ParseError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Invalid format at line {line}: {message}")]
    InvalidFormat { line: usize, message: String },

    #[error("Missing required field: {0}")]
    MissingField(String),

    #[error("Type conversion error: {0}")]
    TypeConversion(String),
}

pub trait Parser {
    type Output;

    fn parse<R: Read>(&self, reader: R) -> Result<Self::Output, ParseError>;
}
```

### YAML 解析器

```rust
use serde::de::DeserializeOwned;

pub struct YamlParser<T> {
    _marker: std::marker::PhantomData<T>,
}

impl<T> YamlParser<T> {
    pub fn new() -> Self {
        YamlParser {
            _marker: std::marker::PhantomData,
        }
    }
}

impl<T: DeserializeOwned> Parser for YamlParser<T> {
    type Output = T;

    fn parse<R: Read>(&self, mut reader: R) -> Result<T, ParseError> {
        let mut content = String::new();
        reader.read_to_string(&mut content)?;

        serde_yaml::from_str(&content).map_err(|e| ParseError::InvalidFormat {
            line: e.location().map(|l| l.line()).unwrap_or(0),
            message: e.to_string(),
        })
    }
}
```

### Markdown 解析器

```rust
pub struct MarkdownParser;

#[derive(Debug)]
pub struct MarkdownDocument {
    pub frontmatter: Option<Frontmatter>,
    pub content: String,
    pub blocks: Vec<Block>,
}

#[derive(Debug)]
pub struct Frontmatter {
    pub title: Option<String>,
    pub tags: Vec<String>,
    pub metadata: std::collections::HashMap<String, String>,
}

#[derive(Debug)]
pub enum Block {
    Heading { level: u8, text: String },
    Paragraph(String),
    CodeBlock { language: Option<String>, code: String },
    List(Vec<String>),
}

impl Parser for MarkdownParser {
    type Output = MarkdownDocument;

    fn parse<R: Read>(&self, mut reader: R) -> Result<MarkdownDocument, ParseError> {
        let mut content = String::new();
        reader.read_to_string(&mut content)?;

        let (frontmatter, body) = self.extract_frontmatter(&content)?;
        let blocks = self.parse_blocks(&body)?;

        Ok(MarkdownDocument {
            frontmatter,
            content: body,
            blocks,
        })
    }
}

impl MarkdownParser {
    fn extract_frontmatter(&self, content: &str) -> Result<(Option<Frontmatter>, String), ParseError> {
        if content.starts_with("---") {
            if let Some(end) = content[3..].find("---") {
                let yaml = &content[3..end + 3];
                let body = content[end + 6..].trim().to_string();

                let fm: serde_yaml::Value = serde_yaml::from_str(yaml)
                    .map_err(|e| ParseError::InvalidFormat {
                        line: 1,
                        message: format!("Invalid frontmatter: {}", e),
                    })?;

                let frontmatter = Frontmatter {
                    title: fm.get("title").and_then(|v| v.as_str()).map(String::from),
                    tags: fm
                        .get("tags")
                        .and_then(|v| v.as_sequence())
                        .map(|seq| {
                            seq.iter()
                                .filter_map(|v| v.as_str().map(String::from))
                                .collect()
                        })
                        .unwrap_or_default(),
                    metadata: std::collections::HashMap::new(),
                };

                return Ok((Some(frontmatter), body));
            }
        }

        Ok((None, content.to_string()))
    }

    fn parse_blocks(&self, content: &str) -> Result<Vec<Block>, ParseError> {
        let mut blocks = Vec::new();
        let mut lines = content.lines().peekable();

        while let Some(line) = lines.next() {
            if line.starts_with('#') {
                let level = line.chars().take_while(|c| *c == '#').count() as u8;
                let text = line.trim_start_matches('#').trim().to_string();
                blocks.push(Block::Heading { level, text });
            } else if line.starts_with("```") {
                let language = line.strip_prefix("```").map(|s| s.trim().to_string());
                let language = if language.as_ref().map_or(true, |s| s.is_empty()) {
                    None
                } else {
                    language
                };

                let mut code = String::new();
                while let Some(code_line) = lines.next() {
                    if code_line.starts_with("```") {
                        break;
                    }
                    code.push_str(code_line);
                    code.push('\n');
                }

                blocks.push(Block::CodeBlock {
                    language,
                    code: code.trim_end().to_string(),
                });
            } else if !line.trim().is_empty() {
                blocks.push(Block::Paragraph(line.to_string()));
            }
        }

        Ok(blocks)
    }
}
```

### 统一解析接口

```rust
pub enum FileFormat {
    Yaml,
    Json,
    Toml,
    Markdown,
}

pub fn parse_file<T: DeserializeOwned>(
    path: &std::path::Path,
    format: FileFormat,
) -> Result<T, ParseError> {
    let file = std::fs::File::open(path)?;

    match format {
        FileFormat::Yaml => YamlParser::new().parse(file),
        FileFormat::Json => JsonParser::new().parse(file),
        FileFormat::Toml => TomlParser::new().parse(file),
        FileFormat::Markdown => {
            Err(ParseError::TypeConversion(
                "Markdown cannot be parsed to arbitrary type".into()
            ))
        }
    }
}
```

---

## 案例 3：缓存系统

一个支持 TTL 和 LRU 淘汰的缓存系统。

```rust
use std::collections::HashMap;
use std::hash::Hash;
use std::sync::{Arc, RwLock};
use std::time::{Duration, Instant};

pub struct Cache<K, V> {
    inner: Arc<RwLock<CacheInner<K, V>>>,
    max_size: usize,
    default_ttl: Duration,
}

struct CacheInner<K, V> {
    entries: HashMap<K, CacheEntry<V>>,
    access_order: Vec<K>,
}

struct CacheEntry<V> {
    value: V,
    expires_at: Instant,
    last_accessed: Instant,
}

impl<K, V> Cache<K, V>
where
    K: Eq + Hash + Clone,
    V: Clone,
{
    pub fn new(max_size: usize, default_ttl: Duration) -> Self {
        Cache {
            inner: Arc::new(RwLock::new(CacheInner {
                entries: HashMap::new(),
                access_order: Vec::new(),
            })),
            max_size,
            default_ttl,
        }
    }

    pub fn get(&self, key: &K) -> Option<V> {
        let mut inner = self.inner.write().ok()?;

        if let Some(entry) = inner.entries.get_mut(key) {
            if entry.expires_at > Instant::now() {
                entry.last_accessed = Instant::now();
                self.update_access_order(&mut inner.access_order, key);
                return Some(entry.value.clone());
            } else {
                // 过期，移除
                inner.entries.remove(key);
                inner.access_order.retain(|k| k != key);
            }
        }

        None
    }

    pub fn insert(&self, key: K, value: V) {
        self.insert_with_ttl(key, value, self.default_ttl);
    }

    pub fn insert_with_ttl(&self, key: K, value: V, ttl: Duration) {
        let mut inner = self.inner.write().unwrap();

        // 如果已满，淘汰最久未访问的
        while inner.entries.len() >= self.max_size {
            if let Some(oldest_key) = inner.access_order.first().cloned() {
                inner.entries.remove(&oldest_key);
                inner.access_order.remove(0);
            } else {
                break;
            }
        }

        let now = Instant::now();
        inner.entries.insert(
            key.clone(),
            CacheEntry {
                value,
                expires_at: now + ttl,
                last_accessed: now,
            },
        );
        inner.access_order.push(key);
    }

    pub fn remove(&self, key: &K) -> Option<V> {
        let mut inner = self.inner.write().ok()?;

        if let Some(entry) = inner.entries.remove(key) {
            inner.access_order.retain(|k| k != key);
            Some(entry.value)
        } else {
            None
        }
    }

    pub fn clear(&self) {
        if let Ok(mut inner) = self.inner.write() {
            inner.entries.clear();
            inner.access_order.clear();
        }
    }

    pub fn len(&self) -> usize {
        self.inner.read().map(|i| i.entries.len()).unwrap_or(0)
    }

    pub fn cleanup_expired(&self) {
        if let Ok(mut inner) = self.inner.write() {
            let now = Instant::now();
            let expired_keys: Vec<K> = inner
                .entries
                .iter()
                .filter(|(_, entry)| entry.expires_at <= now)
                .map(|(k, _)| k.clone())
                .collect();

            for key in expired_keys {
                inner.entries.remove(&key);
                inner.access_order.retain(|k| k != &key);
            }
        }
    }

    fn update_access_order(&self, order: &mut Vec<K>, key: &K) {
        order.retain(|k| k != key);
        order.push(key.clone());
    }
}

// 使用示例
fn main() {
    let cache: Cache<String, i32> = Cache::new(100, Duration::from_secs(60));

    // 插入
    cache.insert("key1".to_string(), 42);
    cache.insert_with_ttl("key2".to_string(), 100, Duration::from_secs(10));

    // 获取
    if let Some(value) = cache.get(&"key1".to_string()) {
        println!("Got: {}", value);
    }

    // 定期清理过期项
    std::thread::spawn(move || {
        loop {
            std::thread::sleep(Duration::from_secs(10));
            cache.cleanup_expired();
        }
    });
}
```

---

## 案例 4：事件系统

一个类型安全的事件发布/订阅系统。

```rust
use std::any::{Any, TypeId};
use std::collections::HashMap;
use std::sync::{Arc, RwLock};

// 事件 trait
pub trait Event: Send + Sync + 'static {}

// 为所有满足条件的类型自动实现
impl<T: Send + Sync + 'static> Event for T {}

// 事件处理器
type Handler<E> = Arc<dyn Fn(&E) + Send + Sync>;
type AnyHandler = Arc<dyn Fn(&dyn Any) + Send + Sync>;

pub struct EventBus {
    handlers: Arc<RwLock<HashMap<TypeId, Vec<AnyHandler>>>>,
}

impl EventBus {
    pub fn new() -> Self {
        EventBus {
            handlers: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    pub fn subscribe<E: Event, F>(&self, handler: F)
    where
        F: Fn(&E) + Send + Sync + 'static,
    {
        let type_id = TypeId::of::<E>();
        let handler: AnyHandler = Arc::new(move |event: &dyn Any| {
            if let Some(e) = event.downcast_ref::<E>() {
                handler(e);
            }
        });

        let mut handlers = self.handlers.write().unwrap();
        handlers.entry(type_id).or_default().push(handler);
    }

    pub fn publish<E: Event>(&self, event: E) {
        let type_id = TypeId::of::<E>();

        if let Ok(handlers) = self.handlers.read() {
            if let Some(event_handlers) = handlers.get(&type_id) {
                for handler in event_handlers {
                    handler(&event as &dyn Any);
                }
            }
        }
    }
}

// 异步版本
pub struct AsyncEventBus {
    handlers: Arc<RwLock<HashMap<TypeId, Vec<AsyncHandler>>>>,
}

type AsyncHandler = Arc<
    dyn Fn(Arc<dyn Any + Send + Sync>) -> std::pin::Pin<Box<dyn std::future::Future<Output = ()> + Send>>
        + Send
        + Sync,
>;

impl AsyncEventBus {
    pub fn new() -> Self {
        AsyncEventBus {
            handlers: Arc::new(RwLock::new(HashMap::new())),
        }
    }

    pub fn subscribe<E, F, Fut>(&self, handler: F)
    where
        E: Event,
        F: Fn(Arc<E>) -> Fut + Send + Sync + 'static,
        Fut: std::future::Future<Output = ()> + Send + 'static,
    {
        let type_id = TypeId::of::<E>();
        let handler: AsyncHandler = Arc::new(move |event: Arc<dyn Any + Send + Sync>| {
            let event = event.downcast::<E>().ok();
            let handler = handler.clone();
            Box::pin(async move {
                if let Some(e) = event {
                    handler(e).await;
                }
            }) as std::pin::Pin<Box<dyn std::future::Future<Output = ()> + Send>>
        });

        let mut handlers = self.handlers.write().unwrap();
        handlers.entry(type_id).or_default().push(handler);
    }

    pub async fn publish<E: Event>(&self, event: E) {
        let type_id = TypeId::of::<E>();
        let event: Arc<dyn Any + Send + Sync> = Arc::new(event);

        let handlers = {
            let handlers = self.handlers.read().unwrap();
            handlers.get(&type_id).cloned()
        };

        if let Some(event_handlers) = handlers {
            let futures: Vec<_> = event_handlers
                .iter()
                .map(|handler| handler(Arc::clone(&event)))
                .collect();

            futures::future::join_all(futures).await;
        }
    }
}

// 使用示例
#[derive(Debug, Clone)]
struct UserCreated {
    user_id: String,
    email: String,
}

#[derive(Debug, Clone)]
struct OrderPlaced {
    order_id: String,
    user_id: String,
    amount: f64,
}

fn main() {
    let bus = EventBus::new();

    // 订阅事件
    bus.subscribe::<UserCreated, _>(|event| {
        println!("User created: {} ({})", event.user_id, event.email);
    });

    bus.subscribe::<OrderPlaced, _>(|event| {
        println!("Order placed: {} for ${}", event.order_id, event.amount);
    });

    // 发布事件
    bus.publish(UserCreated {
        user_id: "user-1".to_string(),
        email: "user@example.com".to_string(),
    });

    bus.publish(OrderPlaced {
        order_id: "order-1".to_string(),
        user_id: "user-1".to_string(),
        amount: 99.99,
    });
}
```

---

## 案例 5：HTTP 客户端

一个带重试、超时和连接池的 HTTP 客户端。

```rust
use reqwest::{Client, Response, StatusCode};
use std::time::Duration;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum HttpError {
    #[error("Request failed: {0}")]
    Request(#[from] reqwest::Error),

    #[error("Timeout after {0:?}")]
    Timeout(Duration),

    #[error("Max retries ({0}) exceeded")]
    MaxRetries(usize),

    #[error("Rate limited, retry after {0} seconds")]
    RateLimited(u64),

    #[error("Server error: {0}")]
    Server(StatusCode),
}

pub struct HttpClient {
    client: Client,
    config: ClientConfig,
}

#[derive(Clone)]
pub struct ClientConfig {
    pub timeout: Duration,
    pub max_retries: usize,
    pub retry_delay: Duration,
    pub base_url: Option<String>,
}

impl Default for ClientConfig {
    fn default() -> Self {
        ClientConfig {
            timeout: Duration::from_secs(30),
            max_retries: 3,
            retry_delay: Duration::from_secs(1),
            base_url: None,
        }
    }
}

impl HttpClient {
    pub fn new(config: ClientConfig) -> Result<Self, HttpError> {
        let client = Client::builder()
            .timeout(config.timeout)
            .pool_max_idle_per_host(10)
            .build()?;

        Ok(HttpClient { client, config })
    }

    pub async fn get(&self, url: &str) -> Result<Response, HttpError> {
        self.request(reqwest::Method::GET, url, None).await
    }

    pub async fn post<T: serde::Serialize>(
        &self,
        url: &str,
        body: &T,
    ) -> Result<Response, HttpError> {
        let body = serde_json::to_string(body).map_err(|e| {
            HttpError::Request(reqwest::Error::from(std::io::Error::new(
                std::io::ErrorKind::InvalidData,
                e,
            )))
        })?;
        self.request(reqwest::Method::POST, url, Some(body)).await
    }

    async fn request(
        &self,
        method: reqwest::Method,
        url: &str,
        body: Option<String>,
    ) -> Result<Response, HttpError> {
        let full_url = if let Some(base) = &self.config.base_url {
            format!("{}{}", base, url)
        } else {
            url.to_string()
        };

        let mut attempts = 0;
        let mut last_error = None;

        while attempts < self.config.max_retries {
            attempts += 1;

            let mut request = self.client.request(method.clone(), &full_url);

            if let Some(ref body) = body {
                request = request
                    .header("Content-Type", "application/json")
                    .body(body.clone());
            }

            match request.send().await {
                Ok(response) => {
                    let status = response.status();

                    // 成功
                    if status.is_success() {
                        return Ok(response);
                    }

                    // 可重试的错误
                    if status == StatusCode::TOO_MANY_REQUESTS {
                        let retry_after = response
                            .headers()
                            .get("Retry-After")
                            .and_then(|v| v.to_str().ok())
                            .and_then(|s| s.parse().ok())
                            .unwrap_or(60);

                        if attempts < self.config.max_retries {
                            tokio::time::sleep(Duration::from_secs(retry_after)).await;
                            continue;
                        }
                        return Err(HttpError::RateLimited(retry_after));
                    }

                    if status.is_server_error() {
                        if attempts < self.config.max_retries {
                            tokio::time::sleep(self.config.retry_delay * attempts as u32).await;
                            continue;
                        }
                        return Err(HttpError::Server(status));
                    }

                    // 不可重试的错误（4xx）
                    return Ok(response);
                }
                Err(e) => {
                    last_error = Some(e);

                    if attempts < self.config.max_retries {
                        tokio::time::sleep(self.config.retry_delay * attempts as u32).await;
                    }
                }
            }
        }

        Err(last_error
            .map(HttpError::Request)
            .unwrap_or(HttpError::MaxRetries(self.config.max_retries)))
    }
}

// Builder 模式
pub struct HttpClientBuilder {
    config: ClientConfig,
}

impl HttpClientBuilder {
    pub fn new() -> Self {
        HttpClientBuilder {
            config: ClientConfig::default(),
        }
    }

    pub fn timeout(mut self, timeout: Duration) -> Self {
        self.config.timeout = timeout;
        self
    }

    pub fn max_retries(mut self, max_retries: usize) -> Self {
        self.config.max_retries = max_retries;
        self
    }

    pub fn retry_delay(mut self, delay: Duration) -> Self {
        self.config.retry_delay = delay;
        self
    }

    pub fn base_url(mut self, url: impl Into<String>) -> Self {
        self.config.base_url = Some(url.into());
        self
    }

    pub fn build(self) -> Result<HttpClient, HttpError> {
        HttpClient::new(self.config)
    }
}

// 使用
#[tokio::main]
async fn main() -> Result<(), HttpError> {
    let client = HttpClientBuilder::new()
        .base_url("https://api.example.com")
        .timeout(Duration::from_secs(10))
        .max_retries(3)
        .build()?;

    let response = client.get("/users").await?;
    println!("Status: {}", response.status());

    Ok(())
}
```

---

## 案例 6：配置管理

一个支持多来源、层叠覆盖的配置系统。

```rust
use serde::de::DeserializeOwned;
use std::collections::HashMap;
use std::path::Path;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ConfigError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error: {0}")]
    Parse(String),

    #[error("Missing required config: {0}")]
    Missing(String),

    #[error("Invalid value for {key}: {message}")]
    Invalid { key: String, message: String },
}

pub struct ConfigBuilder {
    layers: Vec<ConfigLayer>,
}

enum ConfigLayer {
    File(String),
    Env(String),
    Values(HashMap<String, serde_json::Value>),
}

impl ConfigBuilder {
    pub fn new() -> Self {
        ConfigBuilder { layers: Vec::new() }
    }

    /// 添加配置文件
    pub fn add_file(mut self, path: impl Into<String>) -> Self {
        self.layers.push(ConfigLayer::File(path.into()));
        self
    }

    /// 添加环境变量前缀
    pub fn add_env(mut self, prefix: impl Into<String>) -> Self {
        self.layers.push(ConfigLayer::Env(prefix.into()));
        self
    }

    /// 添加默认值
    pub fn add_default<V: serde::Serialize>(mut self, key: &str, value: V) -> Self {
        let value = serde_json::to_value(value).unwrap();
        if let Some(ConfigLayer::Values(map)) = self.layers.last_mut() {
            map.insert(key.to_string(), value);
        } else {
            let mut map = HashMap::new();
            map.insert(key.to_string(), value);
            self.layers.push(ConfigLayer::Values(map));
        }
        self
    }

    /// 构建配置
    pub fn build<T: DeserializeOwned>(self) -> Result<T, ConfigError> {
        let mut merged = serde_json::Map::new();

        for layer in self.layers {
            match layer {
                ConfigLayer::File(path) => {
                    let content = std::fs::read_to_string(&path)?;
                    let values: serde_json::Value = if path.ends_with(".yaml")
                        || path.ends_with(".yml")
                    {
                        serde_yaml::from_str(&content)
                            .map_err(|e| ConfigError::Parse(e.to_string()))?
                    } else if path.ends_with(".toml") {
                        toml::from_str(&content)
                            .map_err(|e| ConfigError::Parse(e.to_string()))?
                    } else {
                        serde_json::from_str(&content)
                            .map_err(|e| ConfigError::Parse(e.to_string()))?
                    };

                    if let serde_json::Value::Object(map) = values {
                        Self::merge(&mut merged, map);
                    }
                }
                ConfigLayer::Env(prefix) => {
                    for (key, value) in std::env::vars() {
                        if key.starts_with(&prefix) {
                            let config_key = key
                                .strip_prefix(&prefix)
                                .unwrap()
                                .strip_prefix('_')
                                .unwrap_or("")
                                .to_lowercase()
                                .replace('_', ".");

                            Self::set_nested(&mut merged, &config_key, value.into());
                        }
                    }
                }
                ConfigLayer::Values(values) => {
                    for (key, value) in values {
                        Self::set_nested(&mut merged, &key, value);
                    }
                }
            }
        }

        serde_json::from_value(serde_json::Value::Object(merged))
            .map_err(|e| ConfigError::Parse(e.to_string()))
    }

    fn merge(base: &mut serde_json::Map<String, serde_json::Value>, overlay: serde_json::Map<String, serde_json::Value>) {
        for (key, value) in overlay {
            match (base.get_mut(&key), value) {
                (Some(serde_json::Value::Object(base_map)), serde_json::Value::Object(overlay_map)) => {
                    Self::merge(base_map, overlay_map);
                }
                (_, value) => {
                    base.insert(key, value);
                }
            }
        }
    }

    fn set_nested(map: &mut serde_json::Map<String, serde_json::Value>, path: &str, value: serde_json::Value) {
        let parts: Vec<&str> = path.split('.').collect();

        if parts.len() == 1 {
            map.insert(parts[0].to_string(), value);
            return;
        }

        let first = parts[0];
        let rest = parts[1..].join(".");

        let entry = map
            .entry(first.to_string())
            .or_insert_with(|| serde_json::Value::Object(serde_json::Map::new()));

        if let serde_json::Value::Object(nested) = entry {
            Self::set_nested(nested, &rest, value);
        }
    }
}

// 配置结构体
#[derive(Debug, serde::Deserialize)]
pub struct AppConfig {
    pub server: ServerConfig,
    pub database: DatabaseConfig,
    pub logging: LoggingConfig,
}

#[derive(Debug, serde::Deserialize)]
pub struct ServerConfig {
    pub host: String,
    pub port: u16,
    #[serde(default)]
    pub workers: usize,
}

#[derive(Debug, serde::Deserialize)]
pub struct DatabaseConfig {
    pub url: String,
    #[serde(default = "default_pool_size")]
    pub pool_size: usize,
}

fn default_pool_size() -> usize {
    10
}

#[derive(Debug, serde::Deserialize)]
pub struct LoggingConfig {
    pub level: String,
    #[serde(default)]
    pub file: Option<String>,
}

// 使用
fn main() -> Result<(), ConfigError> {
    let config: AppConfig = ConfigBuilder::new()
        // 默认值（最低优先级）
        .add_default("server.host", "localhost")
        .add_default("server.port", 8080)
        .add_default("logging.level", "info")
        // 配置文件
        .add_file("config.yaml")
        // 环境变量（最高优先级）
        .add_env("APP")
        .build()?;

    println!("{:#?}", config);
    Ok(())
}
```

---

## 案例 7：命令系统

支持撤销/重做的命令系统。

```rust
use std::collections::VecDeque;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum CommandError {
    #[error("Validation failed: {0}")]
    Validation(String),

    #[error("Execution failed: {0}")]
    Execution(String),

    #[error("Nothing to undo")]
    NothingToUndo,

    #[error("Nothing to redo")]
    NothingToRedo,
}

// 命令 trait
pub trait Command: std::fmt::Debug {
    type Context;
    type Result;

    fn execute(&mut self, ctx: &mut Self::Context) -> Result<Self::Result, CommandError>;
    fn undo(&mut self, ctx: &mut Self::Context) -> Result<(), CommandError>;
    fn description(&self) -> String;
}

// 命令执行器
pub struct CommandExecutor<C> {
    undo_stack: VecDeque<Box<dyn Command<Context = C, Result = ()>>>,
    redo_stack: VecDeque<Box<dyn Command<Context = C, Result = ()>>>,
    max_history: usize,
}

impl<C> CommandExecutor<C> {
    pub fn new(max_history: usize) -> Self {
        CommandExecutor {
            undo_stack: VecDeque::new(),
            redo_stack: VecDeque::new(),
            max_history,
        }
    }

    pub fn execute<Cmd>(&mut self, mut cmd: Cmd, ctx: &mut C) -> Result<Cmd::Result, CommandError>
    where
        Cmd: Command<Context = C> + 'static,
    {
        let result = cmd.execute(ctx)?;

        // 清空 redo 栈
        self.redo_stack.clear();

        // 如果是可撤销命令，添加到历史
        // （这里简化处理，实际可能需要 trait 标记）

        Ok(result)
    }

    pub fn execute_undoable(
        &mut self,
        mut cmd: Box<dyn Command<Context = C, Result = ()>>,
        ctx: &mut C,
    ) -> Result<(), CommandError> {
        cmd.execute(ctx)?;

        // 添加到撤销栈
        self.undo_stack.push_back(cmd);

        // 限制历史大小
        while self.undo_stack.len() > self.max_history {
            self.undo_stack.pop_front();
        }

        // 清空 redo 栈
        self.redo_stack.clear();

        Ok(())
    }

    pub fn undo(&mut self, ctx: &mut C) -> Result<(), CommandError> {
        let mut cmd = self.undo_stack.pop_back().ok_or(CommandError::NothingToUndo)?;
        cmd.undo(ctx)?;
        self.redo_stack.push_back(cmd);
        Ok(())
    }

    pub fn redo(&mut self, ctx: &mut C) -> Result<(), CommandError> {
        let mut cmd = self.redo_stack.pop_back().ok_or(CommandError::NothingToRedo)?;
        cmd.execute(ctx)?;
        self.undo_stack.push_back(cmd);
        Ok(())
    }

    pub fn can_undo(&self) -> bool {
        !self.undo_stack.is_empty()
    }

    pub fn can_redo(&self) -> bool {
        !self.redo_stack.is_empty()
    }

    pub fn undo_descriptions(&self) -> Vec<String> {
        self.undo_stack.iter().map(|c| c.description()).collect()
    }
}

// 示例：文本编辑器命令
#[derive(Debug)]
pub struct TextBuffer {
    content: String,
}

impl TextBuffer {
    pub fn new() -> Self {
        TextBuffer {
            content: String::new(),
        }
    }

    pub fn content(&self) -> &str {
        &self.content
    }
}

#[derive(Debug)]
pub struct InsertCommand {
    position: usize,
    text: String,
}

impl InsertCommand {
    pub fn new(position: usize, text: impl Into<String>) -> Self {
        InsertCommand {
            position,
            text: text.into(),
        }
    }
}

impl Command for InsertCommand {
    type Context = TextBuffer;
    type Result = ();

    fn execute(&mut self, ctx: &mut TextBuffer) -> Result<(), CommandError> {
        if self.position > ctx.content.len() {
            return Err(CommandError::Validation("Position out of bounds".into()));
        }
        ctx.content.insert_str(self.position, &self.text);
        Ok(())
    }

    fn undo(&mut self, ctx: &mut TextBuffer) -> Result<(), CommandError> {
        let end = self.position + self.text.len();
        ctx.content.replace_range(self.position..end, "");
        Ok(())
    }

    fn description(&self) -> String {
        format!("Insert '{}' at {}", self.text, self.position)
    }
}

#[derive(Debug)]
pub struct DeleteCommand {
    position: usize,
    length: usize,
    deleted_text: String,
}

impl DeleteCommand {
    pub fn new(position: usize, length: usize) -> Self {
        DeleteCommand {
            position,
            length,
            deleted_text: String::new(),
        }
    }
}

impl Command for DeleteCommand {
    type Context = TextBuffer;
    type Result = ();

    fn execute(&mut self, ctx: &mut TextBuffer) -> Result<(), CommandError> {
        let end = self.position + self.length;
        if end > ctx.content.len() {
            return Err(CommandError::Validation("Range out of bounds".into()));
        }

        self.deleted_text = ctx.content[self.position..end].to_string();
        ctx.content.replace_range(self.position..end, "");
        Ok(())
    }

    fn undo(&mut self, ctx: &mut TextBuffer) -> Result<(), CommandError> {
        ctx.content.insert_str(self.position, &self.deleted_text);
        Ok(())
    }

    fn description(&self) -> String {
        format!("Delete {} chars at {}", self.length, self.position)
    }
}

// 使用
fn main() -> Result<(), CommandError> {
    let mut buffer = TextBuffer::new();
    let mut executor: CommandExecutor<TextBuffer> = CommandExecutor::new(100);

    // 执行命令
    executor.execute_undoable(Box::new(InsertCommand::new(0, "Hello")), &mut buffer)?;
    println!("After insert: '{}'", buffer.content());

    executor.execute_undoable(Box::new(InsertCommand::new(5, " World")), &mut buffer)?;
    println!("After insert: '{}'", buffer.content());

    // 撤销
    executor.undo(&mut buffer)?;
    println!("After undo: '{}'", buffer.content());

    // 重做
    executor.redo(&mut buffer)?;
    println!("After redo: '{}'", buffer.content());

    Ok(())
}
```

---

## 案例 8：插件系统

动态加载和管理插件。

```rust
use std::collections::HashMap;
use std::sync::Arc;

// 插件 trait
pub trait Plugin: Send + Sync {
    fn name(&self) -> &str;
    fn version(&self) -> &str;
    fn init(&mut self, api: &dyn PluginApi) -> Result<(), PluginError>;
    fn shutdown(&mut self) -> Result<(), PluginError>;
}

// 插件 API
pub trait PluginApi: Send + Sync {
    fn register_command(&self, name: &str, handler: CommandHandler);
    fn log(&self, level: LogLevel, message: &str);
    fn get_config(&self, key: &str) -> Option<String>;
}

pub type CommandHandler = Arc<dyn Fn(&[&str]) -> Result<String, String> + Send + Sync>;

#[derive(Debug, Clone, Copy)]
pub enum LogLevel {
    Debug,
    Info,
    Warn,
    Error,
}

#[derive(Debug, thiserror::Error)]
pub enum PluginError {
    #[error("Plugin initialization failed: {0}")]
    InitFailed(String),

    #[error("Plugin not found: {0}")]
    NotFound(String),

    #[error("Plugin already loaded: {0}")]
    AlreadyLoaded(String),
}

// 插件管理器
pub struct PluginManager {
    plugins: HashMap<String, Box<dyn Plugin>>,
    api: Arc<PluginApiImpl>,
}

struct PluginApiImpl {
    commands: std::sync::RwLock<HashMap<String, CommandHandler>>,
    config: HashMap<String, String>,
}

impl PluginApi for PluginApiImpl {
    fn register_command(&self, name: &str, handler: CommandHandler) {
        let mut commands = self.commands.write().unwrap();
        commands.insert(name.to_string(), handler);
    }

    fn log(&self, level: LogLevel, message: &str) {
        println!("[{:?}] {}", level, message);
    }

    fn get_config(&self, key: &str) -> Option<String> {
        self.config.get(key).cloned()
    }
}

impl PluginManager {
    pub fn new(config: HashMap<String, String>) -> Self {
        PluginManager {
            plugins: HashMap::new(),
            api: Arc::new(PluginApiImpl {
                commands: std::sync::RwLock::new(HashMap::new()),
                config,
            }),
        }
    }

    pub fn load(&mut self, mut plugin: Box<dyn Plugin>) -> Result<(), PluginError> {
        let name = plugin.name().to_string();

        if self.plugins.contains_key(&name) {
            return Err(PluginError::AlreadyLoaded(name));
        }

        plugin.init(self.api.as_ref())?;
        self.plugins.insert(name, plugin);
        Ok(())
    }

    pub fn unload(&mut self, name: &str) -> Result<(), PluginError> {
        let mut plugin = self
            .plugins
            .remove(name)
            .ok_or_else(|| PluginError::NotFound(name.to_string()))?;

        plugin.shutdown()?;
        Ok(())
    }

    pub fn execute_command(&self, name: &str, args: &[&str]) -> Result<String, String> {
        let commands = self.api.commands.read().unwrap();
        let handler = commands
            .get(name)
            .ok_or_else(|| format!("Command not found: {}", name))?;
        handler(args)
    }

    pub fn list_plugins(&self) -> Vec<(&str, &str)> {
        self.plugins
            .values()
            .map(|p| (p.name(), p.version()))
            .collect()
    }

    pub fn shutdown_all(&mut self) {
        for (_, mut plugin) in self.plugins.drain() {
            if let Err(e) = plugin.shutdown() {
                eprintln!("Error shutting down plugin: {}", e);
            }
        }
    }
}

// 示例插件
pub struct HelloPlugin;

impl Plugin for HelloPlugin {
    fn name(&self) -> &str {
        "hello"
    }

    fn version(&self) -> &str {
        "1.0.0"
    }

    fn init(&mut self, api: &dyn PluginApi) -> Result<(), PluginError> {
        api.log(LogLevel::Info, "Hello plugin initializing...");

        api.register_command(
            "hello",
            Arc::new(|args| {
                let name = args.first().unwrap_or(&"World");
                Ok(format!("Hello, {}!", name))
            }),
        );

        api.register_command(
            "greet",
            Arc::new(|args| {
                if args.is_empty() {
                    return Err("Usage: greet <name>".to_string());
                }
                Ok(format!("Greetings, {}!", args[0]))
            }),
        );

        Ok(())
    }

    fn shutdown(&mut self) -> Result<(), PluginError> {
        println!("Hello plugin shutting down...");
        Ok(())
    }
}

// 使用
fn main() -> Result<(), PluginError> {
    let mut config = HashMap::new();
    config.insert("greeting.prefix".to_string(), "Dear".to_string());

    let mut manager = PluginManager::new(config);

    // 加载插件
    manager.load(Box::new(HelloPlugin))?;

    // 列出插件
    for (name, version) in manager.list_plugins() {
        println!("Plugin: {} v{}", name, version);
    }

    // 执行命令
    match manager.execute_command("hello", &["Rust"]) {
        Ok(result) => println!("{}", result),
        Err(e) => eprintln!("Error: {}", e),
    }

    // 关闭
    manager.shutdown_all();

    Ok(())
}
```

---

## 总结

这些案例展示了 Rust 在实际项目中的应用：

1. **CLI 应用**：clap + 模块化 + 错误处理
2. **文件解析**：trait + 泛型 + 策略模式
3. **缓存系统**：智能指针 + 并发 + TTL
4. **事件系统**：trait 对象 + Any + 类型安全
5. **HTTP 客户端**：async + 重试 + Builder
6. **配置管理**：层叠覆盖 + serde
7. **命令系统**：撤销/重做 + trait
8. **插件系统**：动态加载 + API 设计

---

*上一章：[09-pitfalls.md](09-pitfalls.md) | 返回：[00-index.md](00-index.md)*
