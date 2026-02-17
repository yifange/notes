# GPUI 基础 - 为 React 开发者定制

> GPUI 是 Zed 编辑器的 GPU 加速 UI 框架，本章帮助 React 开发者快速理解 GPUI

## 目录

- [1. GPUI 简介](#1-gpui-简介)
- [2. Hello World](#2-hello-world)
- [3. 组件和状态](#3-组件和状态)
- [4. 事件处理](#4-事件处理)
- [5. Context 上下文](#5-context-上下文)
- [6. 异步操作](#6-异步操作)
- [7. Actions 动作系统](#7-actions-动作系统)
- [8. 全局状态](#8-全局状态)
- [9. 性能优化](#9-性能优化)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. GPUI 简介

### GPUI vs React 对比

| 概念 | React | GPUI |
|------|-------|------|
| 组件 | Function/Class Components | `Render` trait / closures |
| 状态 | `useState`, `useReducer` | `Model<T>` + `cx.notify()` |
| 副作用 | `useEffect` | `cx.observe()`, `cx.subscribe()` |
| 上下文 | `useContext` | `cx.global::<T>()` |
| 引用 | `useRef` | 直接使用 Rust 变量 |
| 事件 | `onClick`, `onChange` | `on_click`, `on_mouse_down` |
| 样式 | CSS / CSS-in-JS | 内联样式方法链 |
| 渲染 | Virtual DOM | 即时模式 GPU 渲染 |

### 核心特点

```rust
// GPUI 的特点：
// 1. GPU 加速：所有渲染直接通过 GPU
// 2. 即时模式：每帧重新构建 UI 树
// 3. 类型安全：编译时检查所有事件和状态
// 4. 无 GC：Rust 的所有权系统管理内存
// 5. 原生性能：无 JavaScript 运行时开销
```

---

## 2. Hello World

### 最小应用

```rust
use gpui::*;

fn main() {
    App::new().run(|cx: &mut AppContext| {
        cx.open_window(WindowOptions::default(), |cx| {
            cx.new_view(|_cx| HelloWorld)
        });
    });
}

struct HelloWorld;

impl Render for HelloWorld {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .size_full()
            .flex()
            .items_center()
            .justify_center()
            .bg(rgb(0x1e1e2e))
            .text_color(rgb(0xcdd6f4))
            .child("Hello, GPUI!")
    }
}
```

### 对比 React

```tsx
// React 版本
function HelloWorld() {
    return (
        <div style={{
            width: '100%',
            height: '100%',
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            background: '#1e1e2e',
            color: '#cdd6f4'
        }}>
            Hello, React!
        </div>
    );
}
```

### 样式系统

```rust
// GPUI 使用方法链样式，类似 Tailwind CSS
div()
    // 尺寸
    .w(px(200.0))           // width: 200px
    .h(px(100.0))           // height: 100px
    .w_full()               // width: 100%
    .size(px(50.0))         // width & height

    // Flexbox
    .flex()                 // display: flex
    .flex_col()             // flex-direction: column
    .items_center()         // align-items: center
    .justify_between()      // justify-content: space-between
    .gap(px(8.0))           // gap: 8px

    // 边距和内边距
    .p(px(16.0))            // padding: 16px
    .px(px(8.0))            // padding-left/right: 8px
    .m(px(8.0))             // margin: 8px
    .mt(px(16.0))           // margin-top: 16px

    // 颜色
    .bg(rgb(0x1e1e2e))      // background-color
    .text_color(white())    // color
    .border_color(red())    // border-color

    // 边框
    .border_1()             // border-width: 1px
    .rounded(px(4.0))       // border-radius: 4px
    .rounded_full()         // border-radius: 50%

    // 文本
    .text_sm()              // font-size: small
    .text_xl()              // font-size: xl
    .font_weight(FontWeight::BOLD)

    // 鼠标
    .cursor_pointer()       // cursor: pointer
```

---

## 3. 组件和状态

### 有状态组件

```rust
struct Counter {
    count: i32,
}

impl Counter {
    fn new() -> Self {
        Counter { count: 0 }
    }

    fn increment(&mut self, cx: &mut ViewContext<Self>) {
        self.count += 1;
        cx.notify();  // 触发重新渲染
    }

    fn decrement(&mut self, cx: &mut ViewContext<Self>) {
        self.count -= 1;
        cx.notify();
    }
}

impl Render for Counter {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .flex()
            .gap(px(8.0))
            .child(
                div()
                    .cursor_pointer()
                    .child("-")
                    .on_click(cx.listener(|this, _, cx| {
                        this.decrement(cx);
                    }))
            )
            .child(format!("Count: {}", self.count))
            .child(
                div()
                    .cursor_pointer()
                    .child("+")
                    .on_click(cx.listener(|this, _, cx| {
                        this.increment(cx);
                    }))
            )
    }
}
```

### 对比 React

```tsx
// React 版本
function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div style={{ display: 'flex', gap: '8px' }}>
            <button onClick={() => setCount(c => c - 1)}>-</button>
            <span>Count: {count}</span>
            <button onClick={() => setCount(c => c + 1)}>+</button>
        </div>
    );
}
```

### Model：共享状态

```rust
// Model 类似于 React 的 useRef + state 结合
struct AppState {
    user: Option<User>,
    theme: Theme,
}

// 在窗口中创建 Model
let state: Model<AppState> = cx.new_model(|_| AppState {
    user: None,
    theme: Theme::Dark,
});

// 读取 Model
let user = state.read(cx).user.clone();

// 更新 Model
state.update(cx, |state, cx| {
    state.user = Some(user);
    cx.notify();  // 通知订阅者
});
```

### View：带 UI 的组件

```rust
// View 是实现了 Render trait 的 Model
struct UserProfile {
    name: String,
    avatar_url: String,
}

impl Render for UserProfile {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .flex()
            .items_center()
            .gap(px(12.0))
            .child(img(self.avatar_url.clone()).size(px(40.0)))
            .child(self.name.clone())
    }
}

// 创建 View
let profile: View<UserProfile> = cx.new_view(|_| UserProfile {
    name: "Alice".into(),
    avatar_url: "https://...".into(),
});

// 渲染 View
div().child(profile)
```

---

## 4. 事件处理

### 基本事件

```rust
impl Render for MyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            // 点击事件
            .on_click(cx.listener(|this, event: &ClickEvent, cx| {
                println!("Clicked at: {:?}", event.position);
                this.handle_click(cx);
            }))

            // 鼠标事件
            .on_mouse_down(MouseButton::Left, cx.listener(|this, event, cx| {
                this.start_drag(event.position, cx);
            }))
            .on_mouse_up(MouseButton::Left, cx.listener(|this, event, cx| {
                this.end_drag(cx);
            }))
            .on_mouse_move(cx.listener(|this, event, cx| {
                this.update_position(event.position, cx);
            }))

            // 悬停
            .on_mouse_enter(cx.listener(|this, _, cx| {
                this.set_hovered(true, cx);
            }))
            .on_mouse_leave(cx.listener(|this, _, cx| {
                this.set_hovered(false, cx);
            }))

            // 滚动
            .on_scroll_wheel(cx.listener(|this, event: &ScrollWheelEvent, cx| {
                this.handle_scroll(event.delta, cx);
            }))
    }
}
```

### 键盘事件

```rust
impl Render for TextInput {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .key_context("TextInput")
            .on_key_down(cx.listener(|this, event: &KeyDownEvent, cx| {
                match &event.keystroke.key {
                    Key::Enter => this.submit(cx),
                    Key::Escape => this.cancel(cx),
                    Key::Backspace => this.delete_char(cx),
                    _ => {}
                }
            }))
            .on_action(cx.listener(|this, action: &Paste, cx| {
                this.paste_from_clipboard(cx);
            }))
            .child(&self.text)
    }
}
```

### 焦点管理

```rust
struct FocusableInput {
    focus_handle: FocusHandle,
    text: String,
}

impl FocusableInput {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        Self {
            focus_handle: cx.focus_handle(),
            text: String::new(),
        }
    }
}

impl Render for FocusableInput {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let focused = self.focus_handle.is_focused(cx);

        div()
            .track_focus(&self.focus_handle)
            .border_1()
            .border_color(if focused { blue() } else { gray() })
            .child(&self.text)
    }
}
```

---

## 5. Context 上下文

### 全局状态 (类似 React Context)

```rust
// 定义全局状态
#[derive(Clone)]
struct AppSettings {
    theme: Theme,
    language: String,
}

impl Global for AppSettings {}

// 设置全局状态
fn main() {
    App::new().run(|cx: &mut AppContext| {
        cx.set_global(AppSettings {
            theme: Theme::Dark,
            language: "en".into(),
        });

        cx.open_window(...);
    });
}

// 读取全局状态
impl Render for MyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let settings = cx.global::<AppSettings>();
        let bg = match settings.theme {
            Theme::Dark => rgb(0x1e1e2e),
            Theme::Light => rgb(0xffffff),
        };

        div().bg(bg).child("Content")
    }
}

// 更新全局状态
fn toggle_theme(cx: &mut AppContext) {
    cx.update_global::<AppSettings, _>(|settings, cx| {
        settings.theme = match settings.theme {
            Theme::Dark => Theme::Light,
            Theme::Light => Theme::Dark,
        };
    });
}
```

### 对比 React Context

```tsx
// React Context 方式
const SettingsContext = createContext<AppSettings>(defaultSettings);

function App() {
    const [settings, setSettings] = useState(defaultSettings);

    return (
        <SettingsContext.Provider value={settings}>
            <MyComponent />
        </SettingsContext.Provider>
    );
}

function MyComponent() {
    const settings = useContext(SettingsContext);
    // ...
}
```

---

## 6. 异步操作

### 基本异步

```rust
struct DataLoader {
    data: Option<Vec<Item>>,
    loading: bool,
    error: Option<String>,
}

impl DataLoader {
    fn load_data(&mut self, cx: &mut ViewContext<Self>) {
        self.loading = true;
        self.error = None;
        cx.notify();

        cx.spawn(|this, mut cx| async move {
            // 异步操作
            match fetch_items().await {
                Ok(items) => {
                    this.update(&mut cx, |this, cx| {
                        this.data = Some(items);
                        this.loading = false;
                        cx.notify();
                    }).ok();
                }
                Err(e) => {
                    this.update(&mut cx, |this, cx| {
                        this.error = Some(e.to_string());
                        this.loading = false;
                        cx.notify();
                    }).ok();
                }
            }
        }).detach();
    }
}

impl Render for DataLoader {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div().child(
            if self.loading {
                div().child("Loading...")
            } else if let Some(error) = &self.error {
                div().child(format!("Error: {}", error))
            } else if let Some(data) = &self.data {
                div().children(data.iter().map(|item| {
                    div().child(&item.name)
                }))
            } else {
                div().child("No data")
            }
        )
    }
}
```

### 对比 React

```tsx
// React + useEffect 方式
function DataLoader() {
    const [data, setData] = useState<Item[] | null>(null);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        setLoading(true);
        fetchItems()
            .then(items => {
                setData(items);
                setLoading(false);
            })
            .catch(e => {
                setError(e.message);
                setLoading(false);
            });
    }, []);

    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;
    if (!data) return <div>No data</div>;

    return (
        <div>
            {data.map(item => <div key={item.id}>{item.name}</div>)}
        </div>
    );
}
```

### Task 管理

```rust
struct SearchComponent {
    query: String,
    results: Vec<SearchResult>,
    search_task: Option<Task<()>>,
}

impl SearchComponent {
    fn search(&mut self, cx: &mut ViewContext<Self>) {
        // 取消之前的搜索
        self.search_task.take();

        let query = self.query.clone();

        self.search_task = Some(cx.spawn(|this, mut cx| async move {
            // 防抖
            cx.background_executor()
                .timer(Duration::from_millis(300))
                .await;

            // 执行搜索
            if let Ok(results) = search_api(&query).await {
                this.update(&mut cx, |this, cx| {
                    this.results = results;
                    cx.notify();
                }).ok();
            }
        }));
    }
}
```

---

## 7. Actions 动作系统

### 定义 Actions

```rust
use gpui::actions;

// 定义无参数 action
actions!(editor, [Save, Undo, Redo, Copy, Paste]);

// 定义带参数 action
#[derive(Clone, PartialEq, serde::Deserialize)]
struct GoToLine {
    line: usize,
}

impl_actions!(editor, [GoToLine]);
```

### 绑定快捷键

```rust
// 在 keymap.json 中
[
    {
        "context": "Editor",
        "bindings": {
            "cmd-s": "editor::Save",
            "cmd-z": "editor::Undo",
            "cmd-shift-z": "editor::Redo",
            "cmd-g": ["editor::GoToLine", { "line": 1 }]
        }
    }
]

// 或在代码中
cx.bind_keys([
    KeyBinding::new("cmd-s", Save, Some("Editor")),
    KeyBinding::new("cmd-z", Undo, Some("Editor")),
]);
```

### 处理 Actions

```rust
impl Editor {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        cx.on_action(|this, _: &Save, cx| {
            this.save_file(cx);
        });

        cx.on_action(|this, _: &Undo, cx| {
            this.undo(cx);
        });

        cx.on_action(|this, action: &GoToLine, cx| {
            this.go_to_line(action.line, cx);
        });

        Self { ... }
    }
}

impl Render for Editor {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .key_context("Editor")  // 设置键盘上下文
            .on_action(cx.listener(|this, _: &Copy, cx| {
                this.copy_selection(cx);
            }))
            .on_action(cx.listener(|this, _: &Paste, cx| {
                this.paste(cx);
            }))
            .child(...)
    }
}
```

---

## 8. 全局状态

### 使用 Global Trait

```rust
#[derive(Default)]
struct AppState {
    user: Option<User>,
    notifications: Vec<Notification>,
    theme: Theme,
}

impl Global for AppState {}

// 初始化
fn main() {
    App::new().run(|cx: &mut AppContext| {
        cx.set_global(AppState::default());
        // ...
    });
}

// 任何地方读取
fn get_user(cx: &AppContext) -> Option<User> {
    cx.global::<AppState>().user.clone()
}

// 任何地方更新
fn login(user: User, cx: &mut AppContext) {
    cx.update_global::<AppState, _>(|state, _| {
        state.user = Some(user);
    });
}
```

### 观察变化

```rust
impl MyComponent {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        // 观察 Model 变化
        let state: Model<AppState> = ...;
        cx.observe(&state, |this, state, cx| {
            // state 变化时调用
            this.on_state_change(state.read(cx), cx);
        }).detach();

        // 观察全局状态变化
        cx.observe_global::<AppSettings>(|this, cx| {
            this.update_theme(cx);
        }).detach();

        Self { ... }
    }
}
```

---

## 9. 性能优化

### 避免不必要的渲染

```rust
impl Render for OptimizedList {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        // 使用 uniform_list 进行虚拟化
        uniform_list(
            cx.view().clone(),
            "items",
            self.items.len(),
            |this, visible_range, cx| {
                this.items[visible_range]
                    .iter()
                    .map(|item| div().child(&item.name))
                    .collect()
            }
        )
        .size_full()
    }
}
```

### 记忆化

```rust
struct CachedComponent {
    data: Vec<Item>,
    // 缓存计算结果
    computed_value: Option<ExpensiveResult>,
    data_version: u64,
}

impl CachedComponent {
    fn get_computed(&mut self) -> &ExpensiveResult {
        if self.computed_value.is_none() {
            self.computed_value = Some(self.expensive_computation());
        }
        self.computed_value.as_ref().unwrap()
    }

    fn update_data(&mut self, data: Vec<Item>) {
        self.data = data;
        self.data_version += 1;
        self.computed_value = None;  // 失效缓存
    }
}
```

### 异步渲染

```rust
impl Render for HeavyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        // 对于重的组件，考虑分批渲染
        let batch_size = 100;
        let visible_items: Vec<_> = self.items
            .iter()
            .take(batch_size)
            .cloned()
            .collect();

        div()
            .children(visible_items.into_iter().map(|item| {
                self.render_item(item, cx)
            }))
    }
}
```

---

## Pitfalls 陷阱

### 陷阱 1：忘记调用 cx.notify()

```rust
// ❌ 状态改变但 UI 不更新
fn increment(&mut self) {
    self.count += 1;
    // 忘记 notify!
}

// ✅ 正确
fn increment(&mut self, cx: &mut ViewContext<Self>) {
    self.count += 1;
    cx.notify();  // 触发重新渲染
}
```

### 陷阱 2：在异步任务中直接访问 self

```rust
// ❌ 编译错误：不能移动 self 到异步块
fn load_data(&mut self, cx: &mut ViewContext<Self>) {
    cx.spawn(|cx| async move {
        let data = fetch_data().await;
        self.data = data;  // 错误！
    }).detach();
}

// ✅ 使用 WeakView 模式
fn load_data(&mut self, cx: &mut ViewContext<Self>) {
    cx.spawn(|this, mut cx| async move {
        let data = fetch_data().await;
        this.update(&mut cx, |this, cx| {
            this.data = data;
            cx.notify();
        }).ok();
    }).detach();
}
```

### 陷阱 3：闭包捕获问题

```rust
// ❌ 多次捕获可变引用
fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
    let value = &mut self.value;  // 借用
    div()
        .on_click(cx.listener(|this, _, cx| {
            this.value += 1;  // 又借用！
            cx.notify();
        }))
}

// ✅ 使用 cx.listener 自动处理
fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
    div()
        .on_click(cx.listener(|this, _, cx| {
            this.value += 1;
            cx.notify();
        }))
}
```

### 陷阱 4：Model 死锁

```rust
// ❌ 可能死锁：在 update 中 read 同一个 Model
model.update(cx, |state, cx| {
    let other = model.read(cx);  // 死锁！
});

// ✅ 先读取需要的值
let needed_value = model.read(cx).some_field.clone();
model.update(cx, |state, cx| {
    // 使用 needed_value
});
```

### 陷阱 5：Task 泄漏

```rust
// ❌ Task 永远不会被取消
fn search(&mut self, cx: &mut ViewContext<Self>) {
    cx.spawn(|this, mut cx| async move {
        // 长时间运行的任务
    }).detach();  // 无法取消
}

// ✅ 保存 Task 句柄以便取消
fn search(&mut self, cx: &mut ViewContext<Self>) {
    // 取消之前的任务
    self.search_task.take();

    self.search_task = Some(cx.spawn(|this, mut cx| async move {
        // ...
    }));
}
```

### 陷阱 6：渲染中的副作用

```rust
// ❌ 在 render 中修改状态
fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
    self.render_count += 1;  // 不要这样做！

    div().child(format!("Renders: {}", self.render_count))
}

// ✅ 状态修改应在事件处理中
fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
    div().child(format!("Value: {}", self.value))
}

fn handle_event(&mut self, cx: &mut ViewContext<Self>) {
    self.value += 1;
    cx.notify();
}
```

### 陷阱 7：Context 生命周期

```rust
// ❌ 保存 Context 引用
struct BadComponent {
    cx: &mut ViewContext<Self>,  // 编译错误！
}

// ✅ Context 只在方法参数中使用
struct GoodComponent {
    data: String,
}

impl GoodComponent {
    fn update(&mut self, cx: &mut ViewContext<Self>) {
        // cx 在这里使用
        cx.notify();
    }
}
```

### 陷阱 8：全局状态初始化顺序

```rust
// ❌ 在 Global 设置前访问
fn some_function(cx: &AppContext) {
    let settings = cx.global::<AppSettings>();  // panic!
}

// ✅ 确保初始化顺序
fn main() {
    App::new().run(|cx: &mut AppContext| {
        // 先设置全局状态
        cx.set_global(AppSettings::default());

        // 然后才能使用
        cx.open_window(...);
    });
}
```

---

## Best Practices 最佳实践

### 1. 组件结构

```rust
// ✅ 推荐的组件结构
struct MyComponent {
    // 状态字段
    data: Vec<Item>,
    selected: Option<usize>,

    // UI 状态
    is_loading: bool,
    error: Option<String>,

    // 句柄
    focus_handle: FocusHandle,
    scroll_handle: ScrollHandle,

    // 任务
    load_task: Option<Task<()>>,
}

impl MyComponent {
    // 构造函数
    pub fn new(cx: &mut ViewContext<Self>) -> Self {
        // 设置订阅
        cx.on_action(|this, _: &SomeAction, cx| {
            this.handle_action(cx);
        });

        Self {
            data: Vec::new(),
            selected: None,
            is_loading: false,
            error: None,
            focus_handle: cx.focus_handle(),
            scroll_handle: ScrollHandle::new(),
            load_task: None,
        }
    }

    // 业务方法
    fn load_data(&mut self, cx: &mut ViewContext<Self>) { ... }
    fn select_item(&mut self, index: usize, cx: &mut ViewContext<Self>) { ... }

    // 私有渲染方法
    fn render_header(&self, cx: &ViewContext<Self>) -> impl IntoElement { ... }
    fn render_item(&self, item: &Item, cx: &ViewContext<Self>) -> impl IntoElement { ... }
}

impl Render for MyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .child(self.render_header(cx))
            .children(self.data.iter().map(|item| self.render_item(item, cx)))
    }
}
```

### 2. 状态更新模式

```rust
// ✅ 批量更新
fn update_multiple(&mut self, cx: &mut ViewContext<Self>) {
    self.field1 = new_value1;
    self.field2 = new_value2;
    self.field3 = new_value3;
    cx.notify();  // 只通知一次
}

// ✅ 条件更新
fn set_value(&mut self, value: i32, cx: &mut ViewContext<Self>) {
    if self.value != value {
        self.value = value;
        cx.notify();
    }
}
```

### 3. 异步操作模式

```rust
// ✅ 完整的异步操作模式
fn fetch_data(&mut self, cx: &mut ViewContext<Self>) {
    // 1. 取消之前的任务
    self.fetch_task.take();

    // 2. 设置加载状态
    self.is_loading = true;
    self.error = None;
    cx.notify();

    // 3. 启动新任务
    self.fetch_task = Some(cx.spawn(|this, mut cx| async move {
        match api::fetch().await {
            Ok(data) => {
                this.update(&mut cx, |this, cx| {
                    this.data = data;
                    this.is_loading = false;
                    cx.notify();
                }).ok();
            }
            Err(e) => {
                this.update(&mut cx, |this, cx| {
                    this.error = Some(e.to_string());
                    this.is_loading = false;
                    cx.notify();
                }).ok();
            }
        }
    }));
}
```

### 4. 事件处理模式

```rust
// ✅ 使用 cx.listener 简化事件处理
impl Render for MyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .on_click(cx.listener(Self::handle_click))
            .on_mouse_enter(cx.listener(Self::handle_hover))
    }
}

impl MyComponent {
    fn handle_click(&mut self, _: &ClickEvent, cx: &mut ViewContext<Self>) {
        self.selected = true;
        cx.notify();
    }

    fn handle_hover(&mut self, _: &MouseMoveEvent, cx: &mut ViewContext<Self>) {
        self.hovered = true;
        cx.notify();
    }
}
```

### 5. 组合而非继承

```rust
// ✅ 组合模式
struct Panel {
    header: View<Header>,
    content: View<Content>,
    footer: View<Footer>,
}

impl Render for Panel {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .flex_col()
            .child(self.header.clone())
            .child(self.content.clone())
            .child(self.footer.clone())
    }
}
```

### 6. 性能敏感列表

```rust
// ✅ 使用虚拟列表处理大量数据
impl Render for LargeList {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        uniform_list(
            cx.view().clone(),
            "items",
            self.items.len(),
            |this, range, cx| {
                this.items[range]
                    .iter()
                    .enumerate()
                    .map(|(i, item)| {
                        this.render_item(range.start + i, item, cx)
                    })
                    .collect()
            }
        )
        .size_full()
    }
}
```

---

## Case Studies 案例研究

### 案例 1：Todo 应用

```rust
#[derive(Clone)]
struct Todo {
    id: usize,
    text: String,
    completed: bool,
}

struct TodoApp {
    todos: Vec<Todo>,
    input: String,
    next_id: usize,
    filter: Filter,
}

#[derive(Clone, Copy, PartialEq)]
enum Filter {
    All,
    Active,
    Completed,
}

impl TodoApp {
    fn new(_cx: &mut ViewContext<Self>) -> Self {
        Self {
            todos: Vec::new(),
            input: String::new(),
            next_id: 0,
            filter: Filter::All,
        }
    }

    fn add_todo(&mut self, cx: &mut ViewContext<Self>) {
        if !self.input.trim().is_empty() {
            self.todos.push(Todo {
                id: self.next_id,
                text: self.input.clone(),
                completed: false,
            });
            self.next_id += 1;
            self.input.clear();
            cx.notify();
        }
    }

    fn toggle_todo(&mut self, id: usize, cx: &mut ViewContext<Self>) {
        if let Some(todo) = self.todos.iter_mut().find(|t| t.id == id) {
            todo.completed = !todo.completed;
            cx.notify();
        }
    }

    fn delete_todo(&mut self, id: usize, cx: &mut ViewContext<Self>) {
        self.todos.retain(|t| t.id != id);
        cx.notify();
    }

    fn filtered_todos(&self) -> Vec<&Todo> {
        self.todos
            .iter()
            .filter(|todo| match self.filter {
                Filter::All => true,
                Filter::Active => !todo.completed,
                Filter::Completed => todo.completed,
            })
            .collect()
    }

    fn render_todo(&self, todo: &Todo, cx: &ViewContext<Self>) -> impl IntoElement {
        let id = todo.id;
        let completed = todo.completed;

        div()
            .flex()
            .items_center()
            .gap(px(8.0))
            .child(
                div()
                    .cursor_pointer()
                    .child(if completed { "✓" } else { "○" })
                    .on_click(cx.listener(move |this, _, cx| {
                        this.toggle_todo(id, cx);
                    }))
            )
            .child(
                div()
                    .when(completed, |el| el.line_through())
                    .child(&todo.text)
            )
            .child(
                div()
                    .cursor_pointer()
                    .text_color(red())
                    .child("×")
                    .on_click(cx.listener(move |this, _, cx| {
                        this.delete_todo(id, cx);
                    }))
            )
    }
}

impl Render for TodoApp {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .flex_col()
            .size_full()
            .p(px(16.0))
            .gap(px(16.0))
            .bg(rgb(0x1e1e2e))
            .text_color(rgb(0xcdd6f4))
            // Header
            .child(
                div()
                    .text_xl()
                    .font_weight(FontWeight::BOLD)
                    .child("Todo List")
            )
            // Input
            .child(
                div()
                    .flex()
                    .gap(px(8.0))
                    .child(
                        // Input field would be more complex in practice
                        div()
                            .flex_1()
                            .border_1()
                            .rounded(px(4.0))
                            .p(px(8.0))
                            .child(&self.input)
                    )
                    .child(
                        div()
                            .cursor_pointer()
                            .bg(rgb(0x89b4fa))
                            .text_color(rgb(0x1e1e2e))
                            .rounded(px(4.0))
                            .px(px(16.0))
                            .py(px(8.0))
                            .child("Add")
                            .on_click(cx.listener(|this, _, cx| {
                                this.add_todo(cx);
                            }))
                    )
            )
            // Filter buttons
            .child(
                div()
                    .flex()
                    .gap(px(8.0))
                    .child(self.render_filter_button(Filter::All, "All", cx))
                    .child(self.render_filter_button(Filter::Active, "Active", cx))
                    .child(self.render_filter_button(Filter::Completed, "Completed", cx))
            )
            // Todo list
            .child(
                div()
                    .flex_col()
                    .gap(px(8.0))
                    .children(
                        self.filtered_todos()
                            .iter()
                            .map(|todo| self.render_todo(todo, cx))
                    )
            )
    }
}

impl TodoApp {
    fn render_filter_button(
        &self,
        filter: Filter,
        label: &str,
        cx: &ViewContext<Self>,
    ) -> impl IntoElement {
        let is_active = self.filter == filter;

        div()
            .cursor_pointer()
            .px(px(12.0))
            .py(px(4.0))
            .rounded(px(4.0))
            .when(is_active, |el| el.bg(rgb(0x89b4fa)).text_color(rgb(0x1e1e2e)))
            .when(!is_active, |el| el.border_1().border_color(rgb(0x89b4fa)))
            .child(label)
            .on_click(cx.listener(move |this, _, cx| {
                this.filter = filter;
                cx.notify();
            }))
    }
}
```

### 案例 2：文件浏览器

```rust
#[derive(Clone)]
struct FileEntry {
    name: String,
    path: PathBuf,
    is_dir: bool,
    children: Option<Vec<FileEntry>>,
    expanded: bool,
}

struct FileBrowser {
    root: FileEntry,
    selected: Option<PathBuf>,
}

impl FileBrowser {
    fn new(root_path: PathBuf, cx: &mut ViewContext<Self>) -> Self {
        let root = Self::load_entry(&root_path);

        Self {
            root,
            selected: None,
        }
    }

    fn load_entry(path: &Path) -> FileEntry {
        let name = path
            .file_name()
            .map(|n| n.to_string_lossy().to_string())
            .unwrap_or_default();

        let is_dir = path.is_dir();

        FileEntry {
            name,
            path: path.to_path_buf(),
            is_dir,
            children: None,
            expanded: false,
        }
    }

    fn toggle_expand(&mut self, path: &Path, cx: &mut ViewContext<Self>) {
        if let Some(entry) = self.find_entry_mut(&self.root.path.clone(), path) {
            if entry.is_dir {
                entry.expanded = !entry.expanded;

                if entry.expanded && entry.children.is_none() {
                    // Load children
                    if let Ok(entries) = std::fs::read_dir(&entry.path) {
                        entry.children = Some(
                            entries
                                .filter_map(|e| e.ok())
                                .map(|e| Self::load_entry(&e.path()))
                                .collect()
                        );
                    }
                }
                cx.notify();
            }
        }
    }

    fn select(&mut self, path: PathBuf, cx: &mut ViewContext<Self>) {
        self.selected = Some(path);
        cx.notify();
    }

    fn find_entry_mut(&mut self, current_path: &Path, target: &Path) -> Option<&mut FileEntry> {
        // Recursive search implementation
        // ...
        None
    }

    fn render_entry(&self, entry: &FileEntry, depth: usize, cx: &ViewContext<Self>) -> impl IntoElement {
        let path = entry.path.clone();
        let is_selected = self.selected.as_ref() == Some(&path);

        div()
            .flex_col()
            .child(
                div()
                    .flex()
                    .items_center()
                    .pl(px(depth as f32 * 16.0))
                    .py(px(2.0))
                    .cursor_pointer()
                    .when(is_selected, |el| el.bg(rgb(0x45475a)))
                    .on_click({
                        let path = path.clone();
                        cx.listener(move |this, _, cx| {
                            this.select(path.clone(), cx);
                        })
                    })
                    .child(
                        if entry.is_dir {
                            div()
                                .w(px(16.0))
                                .child(if entry.expanded { "▼" } else { "▶" })
                                .on_click({
                                    let path = path.clone();
                                    cx.listener(move |this, _, cx| {
                                        this.toggle_expand(&path, cx);
                                    })
                                })
                        } else {
                            div().w(px(16.0))
                        }
                    )
                    .child(
                        div()
                            .mr(px(4.0))
                            .child(if entry.is_dir { "📁" } else { "📄" })
                    )
                    .child(&entry.name)
            )
            .when(entry.expanded && entry.children.is_some(), |el| {
                el.children(
                    entry.children.as_ref().unwrap().iter().map(|child| {
                        self.render_entry(child, depth + 1, cx)
                    })
                )
            })
    }
}

impl Render for FileBrowser {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .flex_col()
            .size_full()
            .bg(rgb(0x1e1e2e))
            .text_color(rgb(0xcdd6f4))
            .overflow_y_scroll()
            .child(self.render_entry(&self.root.clone(), 0, cx))
    }
}
```

### 案例 3：实时搜索

```rust
struct SearchPanel {
    query: String,
    results: Vec<SearchResult>,
    selected_index: Option<usize>,
    is_loading: bool,
    search_task: Option<Task<()>>,
    focus_handle: FocusHandle,
}

#[derive(Clone)]
struct SearchResult {
    title: String,
    description: String,
    score: f32,
}

impl SearchPanel {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        Self {
            query: String::new(),
            results: Vec::new(),
            selected_index: None,
            is_loading: false,
            search_task: None,
            focus_handle: cx.focus_handle(),
        }
    }

    fn set_query(&mut self, query: String, cx: &mut ViewContext<Self>) {
        self.query = query;
        self.search(cx);
    }

    fn search(&mut self, cx: &mut ViewContext<Self>) {
        // Cancel previous search
        self.search_task.take();

        if self.query.is_empty() {
            self.results.clear();
            self.selected_index = None;
            cx.notify();
            return;
        }

        self.is_loading = true;
        cx.notify();

        let query = self.query.clone();

        self.search_task = Some(cx.spawn(|this, mut cx| async move {
            // Debounce
            cx.background_executor()
                .timer(Duration::from_millis(200))
                .await;

            // Simulate search
            let results = perform_search(&query).await;

            this.update(&mut cx, |this, cx| {
                this.results = results;
                this.selected_index = if this.results.is_empty() { None } else { Some(0) };
                this.is_loading = false;
                cx.notify();
            }).ok();
        }));
    }

    fn select_next(&mut self, cx: &mut ViewContext<Self>) {
        if let Some(index) = self.selected_index {
            if index < self.results.len() - 1 {
                self.selected_index = Some(index + 1);
                cx.notify();
            }
        }
    }

    fn select_prev(&mut self, cx: &mut ViewContext<Self>) {
        if let Some(index) = self.selected_index {
            if index > 0 {
                self.selected_index = Some(index - 1);
                cx.notify();
            }
        }
    }

    fn confirm(&mut self, cx: &mut ViewContext<Self>) {
        if let Some(index) = self.selected_index {
            if let Some(result) = self.results.get(index) {
                // Handle selection
                println!("Selected: {}", result.title);
            }
        }
    }

    fn render_result(&self, index: usize, result: &SearchResult, cx: &ViewContext<Self>) -> impl IntoElement {
        let is_selected = self.selected_index == Some(index);

        div()
            .flex_col()
            .p(px(8.0))
            .cursor_pointer()
            .when(is_selected, |el| el.bg(rgb(0x45475a)))
            .on_click(cx.listener(move |this, _, cx| {
                this.selected_index = Some(index);
                this.confirm(cx);
            }))
            .child(
                div()
                    .font_weight(FontWeight::BOLD)
                    .child(&result.title)
            )
            .child(
                div()
                    .text_sm()
                    .text_color(rgb(0xa6adc8))
                    .child(&result.description)
            )
    }
}

impl Render for SearchPanel {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .track_focus(&self.focus_handle)
            .key_context("SearchPanel")
            .on_key_down(cx.listener(|this, event: &KeyDownEvent, cx| {
                match &event.keystroke.key {
                    Key::ArrowDown => this.select_next(cx),
                    Key::ArrowUp => this.select_prev(cx),
                    Key::Enter => this.confirm(cx),
                    _ => {}
                }
            }))
            .flex_col()
            .w(px(400.0))
            .max_h(px(500.0))
            .bg(rgb(0x1e1e2e))
            .border_1()
            .border_color(rgb(0x45475a))
            .rounded(px(8.0))
            .overflow_hidden()
            // Search input
            .child(
                div()
                    .flex()
                    .items_center()
                    .p(px(12.0))
                    .gap(px(8.0))
                    .border_b_1()
                    .border_color(rgb(0x45475a))
                    .child("🔍")
                    .child(
                        div()
                            .flex_1()
                            .child(&self.query)
                    )
                    .when(self.is_loading, |el| el.child("⏳"))
            )
            // Results
            .child(
                div()
                    .flex_col()
                    .overflow_y_scroll()
                    .children(
                        self.results
                            .iter()
                            .enumerate()
                            .map(|(i, result)| self.render_result(i, result, cx))
                    )
                    .when(self.results.is_empty() && !self.is_loading && !self.query.is_empty(), |el| {
                        el.child(
                            div()
                                .p(px(16.0))
                                .text_color(rgb(0xa6adc8))
                                .child("No results found")
                        )
                    })
            )
    }
}

async fn perform_search(query: &str) -> Vec<SearchResult> {
    // Simulate async search
    vec![
        SearchResult {
            title: format!("Result for '{}'", query),
            description: "This is a search result".into(),
            score: 1.0,
        },
    ]
}
```

---

## 总结

### GPUI 核心概念

| 概念 | 说明 |
|------|------|
| `Render` trait | 组件渲染接口 |
| `ViewContext` | 组件上下文，管理状态和事件 |
| `Model<T>` | 共享状态容器 |
| `View<T>` | 带 UI 的组件 |
| `cx.notify()` | 触发重新渲染 |
| `cx.spawn()` | 异步任务 |
| `cx.listener()` | 事件监听器 |
| `Global` trait | 全局状态 |

### React → GPUI 迁移指南

```
React                    GPUI
----------------------------------------
useState                 struct 字段 + cx.notify()
useEffect               cx.observe(), cx.subscribe()
useContext              cx.global::<T>()
useRef                  直接使用 Rust 变量
useMemo                 手动缓存
useCallback             cx.listener()
Component               struct + impl Render
JSX                     方法链构建器
CSS                     样式方法链
```

### 下一步

学习完 GPUI 基础后，继续学习：
- [12-gpui-components.md](12-gpui-components.md) - gpui-component 组件库

---

*上一章：[10-case-studies.md](10-case-studies.md) | 下一章：[12-gpui-components.md](12-gpui-components.md)*
