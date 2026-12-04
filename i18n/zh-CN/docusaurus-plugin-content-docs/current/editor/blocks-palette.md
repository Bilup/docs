---
title: 积木区
sidebar_position: 8
---

积木区是 **代码（Code）** 标签页左侧的一列。它包含你可以使用的所有积木，按分类分组，也是你搭建脚本时积木的来源。把积木从积木区拖到[工作区](/editor/workspace)即可添加它。

## 分类及其颜色

每个分类有一种颜色，其积木继承该颜色。下面的顺序就是积木区使用的顺序。

| 分类 | 颜色 | 说明 |
| --- | --- | --- |
| 运动（Motion） | `#4C97FF` | |
| 外观（Looks） | `#9966FF` | |
| 声音（Sound） | `#CF63CF` | |
| 资源（Assets） | `#6E7A8A` | 仅 Bilup。在原版模式下隐藏。 |
| 事件（Events） | `#FFBF00` | |
| 控制（Control） | `#FFAB19` | |
| 侦测（Sensing） | `#5CB1D6` | |
| 运算（Operators） | `#59C059` | |
| 字符串（Strings） | `#00A6A6` | 仅 Bilup，在原版模式下部分隐藏。 |
| 补丁（Patching） | `#9966FF` | 仅在你添加补丁扩展后出现。 |
| 变量（Variables） | `#FF8C1A` | 列表积木是略有不同的橙色，`#FF661A`。 |
| 自制积木（My Blocks） | `#FF6680` | |
| Bilup 积木（Bilup Blocks） | `#75C1C4` | `tw` 扩展。加载后成为第一个扩展分类。 |
| 扩展分类（Extension categories） | 因扩展而异 | 按加载顺序添加在下方。 |

最左侧边缘的一条彩色圆点是目录：点击一个圆点直接跳到该分类。

## 仅 Bilup 的分类

有四个分类在原版 Scratch 中没有对应物：

- **资源** 包含项目自定义资源存储的积木（`assets_load`、`assets_get`、`assets_set`、`assets_delete` 等），以及一个 **管理资源（Manage assets）** 按钮。当 **仅原版兼容积木（Vanilla Compatible Blocks Only）** 打开时它会消失。
- **字符串** 收集文本积木：`join`、`letter of`、`length`、`contains`，在 Bilup 侧还有 `letters of`、`index of`、`replace`、`repeat`、`change case`、`trim` 和 `newline`。原版模式保留共有的那些，隐藏其余。
- **补丁** 向编译后的项目注入 JavaScript，可作为报告器、布尔值或命令。它被标记为与 Scratch 不兼容，只有在添加扩展后才存在。
- **Bilup 积木** 是 `tw` 扩展，在积木区中以分类名 **Bilup** 显示。它打开时有两个报告器，**is compiled?** 和 **is Bilup?**，然后是该分类的其余积木。

**变量** 还容纳 **创建变量（Make a Variable）** 和 **创建列表（Make a List）** 按钮（参见[变量和列表](/editor/variables)），**自制积木** 则容纳用于[自制积木](/editor/custom-blocks)的 **制作积木（Make a Block）**。

## 扩展分类

积木区左下角的 **添加扩展（Add Extension）** 打开[扩展库](/extensions/overview)。添加扩展会把它的分类附加到积木区底部。需要硬件的扩展还会添加一个用于连接设备的状态按钮，基于摄像头的扩展在第一次运行时会请求权限。

该库还提供 **自定义扩展（Custom Extension）**、**自定义扩展库（Custom Extension Gallery）** 和 `gallery` 条目，后者从编辑器内部打开 Bilup 扩展库。扩展库中的扩展由社区贡献，并以非沙盒方式加载，因此加载前该库会显示警告。扩展库目录在 [extensions.bilup.org](https://extensions.bilup.org/) 列出当前扩展。

被标记为与 Scratch 不兼容的扩展，包括 Bilup 积木和补丁，在加载前会显示提示，并且不会在 scratch.mit.edu 上运行。

## 搜索积木区

积木区底部的放大镜按钮在工作区上方打开[查找栏](/editor/find-bar)。在那里输入积木名称的一部分，该栏会列出每个分类中的匹配积木，以及变量、列表和自制积木。`Ctrl+F` 直接打开它，`F3` 和 `Shift+F3` 在结果之间切换。

查找栏还有区分大小写开关、正则表达式模式，以及用于有很多角色的项目的 **搜索所有角色（Search all sprites）** 选项。

## 改变积木区的行为

几个[插件](/editor/addons)会改变积木区：

| 插件 | 效果 |
| --- | --- |
| 自动隐藏积木区（Auto-hiding block palette） | 在你悬停之前隐藏积木区，带一个保持打开的锁和分类点击模式。 |
| 两列分类菜单（Two-column category menu） | 把分类列表分成积木区顶部的两列，Scratch 2.0 风格。 |
| 积木区分类图标（Block palette category icons） | 在每个分类的彩色圆圈内绘制图标。 |
| 积木固定（Block Pinning） | 将常用积木固定到工具箱顶部。 |

你也可以拖动积木区的右边缘来改变其宽度。自动隐藏插件打开时，由它控制积木区。

## 改变积木区的设置

| 设置 | 效果 |
| --- | --- |
| **仅原版兼容积木** | 隐藏原版 Scratch 无法运行的积木：`return` 积木、switch/case 积木、额外的字符串积木和整个资源分类。可扩展运算符保留，因为它们以原版兼容的方式保存。 |
| **取消积木区裁剪（Unclip Block Palette）** | 悬停积木区时，比积木区宽的积木会溢出边缘，而不是被截断。 |
| **隐藏扩展按钮（Hide Extension Button）** | 移除添加扩展按钮。 |
| **隐藏可扩展运算符箭头（Hide Extendable Operator Arrows）** | 隐藏 `+`、`and`、`or` 和 `join` 上添加或移除输入的箭头。右键点击积木仍然有效。 |
| **积木懒加载（Block Lazy Loading）** | 仅渲染视口附近的积木，让大型项目保持响应。 |

## 另请参阅

- [积木概览](/blocks/overview)
- [积木工作区](/editor/workspace)
- [自制积木](/editor/custom-blocks)和[变量和列表](/editor/variables)
- [扩展概览](/extensions/overview)和[Bilup 积木](/extensions/bilup-blocks)
