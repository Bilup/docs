---
title: 从 Scratch 迁移
sidebar_position: 5
---

# 从 Scratch 迁移

Bilup 是在 Scratch 之上加了更多东西。积木、角色模型、画板编辑器和舞台都按你熟悉的方式工作，所以搬一个项目过来，基本上就是打开它，然后看看有什么新东西。

## 把项目搬过来

Bilup 使用与 Scratch 相同的 `.sb3` 项目格式。

1. 在 Scratch 中，用 **文件**，然后 **保存到你的电脑** 把项目下载为 `.sb3` 文件。
2. 在 Bilup 中，用 **文件**，然后 **从你的电脑加载**（`Ctrl+O`）选择那个文件。

角色、造型、声音、变量、列表和脚本都会带过来。你可以从 Bilup 保存回 `.sb3`，再在 Scratch 中打开，前提是项目没有用到 Scratch 缺少的功能。

## 哪些完全不变

- 积木分类和标准积木的行为。见[积木概览](/blocks/overview)。
- 角色、背景、造型和声音，包括 Scratch 标准库。
- 画板编辑器和声音编辑器。见[造型](/editor/costumes)和[声音](/editor/sounds)。
- 项目格式：`.sb3` 仍然是一个装着 `project.json` 和素材的 zip。
- 鼠标、键盘和舞台坐标，所以现有的游戏玩法一样。

## 哪些会变

| 方面 | 在 Bilup 中 |
| --- | --- |
| 速度 | 脚本会被编译成 JavaScript，所以大多数项目运行得更快。依赖解释器精确时序的项目可能表现略有不同。见[禁用编译器](/advanced/disable-compiler)。 |
| 帧率 | 默认 30 FPS，可选 60 FPS，还有自定义帧率字段。见[自定义 FPS](/advanced/custom-fps)。 |
| 舞台大小 | 默认 480x360，可替换为自定义大小。见[自定义舞台大小](/advanced/custom-stage-size)。 |
| 积木 | 标准分类里有额外积木，还有画笔、音乐、视频与人脸侦测、文字、翻译、硬件等扩展。见[扩展概览](/extensions/overview)。 |
| 界面 | 主题、插件、查找栏、书签和变量管理器。见[主题](/editor/themes)和[插件](/editor/addons)。 |
| 工作流 | 还原点、自动保存、Git 和实时协作。见[还原点](/editor/restore-points)、[Git](/editor/git)和[协作](/editor/collaboration)。 |

## 哪些内容无法在 scratch.mit.edu 上运行

Bilup 可以打开和保存 Scratch 项目，但反过来只对停留在 Scratch 功能范围内的项目成立。如果项目用到以下内容，就无法在 scratch.mit.edu 上正确运行：

- **Bilup 积木或补丁。** 这两个扩展都是内置的，并标记为与 Scratch 不兼容。使用它们积木的项目无法在 scratch.mit.edu 上运行。见 [Bilup 积木](/extensions/bilup-blocks)和[补丁](/extensions/patching)。
- **自定义报告积木。** Bilup 允许自定义积木用 **return** 积木返回值。Scratch 的自定义积木只是命令，所以 return 积木和围绕它的报告积木定义都没有对应物。见[自定义积木](/editor/custom-blocks)。
- **自定义舞台尺寸或自定义帧率。** Scratch 使用固定的 480x360 舞台和 30 FPS；为其他尺寸或帧率调整过的项目，看起来或玩起来会不一样。
- **Scratch 没有的任何其他积木**，包括扩展库里的社区扩展，以及 [Bilup 额外积木](/blocks/bilup-extras)中列出的额外运算和控制积木。
- **另一台服务器上的云变量。** Scratch 把云变量连接到它自己的云服务；Bilup 使用不同的服务器。见[云变量](/advanced/cloud-variables)。

如果项目还必须能在 Scratch 上运行，就只用标准积木和 Scratch 自带的扩展，并在分享前先在那边测试。

## 账户与分享

Scratch 账户和 Bilup Accounts 是分开的。用 Bilup Accounts 登录才能发布到 Bilup 社区、关注他人和评论。构建、运行项目或把项目保存到你的电脑都不需要账户。见[项目管理](/editor/project-management)。

## 关于云变量的说明

Bilup 支持云变量，但它们没有连接到 Scratch 的云服务。使用过 Scratch 云变量的项目仍然可以打开；已存储的云数据不会随之而来，变量会从空值开始。见[云变量](/advanced/cloud-variables)。

## 另见

- [快速开始](/getting-started/quick-start)
- [编辑器导览](/getting-started/editor-tour)
- [从 TurboWarp 迁移](/getting-started/migrating-from-turbowarp)
