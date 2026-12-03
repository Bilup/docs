---
title: 菜单栏
sidebar_position: 2
---

菜单栏横跨编辑器顶部。它包含下拉菜单（**文件（File）**、**编辑（Edit）**、**工具（Tools）**、**书签（Bookmarks）**）、**设置（Settings）** 按钮、项目标题，以及右侧的协作在线状态和你的账户。最左侧的 Bilup 标志链接回首页。

当窗口较窄时，菜单会折叠到一个 **更多（More）** 按钮后面。本页列出每个菜单和条目。

## 文件

| 条目 | 它做什么 |
| --- | --- |
| **新建（New）** | 开始一个空项目，如果当前项目有未保存的更改会要求你确认。 |
| **新建窗口（New window）** | 打开第二个编辑器窗口。仅桌面应用。 |
| **立即保存（Save now）** | 保存到项目当前所在的位置。`Ctrl+S`。 |
| **另存为副本（Save as a copy）** | 保存一个新的独立副本。`Ctrl+Shift+S`。 |
| **重混（Remix）** | 基于当前项目开始一个新项目。 |
| **重混到 Bilup（Remix to Bilup）** | 把重混上传到你的 [Bilup 账户](/editor/project-management)账户。登录时显示。 |
| **查看项目页面（See project page）** | 一旦该项目在社区网站上存在，打开它的页面。 |
| **从你的电脑加载（Load from your computer）** | 从磁盘打开项目文件。`Ctrl+O`。 |
| **保存到你的电脑（Save to your computer）** | 把项目下载为文件。 |
| **打包项目（Package project）** | 在[打包器](/editor/packaging)中打开当前项目。`Ctrl+P`。 |
| **提交到 Git…（Commit to Git…）**、**推送到 &#123;remote&#125;（Push to &#123;remote&#125;）**、**从 &#123;remote&#125; 拉取（Pull from &#123;remote&#125;）** | 仅当项目有带更改或远程的 [git 仓库](/editor/git) 时可见。 |
| **还原点（Restore points）** | 打开[还原点](/editor/restore-points)管理器。`Ctrl+Shift+P`。 |
| **创建还原点（Create restore point）** | 立即创建一个手动还原点。 |
| **暂停自动保存（Pause autosave）** / **恢复自动保存（Resume autosave）** | 打开或关闭自动保存，并显示到下次自动保存的实时倒计时。 |

## 编辑

| 条目 | 它做什么 |
| --- | --- |
| **还原角色 / 声音 / 造型（Restore Sprite / Sound / Costume）** | 恢复你最后删除的东西。标签会指明条目。没有可还原内容时禁用。 |
| **撤销（Undo）** | 还原上一次更改。`Ctrl+Z`。 |
| **重做（Redo）** | 重新应用它。`Ctrl+Y`。 |
| **切换到积木（Switch to blocks）** / **切换到 Fractch（Switch to Fractch）** | 在积木和基于文本的 Fractch 视图之间翻转代码区域（见下文）。 |
| **插件（Addons）** | 打开[插件设置](/editor/addons)。 |
| **更改用户名（Change Username）** | 设置报告给项目和[云变量](/advanced/cloud-variables)的用户名。 |
| **打开 / 关闭 Turbo 模式（Turn on / Turn off Turbo Mode）** | 切换 turbo 模式。 |
| **打开 / 关闭自定义 FPS 模式（Turn on / Turn off custom FPS Mode）** | 在每秒 30 帧和 60 帧之间切换。参见[自定义 FPS](/advanced/custom-fps)。 |
| **启用 / 禁用云变量（Enable / Disable Cloud Variables）** | 为本次会话切换云变量。当它们不可用时，该项显示 **云变量不可用（Cloud Variables are not Available）** 并被禁用。 |
| **帮助（Help）** | 打开编辑器内帮助窗口。 |

在桌面应用上，还有一个条目打开桌面设置。

## 模式

**模式（Mode）** 菜单只在编辑器的愚人节期间出现。它提供 **普通模式（Normal mode）** 和 **Caturday 模式（Caturday mode）**（猫形积木），活动的那一个旁边有勾选标记。它改变积木的外观，而不是项目的行为。

## 工具

| 条目 | 它做什么 |
| --- | --- |
| **Git** | 打开[版本控制](/editor/git)窗口。 |
| **终端（Terminal）** | 在项目的虚拟文件系统上打开一个 shell 窗口。 |
| **实时协作（Live Collaboration）** | 打开[协作](/editor/collaboration)对话框。 |
| **调试器（Debugger）** | 切换[调试器](/editor/debugger)。 |
| **变量管理器（Variable Manager）** | 切换[变量管理器](/editor/variable-manager)。 |
| **项目资源管理器（Project Assets Manager）** | 以文件夹树浏览项目的造型、声音、字体、扩展和舞台资源，带搜索、网格和列表视图，以及下载或删除所选内容。 |
| **简单项目分析器（Simple Project Analyzer）** | 打开一个统计窗口，包含积木计数、评分式指标和角色细分。 |
| **性能分析器（Performance Profiler）** | 启动或停止 30 秒的热点积木、内存增长、被阻塞线程和克隆分析。 |
| **待办（ToDo）** | 切换项目待办列表。 |
| **添加扩展（Add Extension）** | 打开[扩展库](/extensions/overview)。`Ctrl+.` |
| **管理扩展（Manage Extensions）** | 列出项目中加载的扩展。`Ctrl+Shift+E`。 |

这里的多数条目来自内置插件；禁用某个插件会从菜单中移除其条目。

**终端** 在项目树上给你一个命令提示符，带有 `git` 子集，例如 `status`、`add`、`commit` 和 `log`；克隆、拉取、推送和合并仍留在 Git 窗口中。错误操作会直接编辑存储的项目文件，所以把它当作高级功能。

## 书签

**书签** 菜单管理[工作区书签](/editor/bookmarks)：保存的积木工作区视图。它有一个搜索框、**添加当前位置（Add Current Position）**、按分类分组的书签列表，以及 **导出（Export）**、**导入（Import）** 和 **全部清除（Clear all）**。书签存储在项目内。

`Ctrl+Alt+T` 添加书签；`Ctrl+Alt+1` 到 `Ctrl+Alt+9` 以及 `Ctrl+Alt+0` 切换到前十个。

## 设置

**设置** 按钮（`Ctrl+,`）打开[设置窗口](/editor/settings)，它有一个搜索字段、分区标签页，每个分区一页：编辑器、界面、舞台、积木区、样式、菜单栏、自动保存、调试器、版本控制、变量管理器、云服务、实验性、移除限制和危险区域。如果没有匹配，列表显示 **没有匹配的设置（No settings match）**。

## 右侧

最右侧是协作在线状态指示器和你的账户控件；一旦你登录 Bilup 账户，该区域会添加 **我的东西（My Stuff）** 和通知，退出登录时不显示任何内容。中间在你拥有的项目上显示项目标题、浏览次数，以及项目允许时的 **分享（Share）** 和 **重混（Remix）**。

你不需要账户即可编辑、加载项目或把项目保存到你的电脑；账户增加了保存到 Bilup、分享和设置同步。保存没有工具栏按钮：保存状态存在于 **文件** 菜单中，**立即保存** 和自动保存倒计时会告诉你接下来会发生什么。

## 另请参阅

- [编辑器界面](/editor/interface)
- [键盘快捷键](/editor/shortcuts)
- [设置](/editor/settings)
- [项目管理](/editor/project-management)
