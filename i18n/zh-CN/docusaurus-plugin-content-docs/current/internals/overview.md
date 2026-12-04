---
title: 内部概览
sidebar_position: 1
---

# 内部

本节说明 Bilup 编辑器是如何构建的：scratch-gui 的 React 和 Redux 架构、顶层组件如何组合、应用如何与虚拟机交互、状态如何管理、主题如何应用，以及插件系统如何工作。

它是[贡献](/contributing/overview)的配套内容。贡献告诉你如何检出、构建和修改代码。内部告诉你代码是如何组织的，好让这些修改说得通。

这是面向开发者的材料。如果你只想使用编辑器，你不需要这些内容。

## 范围

这里几乎所有内容都是关于 **scratch-gui** 的，因为界面、Redux store、主题引擎和插件框架都在那里。运行时和编译器位于 scratch-vm 中，在 [API 参考](/api-reference/overview)里单独介绍。scratch-gui 与 VM 交互的边界在[架构](/internals/architecture)中描述。

Bilup 是 TurboWarp 的分叉，TurboWarp 是 Scratch 的分叉。这里的大量结构继承自 Scratch 和 TurboWarp。各页会指出 Bilup 自己加了哪些层：社区站点、Bilup Accounts、窗口系统、自定义主题和 Frosted Glass。

## 各包负责什么

| 包 | 负责 |
| --- | --- |
| `scratch-gui` | 编辑器 UI、Redux store、插件、主题、社区 SPA、构建入口 |
| `scratch-vm` | 运行时、目标、积木、线程、编译器、扩展加载器 |
| `scratch-render` | WebGL 舞台：角色、画笔、碰撞查询 |
| `scratch-blocks` | 积木工作区和积木面板（Blockly 分叉） |
| `scratch-paint` | 造型和背景编辑器，带自己的 Redux reducer |
| `scratch-audio` | 声音播放和音频效果 |

你可以单独阅读 `scratch-gui`。VM 和渲染器作为依赖从 GitHub 分支引入，所以改 UI 不需要检出同级的其他仓库。改引擎行为则需要；见[项目结构](/contributing/project-structure)。

## 如何阅读代码

从你在意的那个页面的入口开始。`src/playground/editor.jsx` 是编辑器，`src/playground/community.jsx` 是站点，`src/playground/embed.jsx` 是嵌入播放器。每个入口都在一个已连接的根组件外面挂一棵由高阶组件组成的小树。

有两条约定几乎处处适用：

- `src/components/` 下的文件根据 props 渲染 UI。`src/containers/` 下的文件把这些组件连接到 Redux 和 VM。顶层 GUI 是主要例外：`src/components/gui/gui.jsx` 自己组合容器。
- 读取状态的形式是 `state.scratchGui.<slice>`。只有 `locales` 和 `scratchPaint` 在这个切片之外。

这两条约定在[组件](/internals/components)和[容器](/internals/containers)中描述，并以真实文件为例。

## 各页

1. [架构](/internals/architecture) 讲大局：React 加 Redux、两套高阶组件栈、通往 VM 的桥，以及单独构建的社区包。
2. [组件](/internals/components) 描述展示组件和容器/组件拆分。
3. [容器](/internals/containers) 解释把组件连接到 Redux 的容器模式。
4. [状态管理](/internals/state) 列出 `src/reducers/` 中的 reducer，以及选择器、action creator 和中间件如何配合。
5. [主题](/internals/theming) 讲 `Theme` 如何变成 CSS 自定义属性、积木颜色如何应用，以及 Frosted Glass 如何接入同一条流水线。
6. [插件系统](/internals/addons-system) 讲插件清单、设置存储、运行时和窗口系统。

## 未涵盖的内容

这些子系统的用户可见行为属于编辑器部分：[插件](/editor/addons)、[主题](/editor/themes)、[设置](/editor/settings)、[Git](/editor/git) 和[实时协作](/editor/collaboration)。VM 的公开 API 记录在 [API 参考](/api-reference/overview)中，包括[线程](/api-reference/threads)和 [VM API](/api-reference/vm-api)。

社区后端（`api/`）和 Bilup Accounts（`accounts-api/`）是 Go 服务，各自有 README。本节描述前端如何调用它们，不描述它们如何部署。

## 另请参阅

- [贡献概览](/contributing/overview)
- [项目结构](/contributing/project-structure)
- [API 参考](/api-reference/overview)
