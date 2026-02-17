# GPUI 教程 - 为 React 开发者定制

> 本教程专为熟悉 React 的开发者设计，帮助你快速理解 GPUI 的核心概念
>
> GPUI 是 Zed 编辑器使用的 GPU 加速 UI 框架，性能极强，适合构建桌面应用

## 目录

- [核心概念对比](#核心概念对比)
- [Day 1: Hello World](#day-1-hello-world)
- [Day 2: 组件和状态](#day-2-组件和状态)
- [Day 3: 事件处理](#day-3-事件处理)
- [Day 4: 上下文系统](#day-4-上下文系统)
- [Day 5: 异步和副作用](#day-5-异步和副作用)
- [Day 6: Actions 和快捷键](#day-6-actions-和快捷键)
- [Day 7: 全局状态](#day-7-全局状态)
- [Day 8: 性能优化](#day-8-性能优化)
- [常见模式](#常见模式)

---

## 核心概念对比

### GPUI vs React

| 概念 | React | GPUI |
|------|-------|------|
| 组件 | `function Component()` | `impl Render for MyView` |
| State | `useState()` | `cx.new(\|_\| State)` 或结构体字段 |
| Props | 函数参数 | 结构体字段或 `new()` 参数 |
| Effects | `useEffect()` | `cx.spawn(\|..\| async {})` |
| Context | `useContext()` | `cx.global::<T>()` |
| Events | `onClick={...}` | `.on_click(\|_, _, _\| ...)` |
| Render | `return <div>...</div>` | `.child(div())` |
| Ref | `useRef()` | `Entity<T>`, `FocusHandle` |
| Memo | `useMemo()` | 无需要（Rust 编译优化） |
| Callback | `useCallback()` | 闭包（自动捕获） |

### 关键差异

1. **无虚拟 DOM**: GPUI 直接渲染到 GPU，不使用虚拟 DOM
2. **静态类型**: Rust 的类型系统在编译时检查所有类型
3. **所有权模型**: 不需要担心内存泄漏，Rust 自动管理
4. **GPU 加速**: 所有渲染都在 GPU 上进行，性能极佳
5. **命令式 + 声明式**: 可以混合使用两种风格

---

## Day 1: Hello World

### React 版本

```tsx
function HelloWorld() {
  return (
    <div className="container">
      <h1>Hello, World!</h1>
      <button onClick={() => console.log("Clicked!")}>
        Click Me
      </button>
    </div>
  );
}

ReactDOM.render(<HelloWorld />, document.getElementById('root'));
```

### GPUI 版本

```rust
use gpui::*;

// 1. 定义组件结构体
pub struct HelloWorld;

// 2. 实现 Render trait（类似 React 的 render 函数）
impl Render for HelloWorld {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .items_center()
            .justify_center()
            .size_full()
            .child("Hello, World!")
            .child(
                div()
                    .on_click(|_event, _window, _cx| {
                        println!("Clicked!");
                    })
                    .child("Click Me")
            )
    }
}

// 3. 主函数（应用入口）
fn main() {
    let app = Application::new();

    app.run(move |cx| {
        cx.spawn(async move |cx| {
            cx.open_window(WindowOptions::default(), |window, cx| {
                // 创建 view（类似 React 组件实例）
                cx.new(|_| HelloWorld)
            })?;
            Ok::<_, anyhow::Error>(())
        })
        .detach();
    });
}
```

### 对比分析

| 特性 | React | GPUI |
|------|-------|------|
| 组件定义 | 函数 | 结构体 + Render trait |
| 渲染方法 | JSX | Builder 模式链式调用 |
| 事件处理 | 属性 `onClick={...}` | 方法 `.on_click(\|...\| {})` |
| 样式 | className + CSS | 内联样式方法 `.flex()`, `.gap_2()` |
| 挂载 | `ReactDOM.render()` | `cx.open_window()` |

### 关键概念

1. **`div()`**: 创建一个 `<div>` 元素（类似 React 的 JSX）
2. **`.child(...)`**: 添加子元素（类似 React 的 `children`）
3. **Builder 模式**: 链式调用设置属性（类似 Tailwind CSS）
4. **`Context<Self>`**: 类似 React 的组件上下文，用于状态更新

---

## Day 2: 组件和状态

### 2.1 有状态组件

**React 版本**

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**GPUI 版本**

```rust
use gpui::*;

pub struct Counter {
    count: i32,
}

impl Counter {
    pub fn new() -> Self {
        Self { count: 0 }
    }

    fn increment(&mut self, _window: &mut Window, cx: &mut Context<Self>) {
        self.count += 1;
        cx.notify();  // 触发重新渲染（类似 React 的 setState）
    }
}

impl Render for Counter {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .gap_2()
            .child(format!("Count: {}", self.count))
            .child(
                div()
                    .on_click(cx.listener(Self::increment))
                    .child("Increment")
            )
    }
}
```

### 对比要点

1. **状态存储**:
   - React: `useState()` hook
   - GPUI: 结构体字段 `count: i32`

2. **状态更新**:
   - React: `setCount(newValue)` 自动触发重渲染
   - GPUI: 直接修改 `self.count += 1`，然后调用 `cx.notify()` 触发重渲染

3. **事件监听器**:
   - React: 内联函数 `onClick={() => setCount(...)}`
   - GPUI: `cx.listener(Self::increment)` - 自动处理 `self` 和 `cx` 参数

### 2.2 Props（属性传递）

**React 版本**

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
}

function Button({ label, onClick }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>;
}

// 使用
<Button label="Click Me" onClick={() => console.log("Hi")} />
```

**GPUI 版本**

```rust
use gpui::*;

pub struct Button {
    label: String,
    on_click: Option<Box<dyn Fn(&mut Window, &mut App) + 'static>>,
}

impl Button {
    pub fn new(label: impl Into<String>) -> Self {
        Self {
            label: label.into(),
            on_click: None,
        }
    }

    pub fn on_click(mut self, handler: impl Fn(&mut Window, &mut App) + 'static) -> Self {
        self.on_click = Some(Box::new(handler));
        self
    }
}

impl RenderOnce for Button {
    fn render(self, _window: &mut Window, _cx: &mut App) -> impl IntoElement {
        div()
            .on_click(move |_event, window, cx| {
                if let Some(handler) = &self.on_click {
                    handler(window, cx);
                }
            })
            .child(self.label)
    }
}

// 使用
Button::new("Click Me")
    .on_click(|window, cx| {
        println!("Hi");
    })
```

### `RenderOnce` vs `Render`

| Trait | 用途 | 类似 React |
|-------|------|-----------|
| `RenderOnce` | 无状态组件，只渲染一次 | 纯函数组件（无 hooks） |
| `Render` | 有状态组件，可重新渲染 | 类组件或使用 useState 的函数组件 |

**何时使用**:
- `RenderOnce`: 按钮、标签、图标等简单 UI 元素
- `Render`: 需要状态管理的复杂组件

---

## Day 3: 事件处理

### 3.1 鼠标事件

**React 版本**

```tsx
function MouseTracker() {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  const handleMouseMove = (e: React.MouseEvent) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };

  return (
    <div onMouseMove={handleMouseMove}>
      Mouse: ({position.x}, {position.y})
    </div>
  );
}
```

**GPUI 版本**

```rust
use gpui::*;

pub struct MouseTracker {
    position: Point<Pixels>,
}

impl MouseTracker {
    pub fn new() -> Self {
        Self {
            position: Point::default(),
        }
    }

    fn handle_mouse_move(&mut self, event: &MouseMoveEvent, _window: &mut Window, cx: &mut Context<Self>) {
        self.position = event.position;
        cx.notify();
    }
}

impl Render for MouseTracker {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .size_full()
            .on_mouse_move(cx.listener(Self::handle_mouse_move))
            .child(format!("Mouse: ({:.0}, {:.0})", self.position.x, self.position.y))
    }
}
```

### 3.2 键盘事件

**React 版本**

```tsx
function KeyLogger() {
  const [lastKey, setLastKey] = useState('');

  return (
    <input
      onKeyDown={(e) => setLastKey(e.key)}
      placeholder="Press any key"
    />
  );
}
```

**GPUI 版本**

```rust
use gpui::*;

pub struct KeyLogger {
    last_key: String,
    focus_handle: FocusHandle,
}

impl KeyLogger {
    pub fn new(cx: &mut Context<Self>) -> Self {
        Self {
            last_key: String::new(),
            focus_handle: cx.focus_handle(),
        }
    }
}

impl Render for KeyLogger {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .track_focus(&self.focus_handle)
            .on_key_down(|event, _window, cx| {
                // 获取按键
                println!("Key: {:?}", event.keystroke);
            })
            .child(format!("Last key: {}", self.last_key))
    }
}
```

### 3.3 所有可用的事件

| 事件类型 | React | GPUI |
|---------|-------|------|
| 点击 | `onClick` | `.on_click()` |
| 双击 | `onDoubleClick` | - (需自己实现) |
| 鼠标移动 | `onMouseMove` | `.on_mouse_move()` |
| 鼠标进入 | `onMouseEnter` | - (使用 hover state) |
| 鼠标离开 | `onMouseLeave` | - (使用 hover state) |
| 按键 | `onKeyDown` | `.on_key_down()` |
| 焦点 | `onFocus` | `FocusHandle` + 事件 |
| 滚动 | `onScroll` | `.on_scroll()` |

---

## Day 4: 上下文系统

### 4.1 全局上下文

**React 版本**

```tsx
const ThemeContext = React.createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <ThemedButton />
    </ThemeContext.Provider>
  );
}

function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button>{theme} theme</button>;
}
```

**GPUI 版本**

```rust
use gpui::*;

// 1. 定义全局状态
#[derive(Clone)]
struct Theme {
    mode: String,
}

impl Global for Theme {}

// 2. 在应用初始化时设置
fn main() {
    let app = Application::new();

    app.run(move |cx| {
        // 设置全局状态
        cx.set_global(Theme {
            mode: "dark".to_string(),
        });

        cx.spawn(async move |cx| {
            cx.open_window(WindowOptions::default(), |window, cx| {
                cx.new(|_| ThemedButton)
            })?;
            Ok::<_, anyhow::Error>(())
        })
        .detach();
    });
}

// 3. 在组件中使用
pub struct ThemedButton;

impl Render for ThemedButton {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let theme = cx.global::<Theme>();
        div().child(format!("{} theme", theme.mode))
    }
}
```

### 4.2 Context 类型

GPUI 有三种不同的 Context 类型：

| Context | 用途 | 类似 React |
|---------|------|-----------|
| `App` | 全局应用上下文 | 无状态访问 |
| `Context<T>` | 特定 View 的上下文 | 组件实例上下文 |
| `AsyncApp` | 异步任务中的上下文 | 异步回调中的 context |

```rust
// App - 只读访问
impl Render for MyView {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // cx 可以降级为 App
        let theme = cx.global::<Theme>();  // ✅ 只读
        div()
    }
}

// Context<T> - 可读写
impl MyView {
    fn update_state(&mut self, window: &mut Window, cx: &mut Context<Self>) {
        self.value = 42;
        cx.notify();  // ✅ 触发重渲染
    }
}

// AsyncApp - 异步任务
cx.spawn(async move |mut cx| {
    // 在异步块中使用
    cx.update(|window, cx| {
        // 更新状态
    });
})
```

---

## Day 5: 异步和副作用

### 5.1 Effects (副作用)

**React 版本**

```tsx
function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);

  return <div>{user?.name || 'Loading...'}</div>;
}
```

**GPUI 版本**

```rust
use gpui::*;

pub struct UserProfile {
    user_id: u64,
    user_name: Option<String>,
}

impl UserProfile {
    pub fn new(user_id: u64, window: &mut Window, cx: &mut Context<Self>) -> Self {
        let mut this = Self {
            user_id,
            user_name: None,
        };

        // 启动异步任务（类似 useEffect）
        this.fetch_user(window, cx);
        this
    }

    fn fetch_user(&mut self, _window: &mut Window, cx: &mut Context<Self>) {
        let user_id = self.user_id;

        cx.spawn(async move |mut cx| {
            // 模拟 API 调用
            let name = format!("User {}", user_id);

            // 更新状态
            cx.update(|this: &mut Self, window, cx| {
                this.user_name = Some(name);
                cx.notify();
            })
        })
        .detach();
    }
}

impl Render for UserProfile {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div().child(
            self.user_name
                .as_ref()
                .map(|n| n.as_str())
                .unwrap_or("Loading...")
        )
    }
}
```

### 5.2 依赖更新

**React 版本**

```tsx
useEffect(() => {
  // 当 userId 改变时重新执行
  fetchUser(userId);
}, [userId]);
```

**GPUI 版本**

在 GPUI 中，没有自动的依赖追踪。你需要在状态变化时手动触发：

```rust
impl UserProfile {
    pub fn set_user_id(&mut self, user_id: u64, window: &mut Window, cx: &mut Context<Self>) {
        if self.user_id != user_id {
            self.user_id = user_id;
            self.user_name = None;
            self.fetch_user(window, cx);  // 手动重新获取
            cx.notify();
        }
    }
}
```

### 5.3 清理副作用

**React 版本**

```tsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log('tick');
  }, 1000);

  return () => clearInterval(timer);  // 清理
}, []);
```

**GPUI 版本**

GPUI 使用 Rust 的 Drop trait 自动清理：

```rust
use gpui::*;
use std::sync::Arc;
use parking_lot::Mutex;

pub struct Timer {
    // 当 Timer 被 drop 时，会自动取消
    _task: Task<()>,
}

impl Timer {
    pub fn new(cx: &mut Context<Self>) -> Self {
        let task = cx.spawn(async move |cx| {
            loop {
                println!("tick");
                cx.background_executor().timer(Duration::from_secs(1)).await;
            }
        });

        Self { _task: task }
    }
}

// 当 Timer 组件被销毁时，_task 会自动被 drop，任务停止
```

---

## Day 6: Actions 和快捷键

### 6.1 什么是 Actions？

Actions 是 GPUI 独有的概念，类似于 Redux 的 actions，但更强大：

- 可以绑定到键盘快捷键
- 可以通过菜单触发
- 可以在组件间传递
- 类型安全

**定义 Action**

```rust
use gpui::*;

// 1. 定义 action（类似 Redux action type）
actions!(
    editor,  // 命名空间
    [
        Undo,
        Redo,
        Cut,
        Copy,
        Paste,
    ]
);

// 2. 带参数的 action
#[derive(Clone, PartialEq, Debug)]
pub struct MoveCursor {
    pub direction: Direction,
}

impl_actions!(editor, [MoveCursor]);

#[derive(Clone, Copy, PartialEq)]
pub enum Direction {
    Up,
    Down,
    Left,
    Right,
}
```

### 6.2 处理 Actions

```rust
use gpui::*;

pub struct Editor {
    content: String,
    focus_handle: FocusHandle,
}

impl Editor {
    pub fn new(cx: &mut Context<Self>) -> Self {
        Self {
            content: String::new(),
            focus_handle: cx.focus_handle(),
        }
    }

    fn undo(&mut self, _: &Undo, _window: &mut Window, cx: &mut Context<Self>) {
        println!("Undo!");
        cx.notify();
    }

    fn redo(&mut self, _: &Redo, _window: &mut Window, cx: &mut Context<Self>) {
        println!("Redo!");
        cx.notify();
    }

    fn move_cursor(&mut self, action: &MoveCursor, _window: &mut Window, cx: &mut Context<Self>) {
        println!("Move cursor: {:?}", action.direction);
        cx.notify();
    }
}

impl Render for Editor {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .track_focus(&self.focus_handle)
            .on_action(cx.listener(Self::undo))
            .on_action(cx.listener(Self::redo))
            .on_action(cx.listener(Self::move_cursor))
            .child(&self.content)
    }
}
```

### 6.3 绑定快捷键

```rust
fn main() {
    let app = Application::new();

    app.run(move |cx| {
        // 绑定快捷键
        cx.bind_keys([
            KeyBinding::new("cmd-z", Undo, None),
            KeyBinding::new("cmd-shift-z", Redo, None),
            KeyBinding::new("up", MoveCursor { direction: Direction::Up }, None),
            KeyBinding::new("down", MoveCursor { direction: Direction::Down }, None),
        ]);

        // ... 其他初始化
    });
}
```

### 6.4 对比 React

React 没有内置的 actions 系统，通常使用：

```tsx
// React - 手动处理键盘事件
function Editor() {
  const handleKeyDown = (e: React.KeyboardEvent) => {
    if (e.metaKey && e.key === 'z') {
      if (e.shiftKey) {
        redo();
      } else {
        undo();
      }
    }
  };

  return <div onKeyDown={handleKeyDown}>...</div>;
}
```

GPUI 的 Actions 优势：
- 集中管理快捷键
- 可以在运行时更改
- 自动处理焦点和冒泡
- 类型安全

---

## Day 7: 全局状态

### 7.1 Global State

**React (使用 Redux)**

```tsx
// Redux
const store = createStore(reducer);

function Counter() {
  const count = useSelector(state => state.count);
  const dispatch = useDispatch();

  return (
    <button onClick={() => dispatch({ type: 'INCREMENT' })}>
      {count}
    </button>
  );
}
```

**GPUI**

```rust
use gpui::*;

// 1. 定义全局状态
#[derive(Clone)]
struct AppState {
    count: i32,
}

impl Global for AppState {}

// 2. 初始化
fn main() {
    let app = Application::new();

    app.run(move |cx| {
        cx.set_global(AppState { count: 0 });
        // ...
    });
}

// 3. 读取全局状态
pub struct Counter;

impl Render for Counter {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let state = cx.global::<AppState>();

        div()
            .on_click(|_, window, cx| {
                // 修改全局状态
                cx.update_global::<AppState, _>(|state, cx| {
                    state.count += 1;
                });
            })
            .child(format!("Count: {}", state.count))
    }
}
```

### 7.2 Entity (类似 Redux Store)

更复杂的场景，使用 `Entity<T>` 来管理共享状态：

```rust
use gpui::*;

// 1. 定义状态
pub struct AppStore {
    user: Option<User>,
    theme: Theme,
}

#[derive(Clone)]
pub struct User {
    name: String,
    id: u64,
}

impl AppStore {
    pub fn new() -> Self {
        Self {
            user: None,
            theme: Theme::Light,
        }
    }

    pub fn login(&mut self, user: User, cx: &mut Context<Self>) {
        self.user = Some(user);
        cx.notify();
    }

    pub fn logout(&mut self, cx: &mut Context<Self>) {
        self.user = None;
        cx.notify();
    }
}

// 2. 在组件中使用
pub struct UserProfile {
    store: Entity<AppStore>,
}

impl UserProfile {
    pub fn new(store: Entity<AppStore>) -> Self {
        Self { store }
    }
}

impl Render for UserProfile {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let store = self.store.read(cx);

        div().child(
            if let Some(user) = &store.user {
                format!("Welcome, {}", user.name)
            } else {
                "Not logged in".to_string()
            }
        )
    }
}
```

---

## Day 8: 性能优化

### 8.1 避免不必要的重渲染

**React**

```tsx
const MemoizedComponent = React.memo(ExpensiveComponent);

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <MemoizedComponent data={data} />
      <button onClick={() => setCount(c => c + 1)}>
        {count}
      </button>
    </div>
  );
}
```

**GPUI**

在 GPUI 中，由于 Rust 的编译优化，通常不需要手动优化。但你可以：

```rust
use gpui::*;

pub struct Parent {
    count: i32,
    // 使用 Entity 隔离子组件的重渲染
    child: Entity<ExpensiveComponent>,
}

impl Parent {
    pub fn new(window: &mut Window, cx: &mut Context<Self>) -> Self {
        Self {
            count: 0,
            child: cx.new(|_| ExpensiveComponent::new()),
        }
    }

    fn increment(&mut self, _window: &mut Window, cx: &mut Context<Self>) {
        self.count += 1;
        cx.notify();  // 只重渲染 Parent，不会影响 child
    }
}

impl Render for Parent {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .child(self.child.clone())  // child 不会重渲染
            .child(
                div()
                    .on_click(cx.listener(Self::increment))
                    .child(format!("{}", self.count))
            )
    }
}
```

### 8.2 虚拟化列表

**React (react-window)**

```tsx
import { FixedSizeList } from 'react-window';

function VirtualList({ items }) {
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={35}
    >
      {({ index, style }) => (
        <div style={style}>
          {items[index]}
        </div>
      )}
    </FixedSizeList>
  );
}
```

**GPUI**

GPUI 提供 `uniform_list` 用于虚拟化：

```rust
use gpui::*;

pub struct VirtualList {
    items: Vec<String>,
}

impl Render for VirtualList {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .h(px(600.0))
            .child(
                uniform_list(
                    "my-list",
                    self.items.len(),
                    |this, range, window, cx| {
                        range
                            .map(|ix| {
                                div()
                                    .h(px(35.0))
                                    .child(&this.items[ix])
                            })
                            .collect::<Vec<_>>()
                    },
                )
            )
    }
}
```

---

## 常见模式

### 模式 1: 表单处理

**React**

```tsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    login(email, password);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

**GPUI**

```rust
use gpui::*;

pub struct LoginForm {
    email: String,
    password: String,
}

impl LoginForm {
    pub fn new() -> Self {
        Self {
            email: String::new(),
            password: String::new(),
        }
    }

    fn submit(&mut self, _window: &mut Window, _cx: &mut Context<Self>) {
        println!("Login: {} / {}", self.email, self.password);
    }
}

impl Render for LoginForm {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .gap_2()
            .child(
                // 简化版输入框（实际应使用 gpui-component 的 Input）
                div().child("Email input placeholder")
            )
            .child(
                div().child("Password input placeholder")
            )
            .child(
                div()
                    .on_click(cx.listener(|this, _, window, cx| {
                        this.submit(window, cx);
                    }))
                    .child("Login")
            )
    }
}
```

### 模式 2: 条件渲染

**React**

```tsx
function Greeting({ isLoggedIn, user }) {
  return (
    <div>
      {isLoggedIn ? (
        <p>Welcome back, {user.name}!</p>
      ) : (
        <p>Please sign in.</p>
      )}
    </div>
  );
}
```

**GPUI**

```rust
use gpui::*;

pub struct Greeting {
    is_logged_in: bool,
    user_name: Option<String>,
}

impl Render for Greeting {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div().child(
            if self.is_logged_in {
                if let Some(name) = &self.user_name {
                    format!("Welcome back, {}!", name)
                } else {
                    "Welcome!".to_string()
                }
            } else {
                "Please sign in.".to_string()
            }
        )
    }
}
```

### 模式 3: 列表渲染

**React**

```tsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

**GPUI**

```rust
use gpui::*;

pub struct TodoList {
    todos: Vec<Todo>,
}

#[derive(Clone)]
struct Todo {
    id: u64,
    text: String,
}

impl Render for TodoList {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .children(
                self.todos.iter().map(|todo| {
                    div()
                        .id(("todo", todo.id))  // 类似 React 的 key
                        .child(&todo.text)
                })
            )
    }
}
```

### 模式 4: 组件组合

**React**

```tsx
function Layout({ children }) {
  return (
    <div className="layout">
      <Header />
      <main>{children}</main>
      <Footer />
    </div>
  );
}

function App() {
  return (
    <Layout>
      <Content />
    </Layout>
  );
}
```

**GPUI**

```rust
use gpui::*;

pub struct Layout {
    content: AnyView,
}

impl Layout {
    pub fn new(content: AnyView) -> Self {
        Self { content }
    }
}

impl Render for Layout {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .flex()
            .flex_col()
            .size_full()
            .child(Header)  // Header 组件
            .child(self.content.clone())  // children
            .child(Footer)  // Footer 组件
    }
}

// 使用
fn create_app(window: &mut Window, cx: &mut App) -> AnyView {
    let content = cx.new(|_| Content).into();
    cx.new(|_| Layout::new(content)).into()
}
```

---

## 学习建议

### 从 React 到 GPUI 的思维转换

1. **抛弃虚拟 DOM 思维**
   - GPUI 直接操作 GPU，不需要协调
   - 性能考虑不同

2. **拥抱类型系统**
   - TypeScript 的类型是可选的
   - Rust 的类型是强制的，但给你更多保证

3. **理解所有权**
   - React 中可以随意传递引用
   - GPUI 中需要考虑所有权转移

4. **状态管理更明确**
   - React 的 hooks 隐藏了状态
   - GPUI 的状态直接在结构体中

5. **事件处理更底层**
   - React 合成事件
   - GPUI 原生事件

### 推荐学习路径

1. **Day 1-2**: 熟悉基础语法，完成 Hello World
2. **Day 3-4**: 理解状态管理和事件处理
3. **Day 5-6**: 掌握异步和 Actions
4. **Day 7-8**: 学习全局状态和性能优化
5. **Day 9+**: 阅读 Zed 源码，学习高级模式

### 实践项目建议

1. **待办事项应用**: 练习基础 CRUD 和状态管理
2. **笔记应用**: 练习文本编辑和文件操作
3. **聊天应用**: 练习异步和实时更新
4. **代码编辑器**: 深入学习 GPUI 的高级特性

---

## 资源链接

- [GPUI 官方文档](https://gpui.rs)
- [Zed 源码](https://github.com/zed-industries/zed)
- [gpui-component 库](https://github.com/longbridge/gpui-component)
- [Rust 语言书](https://doc.rust-lang.org/book/)

---

*教程创建时间: 2026-02-12*
*目标读者: React 开发者*
*框架: GPUI (GPU-accelerated UI framework)*
