# Rust 教程 - 为 TypeScript/函数式编程开发者定制

> 本教程专为熟悉 TypeScript/React 并有 Haskell/OCaml 背景的开发者设计
>
> 目标：快速掌握 Rust，能够理解和贡献 lumenium 项目

## 教程目录

| 文件 | 主题 | 难度 | 预计时间 |
|------|------|------|---------|
| [01-basics.md](01-basics.md) | 基础语法和类型 | ⭐ | 2-3小时 |
| [02-ownership.md](02-ownership.md) | 所有权、借用、生命周期 | ⭐⭐⭐ | 4-6小时 |
| [03-types-enums.md](03-types-enums.md) | 类型系统、枚举、Option/Result | ⭐⭐ | 3-4小时 |
| [04-error-handling.md](04-error-handling.md) | 错误处理深入 | ⭐⭐ | 2-3小时 |
| [05-smart-pointers.md](05-smart-pointers.md) | 智能指针和内存管理 | ⭐⭐⭐ | 4-5小时 |
| [06-traits-generics.md](06-traits-generics.md) | Trait 和泛型 | ⭐⭐⭐ | 4-5小时 |
| [07-concurrency.md](07-concurrency.md) | 并发和异步 | ⭐⭐⭐ | 4-5小时 |
| [08-common-patterns.md](08-common-patterns.md) | 常见模式和最佳实践 | ⭐⭐ | 3-4小时 |
| [09-pitfalls.md](09-pitfalls.md) | 常见陷阱汇总 | ⭐⭐ | 2-3小时 |
| [10-case-studies.md](10-case-studies.md) | 实战案例研究 | ⭐⭐⭐ | 4-6小时 |
| [11-gpui-basics.md](11-gpui-basics.md) | GPUI 框架基础 | ⭐⭐⭐ | 4-5小时 |
| [12-gpui-components.md](12-gpui-components.md) | gpui-component 组件库 | ⭐⭐⭐ | 4-5小时 |

## 学习路径建议

### 快速入门路径（2-3天）

如果你急需开始贡献代码：

```
01-basics.md → 02-ownership.md (重点) → 03-types-enums.md → 09-pitfalls.md
```

### 系统学习路径（1-2周）

如果你有时间系统学习：

```
Week 1:
  Day 1: 01-basics.md
  Day 2-3: 02-ownership.md (最重要！反复理解)
  Day 4: 03-types-enums.md
  Day 5: 04-error-handling.md

Week 2:
  Day 1-2: 05-smart-pointers.md
  Day 3-4: 06-traits-generics.md
  Day 5: 07-concurrency.md
  Day 6: 08-common-patterns.md + 09-pitfalls.md
  Day 7: 10-case-studies.md

Week 3 (GUI 开发):
  Day 1-2: 11-gpui-basics.md
  Day 3-4: 12-gpui-components.md
```

### GPUI 学习路径

如果你要开发 GPUI 桌面应用：

```
前置知识:
  01-basics.md → 02-ownership.md → 06-traits-generics.md

GPUI 框架:
  11-gpui-basics.md → 12-gpui-components.md
```

### 按需学习路径

遇到具体问题时查阅：

- **编译器报 "value moved" 错误** → [02-ownership.md](02-ownership.md)
- **不知道用 `&str` 还是 `String`** → [02-ownership.md](02-ownership.md)
- **`Option` 和 `Result` 用法** → [03-types-enums.md](03-types-enums.md)
- **`?` 操作符报错** → [04-error-handling.md](04-error-handling.md)
- **`Rc` vs `Arc` vs `Box`** → [05-smart-pointers.md](05-smart-pointers.md)
- **怎么写泛型函数** → [06-traits-generics.md](06-traits-generics.md)
- **线程和异步** → [07-concurrency.md](07-concurrency.md)
- **GPUI 组件和状态管理** → [11-gpui-basics.md](11-gpui-basics.md)
- **GPUI 表单、布局、Dock** → [12-gpui-components.md](12-gpui-components.md)

## 核心概念速查

### Rust vs TypeScript 概念映射

| TypeScript | Rust | 说明 |
|------------|------|------|
| `let` | `let mut` | TS let 可变，Rust 默认不可变 |
| `const` | `let` | TS const 浅不可变，Rust let 深不可变 |
| `string` | `String` / `&str` | Rust 区分所有权和借用 |
| `number` | `i32`, `f64`, etc. | Rust 区分整数类型 |
| `null` / `undefined` | `Option<T>` | Rust 无空值，用 Option |
| `throw` / `try-catch` | `Result<T, E>` / `?` | Rust 无异常，用 Result |
| `interface` | `trait` | 类似但 Rust trait 更强大 |
| `class` | `struct` + `impl` | Rust 无类，用结构体 + 实现 |
| `extends` | trait bounds | Rust 用 trait 约束 |
| GC | Ownership | Rust 无 GC，编译时内存管理 |

### 关键语法速查

```rust
// 变量
let x = 5;           // 不可变
let mut y = 5;       // 可变
const Z: i32 = 5;    // 编译时常量

// 函数
fn add(a: i32, b: i32) -> i32 {
    a + b  // 无分号 = 返回值
}

// 引用
let s = String::from("hello");
let r = &s;          // 不可变借用
let r = &mut s;      // 可变借用

// Option
let x: Option<i32> = Some(5);
let y: Option<i32> = None;
let val = x.unwrap_or(0);

// Result
fn may_fail() -> Result<i32, Error> {
    Ok(42)
    // or Err(error)
}
let val = may_fail()?;  // 传播错误

// 模式匹配
match value {
    Some(x) => println!("{}", x),
    None => println!("nothing"),
}

// if let
if let Some(x) = option_value {
    println!("{}", x);
}
```

## 常用 Cargo 命令

```bash
# 项目管理
cargo new my_project      # 创建新项目
cargo build               # 构建 (debug)
cargo build --release     # 构建 (release)
cargo run                 # 运行
cargo check               # 快速检查 (不生成二进制)

# 测试
cargo test                # 运行所有测试
cargo test test_name      # 运行特定测试
cargo test -- --nocapture # 显示 println! 输出

# 代码质量
cargo fmt                 # 格式化代码
cargo clippy              # lint 检查
cargo doc --open          # 生成文档

# 依赖管理
cargo update              # 更新依赖
cargo tree                # 查看依赖树
```

## 推荐工具

- **IDE**: VS Code + rust-analyzer 或 RustRover
- **调试**: CodeLLDB (VS Code 扩展)
- **性能**: `cargo flamegraph`, `perf`
- **测试**: `cargo-tarpaulin` (覆盖率)
- **宏展开**: `cargo expand`

## 学习资源

### Rust 基础

- [The Rust Book](https://doc.rust-lang.org/book/) - 官方教程（必读）
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - 示例学习
- [Rustlings](https://github.com/rust-lang/rustlings) - 交互式练习
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) - API 设计指南
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/) - 高级/Unsafe Rust

### GPUI 相关

- [Zed Editor 源码](https://github.com/zed-industries/zed) - GPUI 实际应用
- [gpui-component](https://github.com/longbridge/gpui-component) - UI 组件库
- [GPUI 示例](https://github.com/longbridge/gpui-component/tree/main/crates/story) - 组件示例

---

*教程创建时间: 2026-02-13*
*适用 Rust 版本: 2021 edition*
