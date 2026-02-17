# gpui-component 教程 - 完整指南

> 本教程详细介绍 gpui-component UI 组件库的使用
>
> 适合熟悉 React 的开发者，提供 60+ 跨平台桌面 UI 组件

## 目录

- [快速开始](#快速开始)
- [核心概念](#核心概念)
- [基础组件](#基础组件)
- [布局系统](#布局系统)
- [表单组件](#表单组件)
- [高级组件](#高级组件)
- [主题系统](#主题系统)
- [Dock 布局](#dock-布局)
- [实战示例](#实战示例)

---

## 快速开始

### 安装依赖

```toml
[dependencies]
gpui = "0.2.2"
gpui-component = "0.5.1"
anyhow = "1.0"
```

### Hello World

```rust
use gpui::*;
use gpui_component::{button::*, *};

pub struct HelloWorld;

impl Render for HelloWorld {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .gap_2()
            .size_full()
            .items_center()
            .justify_center()
            .bg(cx.theme().background)  // 使用主题背景色
            .child(
                Label::new("Hello, GPUI Component!")
                    .text_size(TextSize::XLarge)
            )
            .child(
                Button::new("hello-btn")
                    .primary()
                    .label("Click Me!")
                    .on_click(|_, _, _| println!("Button clicked!"))
            )
    }
}

fn main() {
    let app = Application::new();

    app.run(move |cx| {
        // ⚠️ 必须先调用这个初始化函数
        gpui_component::init(cx);

        cx.spawn(async move |cx| {
            cx.open_window(WindowOptions::default(), |window, cx| {
                let view = cx.new(|_| HelloWorld);
                // ⚠️ 窗口的第一层必须是 Root
                cx.new(|cx| Root::new(view, window, cx))
            })?;

            Ok::<_, anyhow::Error>(())
        })
        .detach();
    });
}
```

### 关键要点

1. **必须调用 `gpui_component::init(cx)`**：在使用任何组件前初始化
2. **必须使用 `Root`**：窗口的第一层视图必须是 `Root`
3. **主题访问**：通过 `cx.theme()` 访问主题颜色

---

## 核心概念

### 1. Root 视图系统

`Root` 是窗口的顶层视图，负责管理：

- **Sheet**（侧边栏面板）
- **Dialog**（对话框）
- **Notification**（通知）
- **键盘导航**（Tab/Shift-Tab）

```rust
pub struct MyApp {
    content: Entity<MyContent>,
}

impl Render for MyApp {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        self.content.clone()
    }
}

fn main() {
    // ...
    cx.open_window(WindowOptions::default(), |window, cx| {
        let content = cx.new(|_| MyApp { /* ... */ });
        // Root 包装你的应用
        cx.new(|cx| Root::new(content, window, cx))
    })?;
}
```

### 2. 主题系统

gpui-component 使用全局 `Theme` 单例：

```rust
use gpui::*;
use gpui_component::*;

impl Render for MyView {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // 访问主题
        let theme = cx.theme();

        div()
            .bg(theme.background)           // 背景色
            .text_color(theme.foreground)   // 前景色
            .border_1()
            .border_color(theme.border)     // 边框色
            .child("Themed content")
    }
}
```

**切换主题**：

```rust
use gpui_component::theme::{Theme, ThemeMode};

// 切换到暗色模式
Theme::change(ThemeMode::Dark, cx);

// 切换到亮色模式
Theme::change(ThemeMode::Light, cx);
```

### 3. 尺寸系统

组件支持 4 种尺寸：`xs`, `sm`, `md` (默认), `lg`

```rust
use gpui_component::{button::*, Size};

// 不同尺寸的按钮
Button::new("btn-xs").xsmall().label("Extra Small")
Button::new("btn-sm").small().label("Small")
Button::new("btn-md").label("Medium (default)")
Button::new("btn-lg").large().label("Large")
```

### 4. 组件状态：RenderOnce vs Render

| Trait | 特点 | 适用场景 |
|-------|------|---------|
| `RenderOnce` | 无状态，只渲染一次 | 按钮、标签、图标 |
| `Render` | 有状态，可重新渲染 | 输入框、列表、复杂组件 |

**RenderOnce 示例**（无状态组件）：

```rust
use gpui::*;

pub struct StatelessButton {
    label: String,
}

impl StatelessButton {
    pub fn new(label: impl Into<String>) -> Self {
        Self { label: label.into() }
    }
}

impl RenderOnce for StatelessButton {
    fn render(self, _: &mut Window, _: &mut App) -> impl IntoElement {
        div().child(self.label)
    }
}
```

**Render 示例**（有状态组件）：

```rust
use gpui::*;

pub struct Counter {
    count: i32,
}

impl Render for Counter {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .child(format!("Count: {}", self.count))
            .child(
                div()
                    .on_click(cx.listener(|this, _, _, cx| {
                        this.count += 1;
                        cx.notify();
                    }))
                    .child("Increment")
            )
    }
}
```

---

## 基础组件

### Button（按钮）

```rust
use gpui_component::{button::*, *};

// 基础按钮
Button::new("basic-btn")
    .label("Basic")

// 主要按钮
Button::new("primary-btn")
    .primary()
    .label("Primary")

// 危险按钮
Button::new("danger-btn")
    .danger()
    .label("Delete")

// 带图标的按钮
Button::new("icon-btn")
    .icon(Icon::new(IconName::Plus))
    .label("Add Item")

// 只有图标
ButtonIcon::new(IconName::Settings)
    .on_click(|_, _, _| println!("Settings"))

// 禁用状态
Button::new("disabled-btn")
    .label("Disabled")
    .disabled(true)

// 不同尺寸
Button::new("small-btn")
    .small()
    .label("Small Button")
```

**按钮变体**：

```rust
Button::new("btn").primary()    // 主要按钮（蓝色）
Button::new("btn").danger()     // 危险按钮（红色）
Button::new("btn").warning()    // 警告按钮（黄色）
Button::new("btn").success()    // 成功按钮（绿色）
Button::new("btn").info()       // 信息按钮（青色）
Button::new("btn").ghost()      // 幽灵按钮（透明背景）
Button::new("btn").link()       // 链接按钮
Button::new("btn").text()       // 纯文本按钮
```

### Label（标签）

```rust
use gpui_component::label::*;

// 基础标签
Label::new("Hello, World!")

// 不同大小
Label::new("Extra Large").text_size(TextSize::XLarge)
Label::new("Large").text_size(TextSize::Large)
Label::new("Medium").text_size(TextSize::Medium)
Label::new("Small").text_size(TextSize::Small)
Label::new("Extra Small").text_size(TextSize::XSmall)

// 颜色
Label::new("Primary").color(cx.theme().primary)
Label::new("Danger").color(cx.theme().destructive)

// 截断
Label::new("Very long text that will be truncated")
    .truncate()
    .w(px(100.0))
```

### Icon（图标）

gpui-component 不包含 SVG 文件，需要自行提供。推荐使用 [Lucide](https://lucide.dev) 图标。

```rust
use gpui_component::{Icon, IconName};

// 基础图标
Icon::new(IconName::Check)

// 设置大小
Icon::new(IconName::Heart)
    .size(px(24.0))

// 设置颜色
Icon::new(IconName::Star)
    .text_color(cx.theme().warning)

// 可用的图标名（需要对应的 SVG 文件）
IconName::Check
IconName::Plus
IconName::Minus
IconName::X
IconName::Search
IconName::Settings
// ... 更多图标，参见 crates/ui/src/icon.rs
```

### Badge（徽章）

```rust
use gpui_component::badge::*;

// 基础徽章
Badge::new("New")

// 不同变体
Badge::new("Primary").primary()
Badge::new("Success").success()
Badge::new("Warning").warning()
Badge::new("Danger").danger()

// 带图标
Badge::new("Verified")
    .icon(Icon::new(IconName::Check))
```

### Divider（分隔线）

```rust
use gpui_component::divider::*;

// 水平分隔线
Divider::horizontal()

// 垂直分隔线
Divider::vertical()

// 带文字的分隔线
Divider::horizontal()
    .label("OR")
```

---

## 布局系统

### 1. Flexbox 布局

gpui-component 使用类似 CSS Flexbox 的布局系统：

```rust
use gpui::*;

// 垂直布局（column）
div()
    .v_flex()           // flex-direction: column
    .gap_2()            // gap: 8px
    .items_center()     // align-items: center
    .justify_between()  // justify-content: space-between
    .child("Item 1")
    .child("Item 2")

// 水平布局（row）
div()
    .h_flex()           // flex-direction: row (default)
    .gap_4()            // gap: 16px
    .items_start()      // align-items: flex-start
    .justify_end()      // justify-content: flex-end
    .child("Item 1")
    .child("Item 2")
```

**常用布局方法**：

```rust
// Flex direction
.flex()             // display: flex
.v_flex()          // flex-direction: column
.h_flex()          // flex-direction: row

// Gap
.gap_1()           // gap: 4px
.gap_2()           // gap: 8px
.gap_4()           // gap: 16px

// Align items
.items_start()     // align-items: flex-start
.items_center()    // align-items: center
.items_end()       // align-items: flex-end

// Justify content
.justify_start()   // justify-content: flex-start
.justify_center()  // justify-content: center
.justify_end()     // justify-content: flex-end
.justify_between() // justify-content: space-between

// Size
.size_full()       // width: 100%, height: 100%
.w_full()          // width: 100%
.h_full()          // height: 100%
.w(px(200.0))      // width: 200px
.h(px(100.0))      // height: 100px
```

### 2. Resizable（可调整大小）

```rust
use gpui_component::resizable::*;

Resizable::new("my-resizable")
    .axis(Axis::Horizontal)
    .init_size(px(300.0))
    .min_size(px(200.0))
    .max_size(px(500.0))
    .child(
        div().child("Resizable content")
    )
```

### 3. ScrollArea（滚动区域）

```rust
use gpui_component::scroll::*;

ScrollArea::new("my-scroll")
    .child(
        div()
            .h(px(1000.0))  // 内容高度
            .child("Very long content...")
    )

// 水平滚动
ScrollArea::horizontal("h-scroll")
    .child(
        div()
            .w(px(2000.0))
            .child("Very wide content...")
    )
```

---

## 表单组件

### Input（输入框）

**注意**: gpui-component 的 Input 是一个高性能的代码编辑器，支持：
- Rope 数据结构（大文本高效）
- 语法高亮（Tree-sitter）
- LSP 集成（自动补全、诊断、悬停）
- 最多支持 200K 行

```rust
use gpui_component::input::*;

pub struct MyForm {
    input_state: Entity<InputState>,
}

impl MyForm {
    pub fn new(window: &mut Window, cx: &mut Context<Self>) -> Self {
        // 创建输入状态
        let input_state = cx.new(|cx| {
            InputState::new(window, cx)
                .placeholder("Enter your name...")
        });

        Self { input_state }
    }
}

impl Render for MyForm {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .child(
                Input::new("name-input", self.input_state.clone())
                    .appearance(FieldAppearance::Default)
            )
    }
}
```

**简单文本输入**（不需要编辑器功能时）：

```rust
use gpui::*;

pub struct SimpleForm {
    value: String,
}

impl Render for SimpleForm {
    fn render(&mut self, _: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            // 使用 GPUI 原生输入
            .child("使用 gpui-component::input::Input 获得完整功能")
    }
}
```

### Checkbox（复选框）

```rust
use gpui_component::checkbox::*;

pub struct MyForm {
    checked: bool,
}

impl Render for MyForm {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div().child(
            Checkbox::new("agree")
                .label("I agree to the terms")
                .checked(self.checked)
                .on_click(cx.listener(|this, checked, _, cx| {
                    this.checked = *checked;
                    cx.notify();
                }))
        )
    }
}
```

### Radio（单选按钮）

```rust
use gpui_component::radio::*;

pub struct MyForm {
    selected: String,
}

impl Render for MyForm {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .gap_2()
            .child(
                Radio::new("option-1")
                    .label("Option 1")
                    .checked(self.selected == "option-1")
                    .on_click(cx.listener(|this, _, _, cx| {
                        this.selected = "option-1".to_string();
                        cx.notify();
                    }))
            )
            .child(
                Radio::new("option-2")
                    .label("Option 2")
                    .checked(self.selected == "option-2")
                    .on_click(cx.listener(|this, _, _, cx| {
                        this.selected = "option-2".to_string();
                        cx.notify();
                    }))
            )
    }
}
```

### Select（下拉选择）

```rust
use gpui_component::select::*;

pub struct MyForm {
    selected: Option<String>,
}

impl Render for MyForm {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let options = vec![
            SelectItem::new("apple", "Apple"),
            SelectItem::new("banana", "Banana"),
            SelectItem::new("orange", "Orange"),
        ];

        div().child(
            Select::new("fruit-select", options)
                .selected(self.selected.clone())
                .on_change(cx.listener(|this, value, _, cx| {
                    this.selected = Some(value.clone());
                    cx.notify();
                }))
        )
    }
}
```

### Switch（开关）

```rust
use gpui_component::switch::*;

pub struct Settings {
    notifications_enabled: bool,
}

impl Render for Settings {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .h_flex()
            .gap_2()
            .items_center()
            .child(Label::new("Enable Notifications"))
            .child(
                Switch::new("notifications")
                    .checked(self.notifications_enabled)
                    .on_click(cx.listener(|this, checked, _, cx| {
                        this.notifications_enabled = *checked;
                        cx.notify();
                    }))
            )
    }
}
```

### Slider（滑块）

```rust
use gpui_component::slider::*;

pub struct VolumeControl {
    volume: f32,  // 0.0 - 1.0
}

impl Render for VolumeControl {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .v_flex()
            .gap_2()
            .child(Label::new(format!("Volume: {:.0}%", self.volume * 100.0)))
            .child(
                Slider::new("volume")
                    .value(self.volume)
                    .min(0.0)
                    .max(1.0)
                    .step(0.01)
                    .on_change(cx.listener(|this, value, _, cx| {
                        this.volume = *value;
                        cx.notify();
                    }))
            )
    }
}
```

---

## 高级组件

### Table（表格）

gpui-component 提供高性能虚拟化表格，支持大数据集：

```rust
use gpui_component::table::*;

#[derive(Clone)]
struct User {
    id: u64,
    name: String,
    email: String,
}

pub struct UserTable {
    users: Vec<User>,
}

impl Render for UserTable {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let columns = vec![
            TableColumn::new("ID", ColWidth::Fixed(px(80.0))),
            TableColumn::new("Name", ColWidth::Flex(1.0)),
            TableColumn::new("Email", ColWidth::Flex(2.0)),
        ];

        Table::new("user-table")
            .columns(columns)
            .rows(self.users.len())
            .render_row(|index, window, cx| {
                let user = &self.users[index];
                TableRow::new()
                    .cell(Label::new(user.id.to_string()))
                    .cell(Label::new(&user.name))
                    .cell(Label::new(&user.email))
            })
    }
}
```

### List（列表）

虚拟化列表，适合显示大量数据：

```rust
use gpui_component::list::*;

pub struct MessageList {
    messages: Vec<String>,
}

impl Render for MessageList {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        List::new("messages")
            .items(self.messages.len())
            .render_item(|index, window, cx| {
                ListItem::new(("msg", index))
                    .child(Label::new(&self.messages[index]))
            })
    }
}
```

### Dialog（对话框）

```rust
use gpui_component::dialog::*;

pub struct MyView;

impl MyView {
    fn show_dialog(&mut self, window: &mut Window, cx: &mut Context<Self>) {
        // 打开对话框
        Dialog::open(window, cx, |dialog, window, cx| {
            dialog
                .title("Confirm Delete")
                .child(
                    div()
                        .p_4()
                        .child("Are you sure you want to delete this item?")
                )
                .footer(
                    div()
                        .h_flex()
                        .gap_2()
                        .justify_end()
                        .child(
                            Button::new("cancel")
                                .label("Cancel")
                                .on_click(|_, window, cx| {
                                    Dialog::close(window, cx);
                                })
                        )
                        .child(
                            Button::new("delete")
                                .danger()
                                .label("Delete")
                                .on_click(|_, window, cx| {
                                    println!("Deleted!");
                                    Dialog::close(window, cx);
                                })
                        )
                )
        });
    }
}
```

### Notification（通知）

```rust
use gpui_component::notification::*;

pub struct MyView;

impl MyView {
    fn show_notification(&mut self, window: &mut Window, cx: &mut Context<Self>) {
        // 显示成功通知
        Notification::success(window, cx)
            .title("Success!")
            .message("Your changes have been saved.")
            .show();

        // 显示错误通知
        Notification::error(window, cx)
            .title("Error")
            .message("Failed to save changes.")
            .show();

        // 显示警告通知
        Notification::warning(window, cx)
            .title("Warning")
            .message("This action cannot be undone.")
            .show();
    }
}
```

### Tooltip（工具提示）

```rust
use gpui_component::tooltip::*;

div()
    .child(
        Button::new("help-btn")
            .icon(Icon::new(IconName::Help))
            .tooltip(|window, cx| {
                Tooltip::new("Click for help")
            })
    )
```

### Popover（弹出层）

```rust
use gpui_component::popover::*;

pub struct MyView {
    popover_open: bool,
}

impl Render for MyView {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div().child(
            Popover::new("my-popover")
                .trigger(
                    Button::new("trigger")
                        .label("Open Popover")
                )
                .content(|window, cx| {
                    div()
                        .p_4()
                        .child("Popover content here")
                })
        )
    }
}
```

---

## 主题系统

### 1. 访问主题

```rust
use gpui_component::ActiveTheme;

impl Render for MyView {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let theme = cx.theme();

        div()
            .bg(theme.background)
            .text_color(theme.foreground)
            .border_1()
            .border_color(theme.border)
            .child("Themed content")
    }
}
```

### 2. 可用的主题颜色

```rust
theme.background          // 背景色
theme.foreground          // 前景色（文字）
theme.border              // 边框色
theme.muted               // 静音色（次要背景）
theme.muted_foreground    // 静音前景色（次要文字）
theme.primary             // 主色调
theme.primary_foreground  // 主色调文字
theme.secondary           // 次要色
theme.destructive         // 破坏性操作（删除等）
theme.warning             // 警告色
theme.success             // 成功色
theme.info                // 信息色
theme.accent              // 强调色
theme.card                // 卡片背景
theme.popover             // 弹出层背景
theme.input               // 输入框背景
```

### 3. 切换主题

```rust
use gpui_component::theme::{Theme, ThemeMode};

pub struct ThemeToggle;

impl Render for ThemeToggle {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let current_mode = Theme::mode(cx);

        div().child(
            Button::new("theme-toggle")
                .label(match current_mode {
                    ThemeMode::Dark => "Switch to Light",
                    ThemeMode::Light => "Switch to Dark",
                })
                .on_click(|_, _, cx| {
                    let new_mode = match Theme::mode(cx) {
                        ThemeMode::Dark => ThemeMode::Light,
                        ThemeMode::Light => ThemeMode::Dark,
                    };
                    Theme::change(new_mode, cx);
                })
        )
    }
}
```

### 4. 自定义主题

```rust
use gpui_component::theme::*;

// 创建自定义主题
let custom_theme = ThemeColor {
    background: Hsla::from_hex("#1e1e1e").unwrap(),
    foreground: Hsla::from_hex("#d4d4d4").unwrap(),
    primary: Hsla::from_hex("#0e639c").unwrap(),
    // ... 其他颜色
};

// 应用主题
Theme::sync_system_appearance(false, cx);
Theme::update(custom_theme, cx);
```

---

## Dock 布局

Dock 系统是 gpui-component 的强大功能，提供类似 IDE 的面板布局：

### 1. 定义 Panel

```rust
use gpui::*;
use gpui_component::dock::*;

pub struct MyPanel {
    focus_handle: FocusHandle,
}

impl MyPanel {
    pub fn new(_window: &mut Window, cx: &mut Context<Self>) -> Self {
        Self {
            focus_handle: cx.focus_handle(),
        }
    }
}

// 实现 Panel trait
impl Panel for MyPanel {
    fn panel_name(&self) -> &'static str {
        "MyPanel"
    }

    fn title(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        "My Panel"
    }

    fn closable(&self, _cx: &App) -> bool {
        true  // 可关闭
    }

    fn zoomable(&self, _cx: &App) -> Option<PanelControl> {
        Some(PanelControl::Zoom)  // 可最大化
    }

    fn dump(&self, _cx: &App) -> PanelState {
        PanelState::new(self)
    }
}

impl EventEmitter<PanelEvent> for MyPanel {}

impl Focusable for MyPanel {
    fn focus_handle(&self, _cx: &App) -> FocusHandle {
        self.focus_handle.clone()
    }
}

impl Render for MyPanel {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .track_focus(&self.focus_handle)
            .size_full()
            .bg(cx.theme().background)
            .p_4()
            .child("Panel content here")
    }
}
```

### 2. 注册 Panel

```rust
use gpui_component::dock::PanelRegistry;

fn main() {
    let app = Application::new();

    app.run(move |cx| {
        gpui_component::init(cx);

        // 注册 Panel
        PanelRegistry::global_mut(cx).register::<MyPanel>("MyPanel");

        // ...
    });
}
```

### 3. 使用 DockArea

```rust
use gpui::*;
use gpui_component::dock::*;

pub struct AppWithDock {
    dock_area: Entity<DockArea>,
}

impl AppWithDock {
    pub fn new(window: &mut Window, cx: &mut Context<Self>) -> Self {
        // 创建面板
        let left_panel = cx.new(|window, cx| MyPanel::new(window, cx));
        let center_panel = cx.new(|window, cx| CenterPanel::new(window, cx));
        let right_panel = cx.new(|window, cx| RightPanel::new(window, cx));

        // 创建 DockArea
        let dock_area = cx.new(|window, cx| {
            DockArea::new(
                "my-dock",
                center_panel.into(),
                window,
                cx,
            )
            .left_dock(DockItem::panel(left_panel.into()))
            .right_dock(DockItem::panel(right_panel.into()))
        });

        Self { dock_area }
    }
}

impl Render for AppWithDock {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        self.dock_area.clone()
    }
}
```

### 4. DockItem 布局

```rust
use gpui_component::dock::*;

// 单个面板
DockItem::panel(my_panel.into())

// Tab 布局（多个面板在标签页中）
DockItem::tabs(
    vec![panel1.into(), panel2.into(), panel3.into()],
    0,  // 默认激活第一个
)

// Split 布局（分割面板）
DockItem::split(
    Axis::Horizontal,  // 水平分割
    vec![
        DockItem::panel(left_panel.into()),
        DockItem::panel(right_panel.into()),
    ],
    None,  // 无初始大小
)

// 复杂嵌套布局
DockItem::split(
    Axis::Vertical,
    vec![
        DockItem::tabs(vec![panel1.into(), panel2.into()], 0),
        DockItem::split(
            Axis::Horizontal,
            vec![panel3.into(), panel4.into()],
            None,
        ),
    ],
    None,
)
```

---

## 实战示例

### 示例 1: 待办事项应用

```rust
use gpui::*;
use gpui_component::{button::*, checkbox::*, input::*, *};

#[derive(Clone)]
struct Todo {
    id: u64,
    text: String,
    completed: bool,
}

pub struct TodoApp {
    todos: Vec<Todo>,
    input_state: Entity<InputState>,
    next_id: u64,
}

impl TodoApp {
    pub fn new(window: &mut Window, cx: &mut Context<Self>) -> Self {
        Self {
            todos: vec![],
            input_state: cx.new(|cx| {
                InputState::new(window, cx).placeholder("What needs to be done?")
            }),
            next_id: 1,
        }
    }

    fn add_todo(&mut self, _window: &mut Window, cx: &mut Context<Self>) {
        let input = self.input_state.read(cx);
        let text = input.text().to_string();

        if !text.trim().is_empty() {
            self.todos.push(Todo {
                id: self.next_id,
                text,
                completed: false,
            });
            self.next_id += 1;

            // 清空输入框
            self.input_state.update(cx, |input, cx| {
                input.clear(cx);
            });

            cx.notify();
        }
    }

    fn toggle_todo(&mut self, id: u64, _window: &mut Window, cx: &mut Context<Self>) {
        if let Some(todo) = self.todos.iter_mut().find(|t| t.id == id) {
            todo.completed = !todo.completed;
            cx.notify();
        }
    }

    fn delete_todo(&mut self, id: u64, _window: &mut Window, cx: &mut Context<Self>) {
        self.todos.retain(|t| t.id != id);
        cx.notify();
    }
}

impl Render for TodoApp {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .size_full()
            .v_flex()
            .gap_4()
            .p_8()
            .bg(cx.theme().background)
            .child(
                // 标题
                div()
                    .text_3xl()
                    .font_bold()
                    .child("Todo App")
            )
            .child(
                // 输入区域
                div()
                    .h_flex()
                    .gap_2()
                    .child(
                        Input::new("todo-input", self.input_state.clone())
                            .w_full()
                    )
                    .child(
                        Button::new("add-btn")
                            .primary()
                            .label("Add")
                            .on_click(cx.listener(Self::add_todo))
                    )
            )
            .child(
                // 待办列表
                div()
                    .v_flex()
                    .gap_2()
                    .children(
                        self.todos.iter().map(|todo| {
                            let todo_id = todo.id;
                            let completed = todo.completed;

                            div()
                                .id(("todo", todo.id))
                                .h_flex()
                                .gap_2()
                                .items_center()
                                .p_2()
                                .rounded_md()
                                .bg(cx.theme().card)
                                .child(
                                    Checkbox::new(("todo-check", todo.id))
                                        .checked(completed)
                                        .on_click(cx.listener(move |this, _, window, cx| {
                                            this.toggle_todo(todo_id, window, cx);
                                        }))
                                )
                                .child(
                                    Label::new(&todo.text)
                                        .when(completed, |label| {
                                            label.line_through()
                                        })
                                )
                                .child(
                                    div().flex_1()  // spacer
                                )
                                .child(
                                    ButtonIcon::new(IconName::X)
                                        .ghost()
                                        .on_click(cx.listener(move |this, _, window, cx| {
                                            this.delete_todo(todo_id, window, cx);
                                        }))
                                )
                        })
                    )
            )
    }
}
```

### 示例 2: 设置面板

```rust
use gpui::*;
use gpui_component::*;

pub struct SettingsPanel {
    theme_mode: ThemeMode,
    notifications_enabled: bool,
    auto_save: bool,
}

impl SettingsPanel {
    pub fn new(cx: &mut Context<Self>) -> Self {
        Self {
            theme_mode: Theme::mode(cx),
            notifications_enabled: true,
            auto_save: false,
        }
    }
}

impl Render for SettingsPanel {
    fn render(&mut self, _: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .size_full()
            .v_flex()
            .gap_6()
            .p_8()
            .bg(cx.theme().background)
            .child(
                // 标题
                Label::new("Settings")
                    .text_size(TextSize::XLarge)
            )
            .child(
                // 主题设置
                div()
                    .v_flex()
                    .gap_2()
                    .child(Label::new("Appearance"))
                    .child(
                        div()
                            .h_flex()
                            .gap_2()
                            .child(
                                Button::new("theme-light")
                                    .label("Light")
                                    .when(self.theme_mode == ThemeMode::Light, |btn| {
                                        btn.primary()
                                    })
                                    .on_click(cx.listener(|this, _, _, cx| {
                                        this.theme_mode = ThemeMode::Light;
                                        Theme::change(ThemeMode::Light, cx);
                                        cx.notify();
                                    }))
                            )
                            .child(
                                Button::new("theme-dark")
                                    .label("Dark")
                                    .when(self.theme_mode == ThemeMode::Dark, |btn| {
                                        btn.primary()
                                    })
                                    .on_click(cx.listener(|this, _, _, cx| {
                                        this.theme_mode = ThemeMode::Dark;
                                        Theme::change(ThemeMode::Dark, cx);
                                        cx.notify();
                                    }))
                            )
                    )
            )
            .child(Divider::horizontal())
            .child(
                // 通知设置
                div()
                    .h_flex()
                    .justify_between()
                    .items_center()
                    .child(
                        div()
                            .v_flex()
                            .gap_1()
                            .child(Label::new("Notifications"))
                            .child(
                                Label::new("Enable desktop notifications")
                                    .text_size(TextSize::Small)
                                    .color(cx.theme().muted_foreground)
                            )
                    )
                    .child(
                        switch::Switch::new("notifications")
                            .checked(self.notifications_enabled)
                            .on_click(cx.listener(|this, checked, _, cx| {
                                this.notifications_enabled = *checked;
                                cx.notify();
                            }))
                    )
            )
            .child(
                // 自动保存
                div()
                    .h_flex()
                    .justify_between()
                    .items_center()
                    .child(
                        div()
                            .v_flex()
                            .gap_1()
                            .child(Label::new("Auto Save"))
                            .child(
                                Label::new("Automatically save changes")
                                    .text_size(TextSize::Small)
                                    .color(cx.theme().muted_foreground)
                            )
                    )
                    .child(
                        switch::Switch::new("auto-save")
                            .checked(self.auto_save)
                            .on_click(cx.listener(|this, checked, _, cx| {
                                this.auto_save = *checked;
                                cx.notify();
                            }))
                    )
            )
    }
}
```

---

## 学习建议

### 1. 从简单开始

1. 先掌握基础组件：Button, Label, Icon
2. 理解布局系统：flex, gap, padding
3. 学习表单组件：Input, Checkbox, Select
4. 尝试高级组件：Table, Dialog, Dock

### 2. 参考 Story Gallery

运行 Story Gallery 查看所有组件示例：

```bash
cd /Users/yifange/playground/gpui-component
cargo run
```

### 3. 阅读源码

```bash
# 组件源码
/Users/yifange/playground/gpui-component/crates/ui/src/

# 示例代码
/Users/yifange/playground/gpui-component/examples/
```

### 4. 实践项目

- **待办应用**: 练习表单和列表
- **设置面板**: 练习主题和状态管理
- **文件浏览器**: 练习 Tree 和 Dock 布局
- **代码编辑器**: 深入 Input 和语法高亮

---

## 常见问题

### Q1: 为什么必须使用 Root？

`Root` 管理全局 UI 元素（Sheet、Dialog、Notification）和键盘导航。不使用 `Root` 会导致这些功能无法工作。

### Q2: Input 组件太复杂，有简单的吗？

gpui-component 的 `Input` 是完整的代码编辑器。如果只需要简单文本输入，可以使用 GPUI 的原生 `div().contenteditable()` 或自己封装。

### Q3: 如何自定义组件样式？

所有组件都返回 `impl IntoElement`，可以继续链式调用样式方法：

```rust
Button::new("btn")
    .label("Custom")
    .w(px(200.0))
    .bg(cx.theme().accent)
```

### Q4: 性能如何优化？

- 使用虚拟化组件：`Table`, `List`
- 避免不必要的 `cx.notify()`
- 大数据用 `Entity<T>` 隔离

### Q5: 如何贡献组件？

参考 [CONTRIBUTING.md](https://github.com/longbridge/gpui-component/blob/main/CONTRIBUTING.md)

---

## 资源链接

- [gpui-component GitHub](https://github.com/longbridge/gpui-component)
- [GPUI 文档](https://gpui.rs)
- [Lucide Icons](https://lucide.dev)
- [Zed 编辑器](https://github.com/zed-industries/zed)

---

*教程创建时间: 2026-02-12*
*版本: gpui-component 0.5.1*
*组件数量: 60+*
