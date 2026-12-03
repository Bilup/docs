---
title: 快速开始
sidebar_position: 3
---

# 快速开始

本页从空白编辑器开始，构建一个小而完整的项目。它假定你没有 Bilup 使用经验，也不需要账户。

## 打开编辑器

前往 [com.bilup.org](https://com.bilup.org/) 并打开编辑器，或者直接访问 [com.bilup.org/editor.html](https://com.bilup.org/editor.html)。编辑器会在当前所选角色的 **代码（Code）** 标签页打开。

窗口左上方有三个编辑标签页：

- **代码（Code）** 显示积木区和**工作区**。
- **造型（Costumes）** 显示所选角色的画板编辑器。选中舞台时，这个标签页会标为 **背景（Backdrops）**。
- **声音（Sounds）** 显示声音编辑器。

## 添加代码

[积木区](/editor/blocks-palette)在左侧，按分类分组。中间的[工作区](/editor/workspace)用来拼装脚本。

1. 在 **事件** 中，把 `when green flag clicked` 积木拖进工作区。这个帽子积木会在项目运行时启动脚本。
2. 在 **外观** 中，把 `say [Hello!] for (2) seconds` 积木拖过来，扣在帽子积木下面。
3. 在 **运动** 中，把 `move (10) steps` 积木拖到它下面。
4. 在 **控制** 中，把 `forever` 积木拖到 `move` 积木外面，让角色一直移动。

积木的凹槽对齐后就会吸在一起。要移除积木，把它拖回积木区。

## 运行它

[舞台](/editor/stage)在右侧，上方是运行控制按钮。点击 **绿旗（green flag）** 启动项目；角色会打招呼并开始移动。点击 **停止（stop）** 标志可以停下所有脚本。

**暂停** 和 **单步** 按钮也可能出现在绿旗旁边。它们由[设置](/editor/settings)里的 **显示暂停按钮（Show Pause Button）** 和 **显示单步按钮（Show Frame Step Button）** 控制。

如果角色走出边缘，就加入 **运动** 中的 `if on edge, bounce`，放在 `forever` 循环里面。

## 改变外观和声音

在[角色面板](/editor/sprites)中选中舞台并打开 **背景（Backdrops）** 标签页，选择或绘制一个背景。选中一个角色并打开 **造型（Costumes）** 编辑它的外观。**声音（Sounds）** 标签页管理两者的音频。

编辑器见[造型](/editor/costumes)和[声音](/editor/sounds)，添加和整理角色、造型与背景见[角色](/editor/sprites)。

## 保存它

**文件（File）** 菜单提供两种保存方式：

- **保存到你的电脑（Save to your computer）** 会下载一个 `.sb3` 文件。这不需要账户。**从你的电脑加载（Load from your computer）**（`Ctrl+O`）以后可以打开它。只要项目只用了它们支持的功能，这个文件在 Scratch 和 TurboWarp 里也能打开。
- **保存到 Bilup（Save to Bilup）** 把项目上传到你的 Bilup Accounts 账户，这样你可以在另一台设备上取用。它需要登录，而且上传不会发布项目。分享稍后在项目页面上进行。

完整的保存与分享流程见[项目管理](/editor/project-management)。

## 还原点和自动保存

Bilup 会在你工作时保留本地快照，所以崩溃或误改不必让你失去项目。

- **文件**，然后 **还原点（Restore points）**（`Alt+R`）打开还原点管理器，你可以回退到更早的快照。
- **文件**，然后 **创建还原点（Create restore point）** 会立刻创建一个，例如在一次有风险的修改之前。
- 自动保存开启时，文件菜单会显示 **暂停自动保存（Pause autosave）** 或 **恢复自动保存（Resume autosave）**，并带有距下次保存的倒计时。

还原点存储在浏览器里，与保存到文件或账户是分开的。见[还原点](/editor/restore-points)。

## 接下来去哪里

- [编辑器导览](/getting-started/editor-tour)标出界面的每个区域。
- [积木概览](/blocks/overview)是每个积木分类的参考。
- [扩展概览](/extensions/overview)为画笔、音乐、翻译、硬件等添加积木。
- [设置](/editor/settings)介绍编译器、帧率、舞台大小以及其他编辑器选项。
