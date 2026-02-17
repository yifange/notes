# gpui-component 组件库

> gpui-component 是基于 GPUI 构建的综合 UI 组件库，提供 60+ 跨平台桌面组件

## 目录

- [1. 简介与安装](#1-简介与安装)
- [2. Root 系统](#2-root-系统)
- [3. 主题系统](#3-主题系统)
- [4. 基础组件](#4-基础组件)
- [5. 布局组件](#5-布局组件)
- [6. 表单组件](#6-表单组件)
- [7. 高级组件](#7-高级组件)
- [8. Dock 布局系统](#8-dock-布局系统)
- [Pitfalls 陷阱](#pitfalls-陷阱)
- [Best Practices 最佳实践](#best-practices-最佳实践)
- [Case Studies 案例研究](#case-studies-案例研究)

---

## 1. 简介与安装

### 组件库概览

gpui-component 提供以下类型的组件：

| 类别 | 组件 |
|------|------|
| 基础 | Button, Icon, Text, Badge, Avatar, Indicator |
| 布局 | Stack, Container, Divider, Resizable |
| 导航 | Tab, Breadcrumb, Sidebar, Dock |
| 表单 | Input, Checkbox, Radio, Switch, Slider, DatePicker |
| 反馈 | Modal, Drawer, Notification, Tooltip, Popover |
| 数据展示 | Table, List, Tree, Calendar |

### 安装

```toml
# Cargo.toml
[dependencies]
gpui = { git = "https://github.com/zed-industries/zed" }
gpui_component = { git = "https://github.com/longbridge/gpui-component" }
```

### 最小应用

```rust
use gpui::*;
use gpui_component::*;

fn main() {
    App::new().run(|cx: &mut AppContext| {
        // 初始化组件库
        gpui_component::init(cx);

        // 设置主题
        cx.set_global(Theme::light());

        cx.open_window(
            WindowOptions {
                window_bounds: Some(WindowBounds::Windowed(Bounds::centered(
                    None,
                    size(px(800.0), px(600.0)),
                    cx,
                ))),
                ..Default::default()
            },
            |cx| {
                // Root 是组件库的根视图
                Root::new(cx.new_view(|_cx| MyApp::new()))
            },
        )
        .unwrap();
    });
}

struct MyApp;

impl MyApp {
    fn new() -> Self {
        Self
    }
}

impl Render for MyApp {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .size_full()
            .flex()
            .items_center()
            .justify_center()
            .child(
                Button::primary("Click Me")
                    .on_click(|_, cx| {
                        println!("Button clicked!");
                    })
            )
    }
}
```

---

## 2. Root 系统

### Root 组件

Root 是 gpui-component 应用的根视图，负责：
- 管理模态框（Modal）
- 管理抽屉（Drawer）
- 管理通知（Notification）
- 提供全局样式上下文

```rust
use gpui_component::Root;

cx.open_window(options, |cx| {
    Root::new(cx.new_view(|_cx| MyApp::new()))
});
```

### 模态框管理

```rust
use gpui_component::{Root, Modal, ModalBuilder};

// 打开模态框
fn open_modal(cx: &mut ViewContext<Self>) {
    Root::open_modal(cx, |modal, cx| {
        modal
            .title("Confirm Action")
            .child(div().child("Are you sure?"))
            .footer(
                div()
                    .flex()
                    .gap(px(8.0))
                    .child(
                        Button::secondary("Cancel")
                            .on_click(|_, cx| {
                                Root::close_modal(cx);
                            })
                    )
                    .child(
                        Button::primary("Confirm")
                            .on_click(|_, cx| {
                                // 执行操作
                                Root::close_modal(cx);
                            })
                    )
            )
    });
}
```

### 抽屉管理

```rust
use gpui_component::{Root, Drawer, DrawerPlacement};

// 打开侧边抽屉
fn open_drawer(cx: &mut ViewContext<Self>) {
    Root::open_drawer(cx, |drawer, cx| {
        drawer
            .placement(DrawerPlacement::Right)
            .width(px(300.0))
            .title("Settings")
            .child(
                div()
                    .flex_col()
                    .gap(px(16.0))
                    .child(settings_form(cx))
            )
    });
}
```

### 通知系统

```rust
use gpui_component::{Root, Notification, NotificationVariant};

// 显示通知
fn show_notification(cx: &mut ViewContext<Self>) {
    Root::add_notification(cx, |notification| {
        notification
            .variant(NotificationVariant::Success)
            .title("Success!")
            .description("Your changes have been saved.")
            .duration(Duration::from_secs(3))
    });
}

// 不同类型的通知
Root::add_notification(cx, |n| n.variant(NotificationVariant::Info).title("Info"));
Root::add_notification(cx, |n| n.variant(NotificationVariant::Warning).title("Warning"));
Root::add_notification(cx, |n| n.variant(NotificationVariant::Error).title("Error"));
```

---

## 3. 主题系统

### 内置主题

```rust
use gpui_component::{Theme, ThemeMode};

// 应用主题
cx.set_global(Theme::light());  // 浅色主题
cx.set_global(Theme::dark());   // 深色主题

// 检查当前主题
let theme = cx.global::<Theme>();
let is_dark = theme.mode == ThemeMode::Dark;
```

### 自定义颜色

```rust
use gpui_component::theme::*;

// 使用主题颜色
impl Render for MyComponent {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let theme = cx.global::<Theme>();

        div()
            .bg(theme.background)
            .text_color(theme.foreground)
            .border_color(theme.border)
            .child("Themed content")
    }
}
```

### 主题切换

```rust
use gpui_component::{Theme, ThemeMode};

struct ThemeToggle;

impl Render for ThemeToggle {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let is_dark = cx.global::<Theme>().mode == ThemeMode::Dark;

        Button::ghost(if is_dark { "🌙" } else { "☀️" })
            .on_click(|_, cx| {
                let current = cx.global::<Theme>().mode;
                let new_theme = match current {
                    ThemeMode::Light => Theme::dark(),
                    ThemeMode::Dark => Theme::light(),
                };
                cx.set_global(new_theme);
            })
    }
}
```

---

## 4. 基础组件

### Button 按钮

```rust
use gpui_component::Button;

// 按钮变体
Button::primary("Primary")         // 主要按钮
Button::secondary("Secondary")     // 次要按钮
Button::outline("Outline")         // 轮廓按钮
Button::ghost("Ghost")             // 幽灵按钮
Button::link("Link")               // 链接按钮
Button::danger("Delete")           // 危险按钮

// 按钮尺寸
Button::primary("Small").size(ButtonSize::Small)
Button::primary("Medium").size(ButtonSize::Medium)
Button::primary("Large").size(ButtonSize::Large)

// 带图标
Button::primary("Save")
    .icon(Icon::new(IconName::Check))

Button::ghost("")
    .icon(Icon::new(IconName::Menu))  // 仅图标

// 加载状态
Button::primary("Submit")
    .loading(self.is_submitting)

// 禁用状态
Button::primary("Disabled")
    .disabled(true)

// 点击处理
Button::primary("Click Me")
    .on_click(cx.listener(|this, _, cx| {
        this.handle_click(cx);
    }))
```

### Icon 图标

```rust
use gpui_component::{Icon, IconName};

// 使用内置图标
Icon::new(IconName::Check)
Icon::new(IconName::Close)
Icon::new(IconName::Search)
Icon::new(IconName::ChevronRight)
Icon::new(IconName::Menu)

// 设置尺寸和颜色
Icon::new(IconName::Star)
    .size(px(24.0))
    .color(yellow())

// 自定义 SVG
Icon::from_svg(include_str!("icons/custom.svg"))
```

### Text 文本

```rust
use gpui_component::{Text, TextSize};

// 基本文本
Text::new("Hello World")

// 尺寸
Text::new("Small").size(TextSize::Small)
Text::new("Medium").size(TextSize::Medium)
Text::new("Large").size(TextSize::Large)

// 样式
Text::new("Bold").weight(FontWeight::BOLD)
Text::new("Italic").italic(true)
Text::new("Colored").color(red())
```

### Badge 徽章

```rust
use gpui_component::{Badge, BadgeVariant};

// 徽章变体
Badge::new("Default")
Badge::new("Primary").variant(BadgeVariant::Primary)
Badge::new("Success").variant(BadgeVariant::Success)
Badge::new("Warning").variant(BadgeVariant::Warning)
Badge::new("Danger").variant(BadgeVariant::Danger)

// 数字徽章
Badge::new("99+")
```

### Avatar 头像

```rust
use gpui_component::{Avatar, AvatarSize};

// 图片头像
Avatar::new("https://example.com/avatar.jpg")

// 文字头像
Avatar::new("AB")  // 显示首字母

// 尺寸
Avatar::new("https://...").size(AvatarSize::Small)
Avatar::new("https://...").size(AvatarSize::Medium)
Avatar::new("https://...").size(AvatarSize::Large)

// 圆形/方形
Avatar::new("https://...").rounded(true)   // 圆形
Avatar::new("https://...").rounded(false)  // 方形
```

### Tooltip 工具提示

```rust
use gpui_component::Tooltip;

// 基本工具提示
Button::ghost("?")
    .tooltip(|cx| Tooltip::new("This is help text"))

// 带快捷键
Button::primary("Save")
    .tooltip(|cx| {
        Tooltip::new("Save file")
            .key_binding("Cmd+S")
    })
```

---

## 5. 布局组件

### Stack 堆栈

```rust
use gpui_component::{h_stack, v_stack, HStack, VStack};

// 水平堆栈
h_stack()
    .gap(px(8.0))
    .child(Button::primary("One"))
    .child(Button::primary("Two"))
    .child(Button::primary("Three"))

// 垂直堆栈
v_stack()
    .gap(px(16.0))
    .child(Text::new("Title"))
    .child(Text::new("Description"))
    .child(Button::primary("Action"))

// 对齐
h_stack()
    .items_center()      // 垂直居中
    .justify_between()   // 水平两端对齐
    .child(...)
```

### Container 容器

```rust
use gpui_component::Container;

Container::new()
    .max_width(px(1200.0))
    .padding(px(24.0))
    .child(content)
```

### Divider 分割线

```rust
use gpui_component::Divider;

// 水平分割线
v_stack()
    .child(section_1)
    .child(Divider::horizontal())
    .child(section_2)

// 垂直分割线
h_stack()
    .child(left_panel)
    .child(Divider::vertical())
    .child(right_panel)

// 带文字
Divider::horizontal().label("OR")
```

### Resizable 可调整大小

```rust
use gpui_component::{Resizable, ResizableHandle};

Resizable::horizontal()
    .child(
        Panel::new()
            .initial_size(px(200.0))
            .min_size(px(100.0))
            .max_size(px(400.0))
            .child(sidebar)
    )
    .child(ResizableHandle::new())
    .child(
        Panel::new()
            .flex_grow(1.0)
            .child(main_content)
    )
```

### Scrollable 滚动

```rust
use gpui_component::Scrollable;

Scrollable::vertical()
    .child(
        v_stack()
            .children((0..100).map(|i| {
                div().child(format!("Item {}", i))
            }))
    )

Scrollable::horizontal()
    .child(wide_content)

Scrollable::both()
    .child(large_content)
```

---

## 6. 表单组件

### Input 输入框

```rust
use gpui_component::{Input, InputEvent};

struct FormState {
    name: String,
}

impl Render for FormState {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        Input::new()
            .value(&self.name)
            .placeholder("Enter your name")
            .on_change(cx.listener(|this, event: &InputEvent, cx| {
                this.name = event.value.clone();
                cx.notify();
            }))
    }
}

// 带标签
v_stack()
    .gap(px(4.0))
    .child(Text::new("Email").size(TextSize::Small))
    .child(
        Input::new()
            .value(&self.email)
            .placeholder("name@example.com")
            .input_type(InputType::Email)
    )

// 密码输入
Input::new()
    .input_type(InputType::Password)
    .placeholder("Enter password")

// 带图标
Input::new()
    .prefix(Icon::new(IconName::Search))
    .placeholder("Search...")

// 带按钮
Input::new()
    .suffix(
        Button::ghost("")
            .icon(Icon::new(IconName::Eye))
    )
    .input_type(InputType::Password)

// 禁用/只读
Input::new().disabled(true)
Input::new().readonly(true)

// 错误状态
Input::new()
    .value(&self.email)
    .error(if self.email_error.is_some() { true } else { false })
    .error_message(self.email_error.as_deref())
```

### TextArea 多行文本

```rust
use gpui_component::TextArea;

TextArea::new()
    .value(&self.description)
    .placeholder("Enter description...")
    .rows(5)
    .on_change(cx.listener(|this, event, cx| {
        this.description = event.value.clone();
        cx.notify();
    }))
```

### Checkbox 复选框

```rust
use gpui_component::Checkbox;

Checkbox::new()
    .checked(self.agree_to_terms)
    .label("I agree to the terms")
    .on_change(cx.listener(|this, checked, cx| {
        this.agree_to_terms = *checked;
        cx.notify();
    }))

// 部分选中（用于全选/部分选）
Checkbox::new()
    .checked(all_selected)
    .indeterminate(some_selected && !all_selected)
```

### Radio 单选按钮

```rust
use gpui_component::{Radio, RadioGroup};

RadioGroup::new()
    .value(&self.selected_option)
    .on_change(cx.listener(|this, value, cx| {
        this.selected_option = value.clone();
        cx.notify();
    }))
    .child(Radio::new("option1").label("Option 1"))
    .child(Radio::new("option2").label("Option 2"))
    .child(Radio::new("option3").label("Option 3"))
```

### Switch 开关

```rust
use gpui_component::Switch;

Switch::new()
    .checked(self.notifications_enabled)
    .on_change(cx.listener(|this, checked, cx| {
        this.notifications_enabled = *checked;
        cx.notify();
    }))

// 带标签
h_stack()
    .items_center()
    .justify_between()
    .child(Text::new("Enable notifications"))
    .child(
        Switch::new()
            .checked(self.notifications_enabled)
            .on_change(...)
    )
```

### Select 选择器

```rust
use gpui_component::{Select, SelectOption};

Select::new()
    .value(&self.selected_country)
    .placeholder("Select a country")
    .options(vec![
        SelectOption::new("us", "United States"),
        SelectOption::new("uk", "United Kingdom"),
        SelectOption::new("ca", "Canada"),
        SelectOption::new("au", "Australia"),
    ])
    .on_change(cx.listener(|this, value, cx| {
        this.selected_country = value.clone();
        cx.notify();
    }))

// 可搜索
Select::new()
    .searchable(true)
    .options(countries)
```

### Slider 滑块

```rust
use gpui_component::Slider;

Slider::new()
    .value(self.volume)
    .min(0.0)
    .max(100.0)
    .step(1.0)
    .on_change(cx.listener(|this, value, cx| {
        this.volume = *value;
        cx.notify();
    }))

// 范围滑块
Slider::range()
    .value((self.min_price, self.max_price))
    .min(0.0)
    .max(1000.0)
```

### DatePicker 日期选择器

```rust
use gpui_component::DatePicker;
use chrono::NaiveDate;

DatePicker::new()
    .value(self.selected_date)
    .placeholder("Select date")
    .on_change(cx.listener(|this, date: Option<NaiveDate>, cx| {
        this.selected_date = date;
        cx.notify();
    }))

// 日期范围
DatePicker::range()
    .value((self.start_date, self.end_date))
    .on_change(...)
```

---

## 7. 高级组件

### Modal 模态框

```rust
use gpui_component::{Modal, ModalSize};

// 在 Root 中打开
Root::open_modal(cx, |modal, cx| {
    modal
        .size(ModalSize::Medium)
        .title("Edit Profile")
        .closable(true)
        .child(
            v_stack()
                .gap(px(16.0))
                .child(
                    Input::new()
                        .label("Name")
                        .value(&self.name)
                )
                .child(
                    Input::new()
                        .label("Email")
                        .value(&self.email)
                )
        )
        .footer(
            h_stack()
                .gap(px(8.0))
                .justify_end()
                .child(Button::secondary("Cancel").on_click(|_, cx| Root::close_modal(cx)))
                .child(Button::primary("Save").on_click(|_, cx| {
                    // Save logic
                    Root::close_modal(cx);
                }))
        )
});
```

### Popover 弹出框

```rust
use gpui_component::{Popover, PopoverTrigger};

Popover::new()
    .trigger(
        Button::outline("Options")
    )
    .content(|cx| {
        v_stack()
            .gap(px(4.0))
            .child(Button::ghost("Edit").on_click(...))
            .child(Button::ghost("Duplicate").on_click(...))
            .child(Divider::horizontal())
            .child(Button::ghost("Delete").color(red()).on_click(...))
    })
```

### ContextMenu 右键菜单

```rust
use gpui_component::ContextMenu;

div()
    .context_menu(|cx| {
        ContextMenu::new()
            .item("Cut", Some("Cmd+X"), |cx| {})
            .item("Copy", Some("Cmd+C"), |cx| {})
            .item("Paste", Some("Cmd+V"), |cx| {})
            .separator()
            .item("Delete", None, |cx| {})
    })
    .child(content)
```

### Tabs 标签页

```rust
use gpui_component::{Tabs, Tab};

struct MyTabs {
    active_tab: String,
}

impl Render for MyTabs {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        v_stack()
            .child(
                Tabs::new()
                    .value(&self.active_tab)
                    .on_change(cx.listener(|this, value, cx| {
                        this.active_tab = value.clone();
                        cx.notify();
                    }))
                    .child(Tab::new("general").label("General"))
                    .child(Tab::new("security").label("Security"))
                    .child(Tab::new("notifications").label("Notifications"))
            )
            .child(
                match self.active_tab.as_str() {
                    "general" => div().child("General settings"),
                    "security" => div().child("Security settings"),
                    "notifications" => div().child("Notification settings"),
                    _ => div(),
                }
            )
    }
}
```

### Table 表格

```rust
use gpui_component::{Table, TableColumn, TableRow};

#[derive(Clone)]
struct User {
    id: usize,
    name: String,
    email: String,
    role: String,
}

impl Render for UsersTable {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        Table::new()
            .columns(vec![
                TableColumn::new("name", "Name").width(px(200.0)),
                TableColumn::new("email", "Email").flex(1.0),
                TableColumn::new("role", "Role").width(px(100.0)),
                TableColumn::new("actions", "").width(px(80.0)),
            ])
            .rows(self.users.iter().map(|user| {
                TableRow::new(&user.id.to_string())
                    .cell("name", Text::new(&user.name))
                    .cell("email", Text::new(&user.email))
                    .cell("role", Badge::new(&user.role))
                    .cell("actions",
                        Button::ghost("")
                            .icon(Icon::new(IconName::MoreVertical))
                    )
            }))
            .sortable(true)
            .on_sort(cx.listener(|this, sort, cx| {
                this.sort_users(sort.column, sort.direction, cx);
            }))
    }
}
```

### Tree 树形结构

```rust
use gpui_component::{Tree, TreeNode};

struct FileTree {
    nodes: Vec<TreeNode<PathBuf>>,
    expanded: HashSet<PathBuf>,
    selected: Option<PathBuf>,
}

impl Render for FileTree {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        Tree::new()
            .nodes(&self.nodes)
            .expanded(&self.expanded)
            .selected(self.selected.as_ref())
            .on_toggle(cx.listener(|this, path, cx| {
                if this.expanded.contains(path) {
                    this.expanded.remove(path);
                } else {
                    this.expanded.insert(path.clone());
                }
                cx.notify();
            }))
            .on_select(cx.listener(|this, path, cx| {
                this.selected = Some(path.clone());
                cx.notify();
            }))
            .render_node(|node, cx| {
                h_stack()
                    .gap(px(4.0))
                    .child(Icon::new(if node.is_dir { IconName::Folder } else { IconName::File }))
                    .child(Text::new(&node.label))
            })
    }
}
```

---

## 8. Dock 布局系统

### 概述

Dock 系统提供类似 IDE 的面板布局，支持：
- 可拖拽的面板
- 分割视图
- 标签页分组
- 可折叠侧边栏

### 基本结构

```rust
use gpui_component::dock::*;

struct MyWorkspace {
    dock_area: View<DockArea>,
}

impl MyWorkspace {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        let dock_area = cx.new_view(|cx| {
            DockArea::new()
                .left_dock(
                    Dock::new()
                        .size(px(250.0))
                        .min_size(px(150.0))
                        .panel(FileExplorer::new(cx))
                )
                .center(
                    DockItem::tabs(vec![
                        Tab::new(Editor::new("main.rs", cx)),
                        Tab::new(Editor::new("lib.rs", cx)),
                    ])
                )
                .right_dock(
                    Dock::new()
                        .size(px(300.0))
                        .panel(PropertiesPanel::new(cx))
                )
                .bottom_dock(
                    Dock::new()
                        .size(px(200.0))
                        .panel(TerminalPanel::new(cx))
                )
        });

        Self { dock_area }
    }
}

impl Render for MyWorkspace {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .size_full()
            .child(self.dock_area.clone())
    }
}
```

### Panel 面板

```rust
use gpui_component::dock::{Panel, PanelView};

// 定义可 dock 的面板
struct FileExplorer {
    files: Vec<FileEntry>,
}

impl PanelView for FileExplorer {
    fn title(&self, _cx: &ViewContext<Self>) -> String {
        "Explorer".to_string()
    }

    fn icon(&self, _cx: &ViewContext<Self>) -> Option<IconName> {
        Some(IconName::Files)
    }

    fn can_close(&self) -> bool {
        true
    }
}

impl Render for FileExplorer {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        v_stack()
            .size_full()
            .children(self.files.iter().map(|file| {
                self.render_file(file, cx)
            }))
    }
}
```

### 动态添加面板

```rust
impl MyWorkspace {
    fn open_file(&mut self, path: PathBuf, cx: &mut ViewContext<Self>) {
        self.dock_area.update(cx, |dock, cx| {
            dock.add_panel_to_center(
                cx.new_view(|cx| Editor::new(path, cx)),
                cx,
            );
        });
    }

    fn open_terminal(&mut self, cx: &mut ViewContext<Self>) {
        self.dock_area.update(cx, |dock, cx| {
            dock.add_panel_to_bottom(
                cx.new_view(|cx| Terminal::new(cx)),
                cx,
            );
        });
    }
}
```

### 布局保存和恢复

```rust
use gpui_component::dock::DockLayout;

impl MyWorkspace {
    fn save_layout(&self, cx: &ViewContext<Self>) -> DockLayout {
        self.dock_area.read(cx).get_layout()
    }

    fn restore_layout(&mut self, layout: DockLayout, cx: &mut ViewContext<Self>) {
        self.dock_area.update(cx, |dock, cx| {
            dock.restore_layout(layout, cx);
        });
    }
}
```

---

## Pitfalls 陷阱

### 陷阱 1：忘记初始化组件库

```rust
// ❌ 忘记初始化
fn main() {
    App::new().run(|cx: &mut AppContext| {
        // 缺少 gpui_component::init(cx);
        cx.open_window(...);
    });
}

// ✅ 正确初始化
fn main() {
    App::new().run(|cx: &mut AppContext| {
        gpui_component::init(cx);  // 必须调用
        cx.set_global(Theme::dark());
        cx.open_window(...);
    });
}
```

### 陷阱 2：不使用 Root

```rust
// ❌ 直接返回组件（Modal/Drawer/Notification 不工作）
cx.open_window(options, |cx| {
    cx.new_view(|_cx| MyApp::new())
});

// ✅ 使用 Root 包装
cx.open_window(options, |cx| {
    Root::new(cx.new_view(|_cx| MyApp::new()))
});
```

### 陷阱 3：Input 状态管理

```rust
// ❌ 不保存输入值
impl Render for Form {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        Input::new()
            .placeholder("Enter text")
            // 没有 value 和 on_change！
    }
}

// ✅ 正确的双向绑定
struct Form {
    text: String,
}

impl Render for Form {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        Input::new()
            .value(&self.text)
            .on_change(cx.listener(|this, event: &InputEvent, cx| {
                this.text = event.value.clone();
                cx.notify();
            }))
    }
}
```

### 陷阱 4：Modal 中访问父组件状态

```rust
// ❌ 在 Modal 闭包中直接修改 self
fn open_modal(&mut self, cx: &mut ViewContext<Self>) {
    Root::open_modal(cx, |modal, cx| {
        modal.child(
            Button::primary("Save")
                .on_click(|_, cx| {
                    self.save();  // 编译错误！
                })
        )
    });
}

// ✅ 使用消息传递或 Action
fn open_modal(&mut self, cx: &mut ViewContext<Self>) {
    let view = cx.view().clone();

    Root::open_modal(cx, move |modal, cx| {
        let view = view.clone();
        modal.child(
            Button::primary("Save")
                .on_click(move |_, cx| {
                    view.update(cx, |this, cx| {
                        this.save(cx);
                    });
                    Root::close_modal(cx);
                })
        )
    });
}
```

### 陷阱 5：主题访问时机

```rust
// ❌ 在 Global 设置前访问
fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
    let theme = cx.global::<Theme>();  // 可能 panic
    // ...
}

// ✅ 确保在 main 中设置了主题
fn main() {
    App::new().run(|cx: &mut AppContext| {
        gpui_component::init(cx);
        cx.set_global(Theme::dark());  // 设置主题
        cx.open_window(...);
    });
}
```

### 陷阱 6：组件尺寸问题

```rust
// ❌ 组件没有正确占用空间
impl Render for MyPanel {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .child(Table::new().rows(...))  // Table 可能没有高度
    }
}

// ✅ 正确设置容器尺寸
impl Render for MyPanel {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        div()
            .size_full()  // 或设置具体尺寸
            .flex()
            .flex_col()
            .child(
                div()
                    .flex_1()
                    .overflow_y_scroll()
                    .child(Table::new().rows(...))
            )
    }
}
```

### 陷阱 7：事件处理冲突

```rust
// ❌ 外层和内层都处理点击
div()
    .on_click(cx.listener(|this, _, cx| {
        this.select_item(cx);
    }))
    .child(
        Button::ghost("Delete")
            .on_click(cx.listener(|this, _, cx| {
                this.delete_item(cx);  // 两个事件都会触发！
            }))
    )

// ✅ 阻止事件冒泡
div()
    .on_click(cx.listener(|this, _, cx| {
        this.select_item(cx);
    }))
    .child(
        div()
            .on_click(cx.listener(|this, event, cx| {
                event.stop_propagation();  // 阻止冒泡
                this.delete_item(cx);
            }))
            .child(Button::ghost("Delete"))
    )
```

---

## Best Practices 最佳实践

### 1. 组件结构组织

```rust
// ✅ 推荐的项目结构
src/
├── main.rs
├── app.rs          // 主应用组件
├── components/
│   ├── mod.rs
│   ├── header.rs
│   ├── sidebar.rs
│   └── footer.rs
├── views/
│   ├── mod.rs
│   ├── home.rs
│   ├── settings.rs
│   └── editor.rs
├── models/
│   ├── mod.rs
│   └── user.rs
└── theme.rs        // 自定义主题
```

### 2. 表单状态管理

```rust
// ✅ 集中管理表单状态
struct FormState {
    name: String,
    email: String,
    errors: HashMap<String, String>,
    is_submitting: bool,
}

impl FormState {
    fn validate(&mut self) -> bool {
        self.errors.clear();

        if self.name.is_empty() {
            self.errors.insert("name".to_string(), "Name is required".to_string());
        }

        if !self.email.contains('@') {
            self.errors.insert("email".to_string(), "Invalid email".to_string());
        }

        self.errors.is_empty()
    }

    fn submit(&mut self, cx: &mut ViewContext<Self>) {
        if self.validate() {
            self.is_submitting = true;
            cx.notify();
            // Submit logic...
        } else {
            cx.notify();
        }
    }
}
```

### 3. 可复用组件

```rust
// ✅ 创建可配置的组件
pub struct Card {
    title: Option<String>,
    padding: Pixels,
    hoverable: bool,
    children: Vec<AnyElement>,
}

impl Card {
    pub fn new() -> Self {
        Self {
            title: None,
            padding: px(16.0),
            hoverable: false,
            children: Vec::new(),
        }
    }

    pub fn title(mut self, title: impl Into<String>) -> Self {
        self.title = Some(title.into());
        self
    }

    pub fn padding(mut self, padding: Pixels) -> Self {
        self.padding = padding;
        self
    }

    pub fn hoverable(mut self) -> Self {
        self.hoverable = true;
        self
    }

    pub fn child(mut self, child: impl IntoElement) -> Self {
        self.children.push(child.into_any_element());
        self
    }
}

impl RenderOnce for Card {
    fn render(self, cx: &mut WindowContext) -> impl IntoElement {
        let theme = cx.global::<Theme>();

        div()
            .bg(theme.card_background)
            .border_1()
            .border_color(theme.border)
            .rounded(px(8.0))
            .p(self.padding)
            .when(self.hoverable, |el| {
                el.hover(|el| el.bg(theme.card_hover))
            })
            .when_some(self.title, |el, title| {
                el.child(
                    div()
                        .pb(px(8.0))
                        .border_b_1()
                        .border_color(theme.border)
                        .child(Text::new(title).weight(FontWeight::BOLD))
                )
            })
            .children(self.children)
    }
}
```

### 4. 使用组合模式

```rust
// ✅ 组合而不是复杂继承
struct SettingsPage {
    general_section: View<GeneralSettings>,
    appearance_section: View<AppearanceSettings>,
    notifications_section: View<NotificationSettings>,
}

impl Render for SettingsPage {
    fn render(&mut self, _cx: &mut ViewContext<Self>) -> impl IntoElement {
        Scrollable::vertical()
            .child(
                v_stack()
                    .gap(px(24.0))
                    .p(px(24.0))
                    .child(self.general_section.clone())
                    .child(Divider::horizontal())
                    .child(self.appearance_section.clone())
                    .child(Divider::horizontal())
                    .child(self.notifications_section.clone())
            )
    }
}
```

### 5. 响应式设计

```rust
// ✅ 根据窗口大小调整布局
impl Render for ResponsiveLayout {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let window_size = cx.window_bounds().size;
        let is_mobile = window_size.width < px(768.0);

        if is_mobile {
            // 移动端布局
            v_stack()
                .child(self.render_header(cx))
                .child(self.render_content(cx))
                .child(self.render_footer(cx))
        } else {
            // 桌面端布局
            h_stack()
                .child(self.render_sidebar(cx))
                .child(
                    v_stack()
                        .flex_1()
                        .child(self.render_header(cx))
                        .child(self.render_content(cx))
                )
        }
    }
}
```

### 6. 性能优化

```rust
// ✅ 大列表使用虚拟滚动
impl Render for LargeList {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        uniform_list(
            cx.view().clone(),
            "items",
            self.items.len(),
            |this, range, cx| {
                this.items[range]
                    .iter()
                    .map(|item| this.render_item(item, cx))
                    .collect()
            }
        )
        .size_full()
    }
}

// ✅ 缓存昂贵的计算
struct DataView {
    data: Vec<Item>,
    sorted_data: Option<Vec<Item>>,
    sort_key: Option<String>,
}

impl DataView {
    fn get_sorted_data(&mut self) -> &[Item] {
        if self.sorted_data.is_none() {
            let mut sorted = self.data.clone();
            // Sort logic...
            self.sorted_data = Some(sorted);
        }
        self.sorted_data.as_ref().unwrap()
    }

    fn invalidate_cache(&mut self) {
        self.sorted_data = None;
    }
}
```

---

## Case Studies 案例研究

### 案例 1：设置面板

```rust
struct SettingsPanel {
    active_section: String,
    settings: AppSettings,
    is_dirty: bool,
}

#[derive(Clone, Default)]
struct AppSettings {
    theme: ThemeMode,
    font_size: f32,
    auto_save: bool,
    notifications: bool,
}

impl SettingsPanel {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        Self {
            active_section: "general".to_string(),
            settings: AppSettings::default(),
            is_dirty: false,
        }
    }

    fn save(&mut self, cx: &mut ViewContext<Self>) {
        // Save settings...
        self.is_dirty = false;
        Root::add_notification(cx, |n| {
            n.variant(NotificationVariant::Success)
                .title("Settings saved")
        });
        cx.notify();
    }

    fn render_sidebar(&self, cx: &ViewContext<Self>) -> impl IntoElement {
        v_stack()
            .w(px(200.0))
            .p(px(8.0))
            .gap(px(4.0))
            .child(self.render_nav_item("general", "General", IconName::Settings, cx))
            .child(self.render_nav_item("appearance", "Appearance", IconName::Palette, cx))
            .child(self.render_nav_item("editor", "Editor", IconName::Code, cx))
            .child(self.render_nav_item("keyboard", "Keyboard", IconName::Keyboard, cx))
    }

    fn render_nav_item(
        &self,
        id: &str,
        label: &str,
        icon: IconName,
        cx: &ViewContext<Self>,
    ) -> impl IntoElement {
        let is_active = self.active_section == id;
        let id = id.to_string();

        div()
            .flex()
            .items_center()
            .gap(px(8.0))
            .px(px(12.0))
            .py(px(8.0))
            .rounded(px(4.0))
            .cursor_pointer()
            .when(is_active, |el| el.bg(rgb(0x45475a)))
            .on_click(cx.listener(move |this, _, cx| {
                this.active_section = id.clone();
                cx.notify();
            }))
            .child(Icon::new(icon).size(px(16.0)))
            .child(Text::new(label))
    }

    fn render_general(&self, cx: &ViewContext<Self>) -> impl IntoElement {
        v_stack()
            .gap(px(24.0))
            .child(
                v_stack()
                    .gap(px(8.0))
                    .child(Text::new("Theme").weight(FontWeight::BOLD))
                    .child(
                        RadioGroup::new()
                            .value(&format!("{:?}", self.settings.theme))
                            .child(Radio::new("Light").label("Light"))
                            .child(Radio::new("Dark").label("Dark"))
                            .child(Radio::new("System").label("System"))
                    )
            )
            .child(
                h_stack()
                    .items_center()
                    .justify_between()
                    .child(Text::new("Auto Save"))
                    .child(
                        Switch::new()
                            .checked(self.settings.auto_save)
                    )
            )
            .child(
                h_stack()
                    .items_center()
                    .justify_between()
                    .child(Text::new("Notifications"))
                    .child(
                        Switch::new()
                            .checked(self.settings.notifications)
                    )
            )
    }
}

impl Render for SettingsPanel {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let theme = cx.global::<Theme>();

        h_stack()
            .size_full()
            .bg(theme.background)
            // Sidebar
            .child(
                div()
                    .h_full()
                    .border_r_1()
                    .border_color(theme.border)
                    .child(self.render_sidebar(cx))
            )
            // Content
            .child(
                v_stack()
                    .flex_1()
                    .child(
                        // Header
                        h_stack()
                            .p(px(16.0))
                            .items_center()
                            .justify_between()
                            .border_b_1()
                            .border_color(theme.border)
                            .child(
                                Text::new("Settings")
                                    .size(TextSize::Large)
                                    .weight(FontWeight::BOLD)
                            )
                            .when(self.is_dirty, |el| {
                                el.child(
                                    Button::primary("Save")
                                        .on_click(cx.listener(|this, _, cx| {
                                            this.save(cx);
                                        }))
                                )
                            })
                    )
                    .child(
                        // Content area
                        Scrollable::vertical()
                            .child(
                                div()
                                    .p(px(24.0))
                                    .max_w(px(600.0))
                                    .child(match self.active_section.as_str() {
                                        "general" => self.render_general(cx).into_any_element(),
                                        "appearance" => self.render_appearance(cx).into_any_element(),
                                        _ => div().into_any_element(),
                                    })
                            )
                    )
            )
    }
}
```

### 案例 2：数据表格

```rust
struct DataTable {
    users: Vec<User>,
    sort_column: Option<String>,
    sort_direction: SortDirection,
    selected_rows: HashSet<usize>,
    page: usize,
    page_size: usize,
    search_query: String,
}

#[derive(Clone)]
struct User {
    id: usize,
    name: String,
    email: String,
    role: String,
    status: String,
    created_at: NaiveDateTime,
}

impl DataTable {
    fn filtered_users(&self) -> Vec<&User> {
        let mut users: Vec<_> = self.users.iter()
            .filter(|u| {
                self.search_query.is_empty() ||
                u.name.to_lowercase().contains(&self.search_query.to_lowercase()) ||
                u.email.to_lowercase().contains(&self.search_query.to_lowercase())
            })
            .collect();

        if let Some(column) = &self.sort_column {
            users.sort_by(|a, b| {
                let cmp = match column.as_str() {
                    "name" => a.name.cmp(&b.name),
                    "email" => a.email.cmp(&b.email),
                    "role" => a.role.cmp(&b.role),
                    "created_at" => a.created_at.cmp(&b.created_at),
                    _ => std::cmp::Ordering::Equal,
                };
                match self.sort_direction {
                    SortDirection::Asc => cmp,
                    SortDirection::Desc => cmp.reverse(),
                }
            });
        }

        users
    }

    fn paginated_users(&self) -> Vec<&User> {
        self.filtered_users()
            .into_iter()
            .skip(self.page * self.page_size)
            .take(self.page_size)
            .collect()
    }

    fn total_pages(&self) -> usize {
        (self.filtered_users().len() + self.page_size - 1) / self.page_size
    }

    fn toggle_sort(&mut self, column: &str, cx: &mut ViewContext<Self>) {
        if self.sort_column.as_deref() == Some(column) {
            self.sort_direction = match self.sort_direction {
                SortDirection::Asc => SortDirection::Desc,
                SortDirection::Desc => SortDirection::Asc,
            };
        } else {
            self.sort_column = Some(column.to_string());
            self.sort_direction = SortDirection::Asc;
        }
        cx.notify();
    }

    fn render_header_cell(&self, column: &str, label: &str, cx: &ViewContext<Self>) -> impl IntoElement {
        let is_sorted = self.sort_column.as_deref() == Some(column);
        let column = column.to_string();

        h_stack()
            .items_center()
            .gap(px(4.0))
            .cursor_pointer()
            .on_click(cx.listener(move |this, _, cx| {
                this.toggle_sort(&column, cx);
            }))
            .child(Text::new(label))
            .when(is_sorted, |el| {
                el.child(Icon::new(match self.sort_direction {
                    SortDirection::Asc => IconName::ChevronUp,
                    SortDirection::Desc => IconName::ChevronDown,
                }).size(px(14.0)))
            })
    }

    fn render_row(&self, user: &User, cx: &ViewContext<Self>) -> impl IntoElement {
        let id = user.id;
        let is_selected = self.selected_rows.contains(&id);

        div()
            .flex()
            .items_center()
            .px(px(16.0))
            .py(px(12.0))
            .border_b_1()
            .border_color(rgb(0x313244))
            .when(is_selected, |el| el.bg(rgb(0x45475a)))
            .child(
                Checkbox::new()
                    .checked(is_selected)
                    .on_change(cx.listener(move |this, _, cx| {
                        if this.selected_rows.contains(&id) {
                            this.selected_rows.remove(&id);
                        } else {
                            this.selected_rows.insert(id);
                        }
                        cx.notify();
                    }))
            )
            .child(div().w(px(200.0)).child(&user.name))
            .child(div().flex_1().child(&user.email))
            .child(div().w(px(100.0)).child(Badge::new(&user.role)))
            .child(
                div()
                    .w(px(100.0))
                    .child(
                        Badge::new(&user.status)
                            .variant(match user.status.as_str() {
                                "active" => BadgeVariant::Success,
                                "pending" => BadgeVariant::Warning,
                                _ => BadgeVariant::Default,
                            })
                    )
            )
            .child(
                div()
                    .w(px(80.0))
                    .child(
                        Popover::new()
                            .trigger(Button::ghost("").icon(Icon::new(IconName::MoreVertical)))
                            .content(|cx| {
                                v_stack()
                                    .gap(px(2.0))
                                    .child(Button::ghost("Edit").on_click(|_, cx| {}))
                                    .child(Button::ghost("Delete").color(red()).on_click(|_, cx| {}))
                            })
                    )
            )
    }
}

impl Render for DataTable {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let theme = cx.global::<Theme>();

        v_stack()
            .size_full()
            .bg(theme.background)
            // Toolbar
            .child(
                h_stack()
                    .p(px(16.0))
                    .gap(px(16.0))
                    .items_center()
                    .child(
                        Input::new()
                            .prefix(Icon::new(IconName::Search))
                            .placeholder("Search users...")
                            .value(&self.search_query)
                            .on_change(cx.listener(|this, event: &InputEvent, cx| {
                                this.search_query = event.value.clone();
                                this.page = 0;
                                cx.notify();
                            }))
                    )
                    .child(div().flex_1())
                    .when(!self.selected_rows.is_empty(), |el| {
                        el.child(
                            Button::danger("Delete Selected")
                                .on_click(cx.listener(|this, _, cx| {
                                    // Delete logic
                                }))
                        )
                    })
                    .child(
                        Button::primary("Add User")
                            .icon(Icon::new(IconName::Plus))
                            .on_click(cx.listener(|this, _, cx| {
                                // Add user logic
                            }))
                    )
            )
            // Table
            .child(
                div()
                    .flex_1()
                    .overflow_y_scroll()
                    .child(
                        v_stack()
                            // Header
                            .child(
                                div()
                                    .flex()
                                    .items_center()
                                    .px(px(16.0))
                                    .py(px(8.0))
                                    .bg(rgb(0x313244))
                                    .child(div().w(px(40.0)))
                                    .child(div().w(px(200.0)).child(self.render_header_cell("name", "Name", cx)))
                                    .child(div().flex_1().child(self.render_header_cell("email", "Email", cx)))
                                    .child(div().w(px(100.0)).child(self.render_header_cell("role", "Role", cx)))
                                    .child(div().w(px(100.0)).child("Status"))
                                    .child(div().w(px(80.0)))
                            )
                            // Rows
                            .children(
                                self.paginated_users()
                                    .iter()
                                    .map(|user| self.render_row(user, cx))
                            )
                    )
            )
            // Pagination
            .child(
                h_stack()
                    .p(px(16.0))
                    .items_center()
                    .justify_between()
                    .border_t_1()
                    .border_color(theme.border)
                    .child(
                        Text::new(format!(
                            "Showing {} - {} of {}",
                            self.page * self.page_size + 1,
                            ((self.page + 1) * self.page_size).min(self.filtered_users().len()),
                            self.filtered_users().len()
                        ))
                        .size(TextSize::Small)
                        .color(rgb(0xa6adc8))
                    )
                    .child(
                        h_stack()
                            .gap(px(4.0))
                            .child(
                                Button::outline("<")
                                    .disabled(self.page == 0)
                                    .on_click(cx.listener(|this, _, cx| {
                                        if this.page > 0 {
                                            this.page -= 1;
                                            cx.notify();
                                        }
                                    }))
                            )
                            .child(Text::new(format!("{} / {}", self.page + 1, self.total_pages())))
                            .child(
                                Button::outline(">")
                                    .disabled(self.page >= self.total_pages() - 1)
                                    .on_click(cx.listener(|this, _, cx| {
                                        if this.page < this.total_pages() - 1 {
                                            this.page += 1;
                                            cx.notify();
                                        }
                                    }))
                            )
                    )
            )
    }
}
```

### 案例 3：IDE 布局

```rust
struct IDE {
    dock_area: View<DockArea>,
    file_explorer: View<FileExplorer>,
    editors: Vec<View<Editor>>,
    terminal: View<Terminal>,
    active_editor: usize,
}

impl IDE {
    fn new(cx: &mut ViewContext<Self>) -> Self {
        let file_explorer = cx.new_view(|cx| FileExplorer::new(cx));
        let terminal = cx.new_view(|cx| Terminal::new(cx));
        let initial_editor = cx.new_view(|cx| Editor::new("welcome.md", cx));

        let dock_area = cx.new_view(|cx| {
            DockArea::new()
                .left_dock(
                    Dock::new()
                        .size(px(250.0))
                        .min_size(px(150.0))
                        .collapsible(true)
                        .panel(file_explorer.clone())
                )
                .center(
                    DockItem::tabs(vec![
                        DockTab::new(initial_editor.clone())
                    ])
                )
                .bottom_dock(
                    Dock::new()
                        .size(px(200.0))
                        .collapsible(true)
                        .panel(terminal.clone())
                )
        });

        Self {
            dock_area,
            file_explorer,
            editors: vec![initial_editor],
            terminal,
            active_editor: 0,
        }
    }

    fn open_file(&mut self, path: PathBuf, cx: &mut ViewContext<Self>) {
        // Check if already open
        for (i, editor) in self.editors.iter().enumerate() {
            if editor.read(cx).path() == &path {
                self.active_editor = i;
                // Focus the tab
                self.dock_area.update(cx, |dock, cx| {
                    dock.focus_panel(editor.clone().into(), cx);
                });
                cx.notify();
                return;
            }
        }

        // Open new editor
        let editor = cx.new_view(|cx| Editor::new(path, cx));
        self.editors.push(editor.clone());
        self.active_editor = self.editors.len() - 1;

        self.dock_area.update(cx, |dock, cx| {
            dock.add_tab_to_center(DockTab::new(editor), cx);
        });

        cx.notify();
    }
}

impl Render for IDE {
    fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
        let theme = cx.global::<Theme>();

        v_stack()
            .size_full()
            .bg(theme.background)
            // Menu bar
            .child(
                h_stack()
                    .h(px(32.0))
                    .px(px(8.0))
                    .items_center()
                    .bg(rgb(0x181825))
                    .border_b_1()
                    .border_color(theme.border)
                    .child(
                        h_stack()
                            .gap(px(4.0))
                            .child(Button::ghost("File").size(ButtonSize::Small))
                            .child(Button::ghost("Edit").size(ButtonSize::Small))
                            .child(Button::ghost("View").size(ButtonSize::Small))
                            .child(Button::ghost("Help").size(ButtonSize::Small))
                    )
            )
            // Dock area
            .child(
                div()
                    .flex_1()
                    .child(self.dock_area.clone())
            )
            // Status bar
            .child(
                h_stack()
                    .h(px(24.0))
                    .px(px(8.0))
                    .items_center()
                    .justify_between()
                    .bg(rgb(0x181825))
                    .border_t_1()
                    .border_color(theme.border)
                    .text_sm()
                    .text_color(rgb(0xa6adc8))
                    .child(Text::new("Ready"))
                    .child(
                        h_stack()
                            .gap(px(16.0))
                            .child(Text::new("UTF-8"))
                            .child(Text::new("Rust"))
                            .child(Text::new("Ln 1, Col 1"))
                    )
            )
    }
}
```

---

## 总结

### 组件库核心

| 系统 | 用途 |
|------|------|
| Root | 管理模态框、抽屉、通知 |
| Theme | 主题系统和颜色管理 |
| Button/Input/etc | 基础表单组件 |
| Table/Tree | 数据展示组件 |
| Dock | IDE 风格布局系统 |

### 使用流程

```
1. 初始化: gpui_component::init(cx)
2. 设置主题: cx.set_global(Theme::dark())
3. 使用 Root: Root::new(your_view)
4. 组合组件: Button, Input, Table, etc.
5. 高级布局: Dock system
```

### 下一步

- 查看 [gpui-component 示例](https://github.com/longbridge/gpui-component/tree/main/crates/story)
- 学习 Zed 编辑器源码了解实际应用
- 构建自己的桌面应用

---

*上一章：[11-gpui-basics.md](11-gpui-basics.md) | 返回：[00-index.md](00-index.md)*
