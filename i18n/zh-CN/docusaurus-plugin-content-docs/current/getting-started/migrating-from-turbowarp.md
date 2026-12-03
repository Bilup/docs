---
title: 从 TurboWarp 迁移
sidebar_position: 6
---

# 从 TurboWarp 迁移

Bilup 构建在 TurboWarp 之上，所以编辑器会让你感到熟悉。编译器、插件系统、自定义帧率、自定义舞台大小、插值、高质量画笔和打包器都保留了下来。项目是相同的 `.sb3` 格式，所以 TurboWarp 项目通过 **文件**，然后 **从你的电脑加载** 就能打开，无需转换。

不同的是编辑器周边的平台：账户、社区、Git 托管和协作。

## 一览

| 方面 | TurboWarp | Bilup |
| --- | --- | --- |
| 编辑器 | 浏览器和桌面端 | 与社区站点同一个构建 |
| 编译器与插件 | 有 | 有，相同的插件集和编译器 |
| 社区与账户 | 没有内置社区 | Bilup Accounts、发布、关注、评论、钱包、通知 |
| 版本控制 | 未内置 | 编辑器内 Git，仓库托管在 git.bilup.org |
| 实时协作 | 未内置 | 带在线状态、光标和聊天的房间 |
| 扩展 | 扩展库和自定义 URL | 相同，外加 Bilup 扩展画廊 |
| 中文本地化 | 编辑器翻译 | 编辑器、文档和桌面端都有简体与繁体中文 |
| 桌面应用 | 有 | 有，带 Bilup 专属的额外功能 |

## 社区与账户

编辑器和社区站点出自同一个构建，所以浏览项目、打开编辑器和发布都在 [com.bilup.org](https://com.bilup.org/) 上完成。用 Bilup Accounts 登录后，可以用 **保存到 Bilup** 把项目存到你的账户、发布它、关注其他用户、接收通知，以及使用带每日奖励和装饰品的钱包。登录期间，你的编辑器设置会在设备间同步。

构建、运行、打包或在本地保存仍然不需要账户。见[项目管理](/editor/project-management)。

## git.bilup.org 上的 Git

Bilup 在项目文件里放了一个 Git 仓库。**工具** 菜单打开版本控制，其中包含变更、历史、分支、差异、远程、Bilup Accounts Git 和 Readme 视图。通用远程可以搭配任何 Git 托管。**Bilup Accounts Git** 把仓库托管在 [git.bilup.org](https://git.bilup.org/) 上，所以你可以用自己的 Bilup Accounts 登录来创建、推送和克隆公开或私有仓库，而不必另外准备令牌。见[Git](/editor/git)。

## 实时协作

在 **工具** 中，然后 **实时协作**，创建或加入房间。主机会中转编辑，参与者能看到彼此的在线状态、光标和聊天。私有房间会把加入请求排队，等待主机批准，主机也可以移除参与者。协作还是 alpha 状态；请保留还原点或一份副本。

连接设置里有一个 **对等端主机（Peer host）** 字段，让学校或实验室运行自己的信令服务器，而不使用默认的公共服务器。见[协作](/editor/collaboration)。

## 扩展

内置扩展和自定义扩展 URL 仍然保留。在此之上，Bilup 在 [extensions.bilup.org](https://extensions.bilup.org/) 运行一个扩展画廊，可以从编辑器扩展库里的 Bilup 扩展画廊入口进入。画廊扩展由社区贡献，且不运行在沙箱里；编辑器在加载前会提醒你。见[扩展概览](/extensions/overview)。

## 中文本地化

Bilup 提供编辑器的完整简体中文（zh-CN）和繁体中文（zh-TW）翻译，这份文档也用这两种语言以及英文发布。你可以在[设置](/editor/settings)里更改界面语言。

## Bilup 工具与设置

**工具** 菜单在 Git 和协作之外，还加入了调试器、变量管理器、项目资源管理器、简单项目分析器、性能分析器和待办列表，以及终端。设置里有版本控制、变量管理器和云服务页面，外观选项中包含磨砂玻璃主题。见[插件](/editor/addons)、[主题](/editor/themes)和[设置](/editor/settings)。

## 桌面端额外功能

Bilup 桌面应用（版本 2.1.2）把库和扩展打包进来以供离线使用，并增加了对 `.sb3`、`.sb2` 和 `.sb` 的原生处理、多窗口、内置打包器、崩溃报告和更新检查。可以从 [desktop.bilup.org](https://desktop.bilup.org/) 获取。见[安装](/getting-started/installation)。

## 切换前需要知道的

- **链接可能仍指向 turbowarp.org。** 较早的 TurboWarp 文档、插件页面和致谢使用 `turbowarp.org` 地址。Bilup 的编辑器和文档在 `bilup.org` 上；请使用 [com.bilup.org](https://com.bilup.org/) 和 [docs.bilup.org](https://docs.bilup.org/)。
- **选择你的云服务器。** 默认是 `wss://clouddata.turbowarp.org`，与 TurboWarp 使用的服务器相同。你可以在云服务设置里修改，或者用 `cloud_host` 参数。见[云变量](/advanced/cloud-variables)。
- **账户是分开的。** Bilup Accounts 有自己的登录；Scratch 账户和任何 TurboWarp 个人资料都不会带过来。
- **项目在共同的功能范围内可以双向移动。** TurboWarp 的 `.sb3` 可以在 Bilup 中打开。回去时，只用两个编辑器都支持的积木和扩展；社区、Bilup Accounts、Git 托管和实时协作在 TurboWarp 中没有对应物。

## 哪些保持不变

- 积木、编译器和运行时行为。见[积木概览](/blocks/overview)。
- [自定义 FPS](/advanced/custom-fps)、[自定义舞台大小](/advanced/custom-stage-size)、[高质量画笔](/advanced/high-quality-pen)、[插值](/advanced/interpolation)和[移除限制](/advanced/remove-limits)。
- [打包器](/packager/overview)以及 [URL 参数](/advanced/url-parameters)、[嵌入](/advanced/embedding)和[云变量](/advanced/cloud-variables)。

## 另见

- [简介](/getting-started/introduction)
- [编辑器导览](/getting-started/editor-tour)
- [从 Scratch 迁移](/getting-started/migrating-from-scratch)
