---
title: 设置
sidebar_position: 16
---

[菜单栏](/editor/menu-bar)中的**设置（Settings）**按钮打开设置窗口。它控制编辑器的外观、运行时行为和工具。

侧边栏有一个搜索框，页面分为**常规（General）**、**外观（Appearance）**、**工具（Tools）**和**高级（Advanced）**组。桌面应用增加一个**桌面（Desktop）**组。大多数行有一个带说明的 **?** 按钮。

## 查找设置

在**搜索设置（Search settings）**中输入以过滤页面列表。搜索匹配页面名称和额外关键字，所以 `fps` 会找到常规。如果没有任何匹配，侧边栏显示**没有匹配的设置（No settings match）**。按 `Enter` 打开第一个结果。

## 常规

### 精选

| 设置 | 作用 |
| --- | --- |
| **60 FPS（自定义帧率，Custom FPS）** | 每秒运行脚本 60 次而不是 30 次。大多数项目在 60 FPS 下不能正确运行。帮助文本链接到一个用于其他帧率的字段。 |
| **插值（Interpolation）** | 平滑角色运动。对 3D、光线追踪、画笔密集或缓慢的项目应避免使用。 |
| **高质量画笔（High Quality Pen）** | 提高画笔分辨率并减少坐标取整。 |
| **防卡死计时器（Warp Timer）** | 检测卡住的循环并保持标签页响应。它只在编辑器中默认开启。 |

### 移除限制

| 设置 | 作用 |
| --- | --- |
| **无限克隆（Infinite Clones）** | 移除 300 个克隆的限制。 |
| **移除围栏（Remove Fencing）** | 让角色可以离开舞台、自由调整大小，并在屏幕外也能检测触碰。 |
| **移除杂项限制（Remove Miscellaneous Limits）** | 移除音效和画笔大小的限制。 |
| **禁用编译器（Disable Compiler）** | 打开它会让脚本在编辑时立即更新。通常保持关闭。 |
| **禁用云变量（Disable Cloud Variables）** | 保留云变量，但在关闭之前阻止它们连接。 |

### 云服务

**云变量服务器（Cloud Variable Server）** 设置云变量的服务器。URL 必须以 `ws://` 或 `wss://` 开头。

### 危险区

| 设置 | 作用 |
| --- | --- |
| **自定义舞台大小（Custom Stage Size）** | 替换 480×360。每边接受 0 到 1024；640×360 给出宽屏舞台。 |
| **在项目中存储设置（Store settings in project）** | 在项目加载时应用所选的设置。防卡死计时器和禁用编译器不会被存储。 |
| **在项目中存储主题（Store theme in project）** | 同时把当前主题保存在项目中。 |

## 编辑器（Editor）

| 分区 | 设置 |
| --- | --- |
| **舞台（Stage）** | **显示暂停按钮（Show Pause Button）**、**显示单步帧按钮（Show Frame Step Button）**、**方形舞台边角（Square Stage Corners）**。`Alt+X`（macOS 上是 `Option+X`）也可以暂停。 |
| **积木区（Block Palette）** | **隐藏扩展按钮（Hide Extension Button）**、**隐藏可扩展操作符箭头（Hide Extendable Operator Arrows）**、**解除积木区裁剪（Unclip Block Palette）**、**仅原版兼容积木（Vanilla Compatible Blocks Only）**。 |
| **界面（Interface）** | **隐藏删除按钮（Hide Delete Button）**、**隐藏背包（Hide Backpack）**。 |

## 外观

| 页面 | 它控制什么 |
| --- | --- |
| **主题（Theme）** | Light、Dark 或 Midnight，强调色，以及菜单栏颜色。请参阅[主题](/editor/themes)。 |
| **自定义主题（Custom themes）** | 保存的外观和渐变主题，带有导入和导出。 |
| **样式（Styles）** | **标签页样式（Tab Style）**（MistWarp、TurboWarp、ScratchBox）、**标签页外观（Tab Looks）**（Default、Icon Only、Text Only）、**窗口样式（Window Style）**（MistWarp、macOS、Windows 10）。 |
| **菜单栏（Menu Bar）** | **布局（Layout）** 设置左对齐或居中对齐以及左/右区域。**菜单项（Menu Items）** 切换菜单标签、积木、造型和声音数量、复杂度评分以及媒体录制器。 |
| **积木（Blocks）** | 积木颜色：Original、High Contrast 或 Dark（Beta），加上猫咪帽积木（Cat Hat Blocks）以及到积木颜色插件设置的链接。 |
| **壁纸（Wallpaper）** | 背景图片、不透明度、暗度和网格。 |
| **字体（Fonts）** | 编辑器字体，包括 Google Fonts 和最近使用的字体。 |
| **磨砂玻璃（Frosted Glass）** | 半透明主题及其设置。 |
| **编辑器（Editor）** | 上面的舞台、积木区和界面开关。 |
| **加载屏幕（Loading Screen）** | 积木动画、标题、进度条、详情、GitHub 链接和引言。 |

## 工具

| 页面 | 选项 |
| --- | --- |
| **自动保存（Autosave）** | **启用自动保存（Enable autosave）**（默认关闭）、间隔 1–60 分钟（默认 5）、通知，以及**仅自动保存已更改的项目（Only autosave changed projects）**。 |
| **调试器（Debugger）** | **高亮运行中的积木（Highlight running blocks）**、**绿旗时清除日志（Clear logs on green flag）**、**记录绿旗点击（Log green flag clicks）**、**记录克隆创建（Log clone creation）**、**记录超出克隆限制（Log when the clone limit is exceeded）**、**记录广播（Log broadcasts）**和**动画图表（Animated graphs）**。请参阅[调试器](/editor/debugger)。 |
| **版本控制（Version Control）** | **作者姓名（Author name）**、**作者邮箱（Author email）**和**默认分支名（Default branch name）**（默认 `main`）。请参阅[Git 版本控制](/editor/git)。 |
| **变量管理器（Variable Manager）** | 默认视图（全部、变量、列表、云）、实时更新、更新间隔和显示限制。 |

## 实验性（Experimental）

- **真实图层索引（Real Layer Indexes）** 存储图层顺序，而不把图层限制为可绘制对象的数量。
- **区分大小写的列表（Case Sensitive Lists）** 把 `a` 和 `A` 视为不同，这可以加快列表密集的项目。
- **启用舞台缩放（Enable Stage Resize）** 让你拖动舞台面板来调整其大小。
- **窗口动画（Window Animation）** 为窗口添加淡入和缩放动画。
- **积木延迟加载（Block Lazy Loading）** 只渲染可见工作区附近的积木。
- **保存时嵌入 Git 仓库（Embed Git Repository on Save）** 把 Fractch 树和 `.git` 打包进 `.sb3`。要一个普通文件就保持关闭。

## 语言和桌面

**语言（Language）** 更改界面语言。**键盘快捷键（Keyboard Shortcuts）** 打开[快捷键管理器](/editor/shortcuts)。桌面应用的**桌面**页面增加了更新通知、麦克风和摄像头设备选择、后台行为等。

## 设置、主题和项目

大多数设置存储在浏览器中。**在项目中存储设置** 改为把它们写进项目，让别人得到相同的运行时选项。插件设置是分开的，位于[插件](/editor/addons)页面上。

## 另请参阅

- [主题](/editor/themes)和[插件](/editor/addons)
- [菜单栏](/editor/menu-bar)
- [自定义帧率](/advanced/custom-fps)、[自定义舞台大小](/advanced/custom-stage-size)和[移除限制](/advanced/remove-limits)
