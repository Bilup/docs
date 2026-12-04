---
title: 编辑器导览
sidebar_position: 4
---

# 编辑器导览

这是 Bilup 编辑器的地图。每个区域都链接到它的参考页面。关于各区域如何组合在一起，见[编辑器界面](/editor/interface)。

窗口围绕菜单栏、三个编辑标签页和右侧的舞台列构成。

## 菜单栏

顶部横条包含 **文件（File）**、**编辑（Edit）**、**模式（Mode）**、**工具（Tools）** 和 **书签（Bookmarks）** 菜单，以及 **设置（Settings）** 按钮和项目标题。**模式** 菜单只在愚人节期间出现，提供普通模式和猫咪模式。右侧是保存状态、协作在线状态指示器，以及你的账户或登录提示。

- 菜单及其项目：[菜单栏](/editor/menu-bar)
- 编辑器偏好设置：[设置](/editor/settings)

## 三个编辑标签页

编辑区左上方有三个标签页，用来切换面板显示的内容：

- **代码（Code）**：[积木区](/editor/blocks-palette)和[工作区](/editor/workspace)。
- **造型（Costumes）**，选中舞台时标为 **背景**：画板编辑器。见[造型](/editor/costumes)。
- **声音（Sounds）**：声音编辑器。见[声音](/editor/sounds)。

切换标签页时，舞台、角色面板和菜单栏都保持原位。

## 积木区

积木区按分类从上到下列出积木：**运动**、**外观**、**声音**、**事件**、**控制**、**侦测**、**运算**、**字符串**、**变量** 和 **自制积木**。扩展分类在加载后添加到下方，例如 **Bilup 积木**、**插件**，或者扩展库中扩展的分类。

- 积木区及其搜索：[积木区](/editor/blocks-palette)
- 每个分类做什么：[积木概览](/blocks/overview)
- 添加扩展积木：[扩展概览](/extensions/overview)

## 工作区

中间区域用来拼装脚本。积木会吸附在一起，注释可以附着在积木上，右键菜单提供复制和删除。Bilup 增加了用于跳转到积木和变量的查找栏、用于保存视角位置的工作区书签，以及让积木可以返回值的自定义报告积木。

- 工作区本身：[工作区](/editor/workspace)
- 跳转到任意积木或变量：[查找栏](/editor/find-bar)
- 在大项目中保存位置并跳转：[书签](/editor/bookmarks)
- 定义你自己的积木：[自定义积木](/editor/custom-blocks)

## 舞台

舞台在右侧，上方是它的控制按钮：

- **绿旗（green flag）** 启动项目；**停止（stop）** 停下所有脚本。
- **暂停（Pause）** 和 **单步（frame step）** 按钮可以显示在它们旁边。两者都在[设置](/editor/settings)中启用，单步会在项目暂停时前进一帧。
- 舞台尺寸按钮在隐藏、小、大和全屏布局之间切换，全屏按钮播放项目时不带编辑器。

- 舞台及其控制：[舞台](/editor/stage)
- 修改舞台尺寸：[自定义舞台大小](/advanced/custom-stage-size)
- 修改帧率：[自定义 FPS](/advanced/custom-fps)

## 角色面板

舞台下方是角色列表，上面显示所选角色的名称、位置、大小、方向和可见性。面板右下角的圆形添加角色按钮打开角色库、惊喜、绘制和上传选项。

- 管理角色：[角色](/editor/sprites)

## 背包

背包是编辑器底部的一条可折叠栏。打开它可以在项目之间拖动角色、造型、声音和脚本。它绑定到你的账户而不是单个项目，所以其中的内容在多次会话之间都能用。

- 在项目之间复用素材：[背包](/editor/backpack)

## 右下角控件

右下角有两组小控件。在工作区里，缩放控件可以放大、缩小和重置视图。在角色面板里，添加角色按钮打开添加角色菜单。两者分别在[工作区](/editor/workspace)和[角色](/editor/sprites)中介绍。

## 工具菜单

**工具（Tools）** 菜单汇集了 Bilup 较大的工具：

- **Git**：版本控制，包括 git.bilup.org 上的仓库。见[Git](/editor/git)。
- **终端（Terminal）**：一个高级的实验性终端。
- **实时协作（Live Collaboration）**：主持或加入共享编辑房间。见[协作](/editor/collaboration)。
- **调试器（Debugger）** 和 **变量管理器（Variable Manager）**：检查执行过程并批量编辑变量。见[调试器](/editor/debugger)和[变量管理器](/editor/variable-manager)。
- **项目资源管理器（Project Assets Manager）**、**简单项目分析器（Simple Project Analyzer）**、**性能分析器（Performance Profiler）** 和 **待办（ToDo）**：检查素材、查找项目问题、分析性能并维护任务列表。这些是插件；见[插件](/editor/addons)。
- **添加扩展（Add Extension）** 和 **管理扩展（Manage Extensions）**：加载、导入和查看扩展。见[扩展概览](/extensions/overview)。

## 另见

- [编辑器界面](/editor/interface)
- [快速开始](/getting-started/quick-start)
- [主题](/editor/themes)和[快捷键](/editor/shortcuts)
- [项目管理](/editor/project-management)
