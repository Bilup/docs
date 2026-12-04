---
title: 简介
sidebar_position: 1
---

# 简介

Bilup 是基于 TurboWarp 的 Scratch 修改版，而 TurboWarp 本身是 Scratch 3 的分支。项目使用与 Scratch 相同的积木、角色、造型、声音和舞台，以及相同的 `.sb3` 文件格式。在这个基础上，Bilup 加入了编译器、编辑器工具和社区平台。

编辑器和社区站点是同一个应用：[com.bilup.org](https://com.bilup.org/)。你可以直接打开它开始创作，无需账户，也没有东西要安装。只有在在线部分才需要账户：发布、关注以及其他社区功能。

## Bilup 增加了什么

- **一个编译器。** 积木会被翻译成 JavaScript，因此大多数项目比标准 Scratch 解释器运行得更快。如果要对比行为，见[禁用编译器](/advanced/disable-compiler)。
- **对运行时的控制。** 你可以把帧率提高到 30 FPS 以上，并用自定义尺寸替换 480x360 的舞台。见[自定义 FPS](/advanced/custom-fps)和[自定义舞台大小](/advanced/custom-stage-size)。
- **主题与插件。** 内置浅色、深色、午夜和高对比度主题，完全自定义主题，以及带独立设置页面的半透明 **磨砂玻璃（Frosted Glass）** 主题。插件会改变编辑器和播放器的行为。见[主题](/editor/themes)和[插件](/editor/addons)。
- **完整的中文本地化。** 编辑器界面和这些文档提供简体中文（zh-CN）、繁体中文（zh-TW）以及英文版本。
- **实时协作。** 多人可以同时编辑同一个项目，带在线状态、光标和聊天。它使用 WebRTC 加信令服务器；默认是公共服务器，连接设置里有一个 **对等端主机（Peer host）** 字段，学校或实验室可以指向自己的服务器。见[实时协作](/editor/collaboration)。
- **Git 版本控制。** 每个项目都可以自带仓库，包括历史、分支、差异和远程。仓库可以通过 Bilup Accounts Git 托管在 [git.bilup.org](https://git.bilup.org/)，也可以放在任何通用 Git 远程。见[Git](/editor/git)。
- **一个扩展画廊。** 内置扩展如画笔、音乐和 Bilup 积木，还有来自 [extensions.bilup.org](https://extensions.bilup.org/) 的社区扩展，你可以在编辑器里直接浏览。见[扩展概览](/extensions/overview)。
- **一个打包器。** 它把一个项目变成独立的网页或桌面应用。见[打包器](/packager/overview)。
- **一个桌面应用。** 同一个编辑器，带原生文件处理、多窗口、离线库、内置打包器和自动更新。见[安装](/getting-started/installation)。
- **编辑器工具。** 调试器、[还原点](/editor/restore-points)和自动保存、变量管理器、查找栏，以及工作区书签。**工具（Tools）** 菜单里还有 **性能分析器（Performance Profiler）**、**项目资源管理器（Project Assets Manager）**、**简单项目分析器（Simple Project Analyzer）** 和一个 **待办（ToDo）** 列表。这些是插件；见[插件](/editor/addons)。
- **Bilup Nova。** 可选的 AI 辅助：你接入自己从受支持服务商取得的 API 密钥，用它协助编辑积木，并生成简单的背景和角色外观。功能集在 [Bilup 官网](https://www.bilup.org/)有介绍。

## Bilup Accounts

Bilup Accounts 是整个站点使用的登录方式。登录后可以启用 **保存到 Bilup（Save to Bilup）** 和发布、关注其他用户、通知、带每日奖励和装饰品的钱包，以及在设备间同步编辑器设置。它与 Scratch 账户相互独立。构建、运行项目或在本地保存 `.sb3` 文件都不需要它。见[项目管理](/editor/project-management)。

## 这份文档写给谁

这份文档面向三类读者：

- 如果你**从 Scratch 过来**，你熟悉的一切仍然适用。请从[从 Scratch 迁移](/getting-started/migrating-from-scratch)和[快速开始](/getting-started/quick-start)开始。
- 如果你**从 TurboWarp 过来**，编辑器会让你感到熟悉；[从 TurboWarp 迁移](/getting-started/migrating-from-turbowarp)介绍 Bilup 增加了什么、改变了什么。
- 如果你是**高级用户或开发者**，Bilup 通过 JavaScript、自定义扩展和一套有文档的 API 暴露运行时。见 [JavaScript](/advanced/javascript)、[构建扩展](/building-extensions/introduction)和 [API 参考](/api-reference/overview)。

## 下一步

- [安装](/getting-started/installation)：在网页、桌面应用或通过打包器使用 Bilup。
- [快速开始](/getting-started/quick-start)：构建第一个项目。
- [编辑器导览](/getting-started/editor-tour)：了解各个部分在哪里。

## 另见

- [编辑器界面](/editor/interface)
- [从 Scratch 迁移](/getting-started/migrating-from-scratch)
- [从 TurboWarp 迁移](/getting-started/migrating-from-turbowarp)
