---
title: 键盘快捷键
sidebar_position: 15
---

Bilup 为常见的编辑器操作提供键盘快捷键，你可以重新绑定它们。用 `Ctrl` 显示的快捷键在 Windows 和 Linux 上使用 `Ctrl`，在 macOS 上使用 `⌘`（Command）。

## 默认快捷键

### 文件

| 操作 | 快捷键 |
| --- | --- |
| 保存（Save） | `Ctrl+S` |
| 另存为副本（Save as a copy） | `Ctrl+Shift+S` |
| 从电脑加载（Load from computer） | `Ctrl+O` |
| 打包项目（Package project） | `Ctrl+P` |
| 还原点（Restore points） | `Ctrl+Shift+P` |

### 编辑

| 操作 | 快捷键 |
| --- | --- |
| 撤销（Undo） | `Ctrl+Z` |
| 重做（Redo） | `Ctrl+Y` |
| 复制（Copy） | `Ctrl+C` |
| 粘贴（Paste） | `Ctrl+V` |
| 剪切（Cut） | `Ctrl+X` |

### 视图

| 操作 | 快捷键 |
| --- | --- |
| 设置（Settings） | `Ctrl+,` |
| 切换全屏（Toggle fullscreen） | `F11` |
| 切换背包（Toggle backpack） | `Ctrl+Shift+B` |
| 切换舞台全屏（Toggle stage fullscreen） | `Ctrl+Shift+F` |

### 项目控制

| 操作 | 快捷键 |
| --- | --- |
| 启动项目（绿旗，Start project） | `Ctrl+Enter` |
| 停止全部（Stop all） | `Ctrl+Shift+Enter` |

### 编辑器导航

| 操作 | 快捷键 |
| --- | --- |
| 聚光灯搜索（Spotlight search） | `Ctrl+K` |
| 积木标签页（Blocks tab） | `Ctrl+1` |
| 造型标签页（Costumes tab） | `Ctrl+2` |
| 声音标签页（Sounds tab） | `Ctrl+3` |

### 库访问

| 操作 | 快捷键 |
| --- | --- |
| 角色库（Sprite library） | `Ctrl+Shift+A` |
| 造型库（Costume library） | `Ctrl+Shift+C` |
| 声音库（Sound library） | `Ctrl+Shift+M` |
| 扩展库（Extension library） | `Ctrl+.` |
| 扩展管理器（Extension manager） | `Ctrl+Shift+E` |

### 角色和窗口

| 操作 | 快捷键 |
| --- | --- |
| 复制角色（Duplicate sprite） | `Ctrl+Shift+D` |
| 删除角色（Delete sprite） | `Ctrl+Shift+X` |
| 关闭窗口（Close window） | `Ctrl+Shift+K` |
| 切换窗口全屏（Toggle window fullscreen） | `Alt+W` |

### 协作

| 操作 | 快捷键 |
| --- | --- |
| 协作聊天（Collaboration chat） | `/` |

## 管理器之外的快捷键

一些键属于单独的功能，不能在快捷键管理器中重新绑定：

| 操作 | 快捷键 |
| --- | --- |
| 查找栏（Find bar） | `Ctrl+F` |
| 添加工作区书签（Add a workspace bookmark） | `Ctrl+Alt+T` |
| 切换到书签 1–9（Switch to bookmark 1–9） | `Ctrl+Alt+1` 到 `Ctrl+Alt+9` |
| 切换到书签 10（Switch to bookmark 10） | `Ctrl+Alt+0` |
| 变量管理器（Variable manager） | `Ctrl+Shift+V` |
| 暂停或恢复项目（Pause or resume the project） | `Alt+X`（macOS 上是 `Option+X`） |

查找栏有自己的 `F3` 和 `Shift+F3` 结果导航。请参阅[查找栏](/editor/find-bar)和[工作区书签](/editor/bookmarks)。

## 快捷键管理器

打开**设置（Settings）→ 键盘快捷键（Keyboard Shortcuts）**。该页面在其类别下列出每个可重新绑定的快捷键，并有一个**搜索快捷键（Search shortcuts）**字段。如果没有匹配，它显示**没有找到快捷键（No shortcuts found）**。

要更改一个快捷键：

1. 点击该快捷键的按键字段。
2. 按下新的组合。
3. `Escape` 取消捕获。

如果该组合已被使用，管理器会说出占用它的操作并拒绝这个冲突。更改过的快捷键会得到一个**重置（Reset）**控件，而**全部重置为默认值（Reset all to defaults）**在你至少有一个自定义快捷键后恢复每个绑定。

自定义绑定存储在浏览器中的 `tw:shortcuts` 下。它们只属于这个浏览器配置文件；它们不会被存进项目，也不通过你的账户同步。

## 另请参阅

- [菜单栏](/editor/menu-bar)
- [设置](/editor/settings)
- [查找栏](/editor/find-bar)和[工作区书签](/editor/bookmarks)
