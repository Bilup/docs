---
title: 主题
sidebar_position: 18
---

Bilup 主题改变界面、积木颜色、强调色、菜单栏、字体和工作区背景。你在[设置窗口](/editor/settings)的**外观（Appearance）**组中管理它们，并且可以把整个外观保存为自定义主题。

## 界面主题

打开**设置（Settings）→ 主题（Theme）**。该页面显示三个界面主题：

| 主题 | 外观 |
| --- | --- |
| **Light** | 浅色面板和浅色工作区。 |
| **Dark** | 深色面板和深色工作区。 |
| **Midnight** | 用于低光环境的更深变体。 |

选择一个卡片会立即应用主题。同一页面还有**菜单栏颜色（Menu bar colors）**：**为菜单栏使用强调色（Use the accent color for the menu bar）**，以及设为自动、浅色或深色的**菜单栏文本（Menu bar text）**。

High Contrast 不是此列表中的界面主题。它是**积木（Blocks）**页面上的一个积木颜色选项。

## 强调色

**主题**页面在**强调色（Accent）**下列出强调色。当前调色板是一个**颜色（Colors）**组：

红色、橙色、黄色、绿色、浅蓝色、蓝色、紫色、茄子色和粉色。

强调色为按钮、标签页和高亮着色。要在菜单栏上使用它，请打开**为菜单栏使用强调色**。

## 积木颜色

打开**设置 → 积木**。该页面提供三种积木调色板：

| 调色板 | 描述 |
| --- | --- |
| **Original** | 标准的 Scratch 颜色。 |
| **High Contrast** | 更强的颜色和轮廓，便于阅读。 |
| **Dark（Beta）** | 更深的积木颜色，旨在配合深色界面。 |

在调色板卡片下方，**在插件设置中自定义（Customize in Addon Settings）** 打开积木颜色插件，你可以设置各个分类的颜色。同一页面还有**猫咪帽积木（Cat Hat Blocks）**，它在帽子积木上画出猫耳朵和一张脸，以及**猫眼跟随鼠标光标（Cat eyes follow mouse cursor）**。两者都在积木重新加载后生效。

## 磨砂玻璃

**设置 → 磨砂玻璃（Frosted Glass）** 是半透明主题的独立页面。打开**启用磨砂玻璃（Enable Frosted Glass）**，然后选择一个预设：

- **Light**
- **Standard**
- **Rich**

你可以调整**模糊强度（Blur Intensity）**、**不透明度（Opacity）**、**明暗差异（Dark/Light Difference）**、**饱和度（Saturation）**和**边缘高光（Edge Highlight）**。**低功耗模式（Low Power Mode）** 在大型窗口上使用实心玻璃色调而不是 GPU 模糊；菜单和弹窗保持磨砂效果。

**应用于（Apply To）** 选择哪些表面获得该效果：**窗口（Window）**、**警报（Alerts）**、**通知（Notification）**、**快显（Toast）**、**菜单栏菜单（Menu Bar Menus）**、**右键菜单（Context Menu）**和**弹出层 / 面板（Popover / Panels）**。

该页面会读取早期磨砂玻璃版本保存的设置，所以现有的模糊、不透明度和明暗选择会沿用。

## 自定义主题（Custom themes）

**设置 → 自定义主题** 保存一个完整外观的库。你可以：

- **保存当前外观（Save current look）** — 在一个名称下存储你的强调色、浅色或深色模式、积木颜色、壁纸和字体。
- **新建渐变（New gradient）** — 打开渐变主题构建器。
- **导入（Import）** — 从 JSON 文件加载主题。
- **全部导出（Export all）** — 在一个文件中下载每个主题。

每个保存的主题都可以被应用、编辑、下载或删除。库最多容纳 50 个主题，当文件包含作者时，导入的主题会显示作者。主题存储在浏览器中，所以导出它们以备份或迁移。

### 渐变构建器

渐变主题为强调色和菜单栏使用渐变：

- **颜色（Colors）** 是条上的色标。拖动一个色标来移动它，点击它来改变其颜色，并添加或移除色标。
- **方向（Direction）** 设置渐变角度。
- **预设（Presets）** 从 Sunset、Ocean、Forest、Purple rain、Fire、Aurora、Space 或 Cherry 开始。
- **强调色（Accent color）** 是用于按钮、标签页和高亮的纯色。
- **试用（Try it on）** 在你编辑时到处应用该主题；关掉它回到之前的外观。

给主题一个名称，然后**保存主题（Save theme）**或**保存更改（Save changes）**。

## 字体

**设置 → 字体** 显示所选字体和一个**最近使用（Recently used）**列表。**添加字体（Add Font）** 打开字体管理器。Bilup 按名称检测 Google Fonts 并在需要时加载它们；其他字族作为系统字体使用。移除所选字体以回到默认。

## 壁纸（Wallpaper）

**设置 → 壁纸** 在工作区后面设置一个背景图片。粘贴一个**图片 URL（Image URL）**或使用**上传图片（Upload Image）**，然后调整**不透明度（Opacity）**、**暗度（Darkness）**和**显示网格（Show Grid）**。该页面保留最近使用图片的历史；选择一个来重用它，或选择**无（None）**移除壁纸。

## 菜单栏和窗口样式

另外两个页面塑造编辑器周围的框架：

- **菜单栏** 控制**布局（Layout）**（左对齐或居中对齐，带有单独的左侧菜单和右上区域）和**菜单项（Menu Items）**（菜单标签、积木数量、造型数量、声音数量、复杂度评分和媒体录制器）。
- **样式（Styles）** 控制**标签页样式（Tab Style）**（MistWarp、TurboWarp、ScratchBox）、**标签页外观（Tab Looks）**（Default、Icon Only、Text Only）和**窗口样式（Window Style）**（MistWarp、macOS、Windows 10）。桌面应用不能使用自定义窗口样式。

## 在项目中存储主题

项目可以携带自己的主题。在[设置](/editor/settings)中，打开**常规（General）**，在**危险区（Danger Zone）**下勾选**在项目中存储主题（Store theme in project）**，然后点击**在项目中存储设置（Store settings in project）**。当前主题随项目保存。

当有人在编辑器中打开那个项目时，一个对话框询问是应用项目主题还是保留当前主题，并带有**不再询问（Do not ask again）**选项。在社区项目页面上，存储的主题会应用到播放器，并有一个通知提供**使用我的主题（Use my theme）**。

## 另请参阅

- [设置](/editor/settings)
- [插件](/editor/addons)
- [界面](/editor/interface)
