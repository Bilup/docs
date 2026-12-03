---
title: API 参考总览
sidebar_position: 1
---

Bilup 由一组 JavaScript 包构成：`scratch-vm`（运行项目的引擎）、`scratch-render`（WebGL
渲染器）、`scratch-blocks`（积木编辑器）、`scratch-paint`（造型编辑器）、`scratch-audio`（声音
播放）和 `scratch-gui`（把它们串起来、同时托管社区站点的 React 应用）。本节记录 `scratch-vm`
和 `scratch-gui` 的编程接口。

它面向高级用户、扩展作者，以及把 Bilup 嵌入自己页面的人。如果你只想做项目，这些你都不需要。
如果你想用脚本控制正在运行的项目、写扩展，或自己驱动运行时，从这里开始。

## 访问运行中的实例

编辑器或播放器打开时，scratch-gui 会在 `window` 上放两个对象，供调试和写脚本使用：

- `window.vm` 是活的 [`VirtualMachine`](/api-reference/vm-api) 实例。它在 VM 管理器以一个未
  初始化的 VM 挂载时设置（见 `src/lib/components/vm-manager-hoc.jsx`）。
- `window.ReduxStore` 是应用的 Redux store（见 `src/lib/components/app-state-hoc.jsx`），
  用来查看 GUI 状态很方便。

在编辑器上打开浏览器控制台试试：

```js
// The VM that runs the current project
window.vm

// Start the project, as if the green flag was clicked
window.vm.greenFlag();

// The renderer, if one is attached
window.vm.renderer

// The engine runtime (targets, threads, blocks, IO devices)
window.vm.runtime

// The Redux state of the editor
window.ReduxStore.getState().scratchGui
```

这些全局对象是为交互式使用而存在的。它们不是稳定的、有版本号的 API，不同构建之间可能变化。
扩展应该改用[扩展 API](/api-reference/extension-api)，它显式传入 `Scratch.vm`。

## 分层

- [VM API](/api-reference/vm-api)：公开的 `VirtualMachine` 类。加载和保存项目、控制播放、
  管理角色/造型/声音，并读取状态。嵌入者打交道的就是它。
- [GUI API](/api-reference/gui-api)：scratch-gui 导出的 React 入口，让你在自己的应用里渲染
  编辑器或播放器。
- [扩展 API](/api-reference/extension-api)：扩展作者编写时所针对的 `Scratch` 对象（`BlockType`、
  `ArgumentType`、`Scratch.extensions.register`，以及沙箱权限助手）。
- [积木注册](/api-reference/block-registration)：opcode 和帽子积木如何接入运行时。
- [线程](/api-reference/threads)：真正执行脚本的线程和调度器模型。
- [运行时 API](/api-reference/runtime)：持有目标、IO 设备、监视器并启动线程的引擎
  （`vm.runtime`）。
- [插件 API](/api-reference/addon-api)：插件用户脚本收到的 `addon` 对象。这个只属于 Bilup 的
  编辑器构建。
- [事件](/api-reference/events)：VM 发出的事件。
- [实用工具](/api-reference/utilities)：`Cast`、`Color` 和 `MathUtil` 这类辅助模块。

## 嵌入

如果你想把一个 Bilup 项目放到自己的页面上，通常不必直接对着 VM 开发；你可以用
[打包器](/packager/overview)或[嵌入 iframe](/advanced/embedding)。只有当你需要这些工具给不了
的控制时，才直接对着 VM/GUI 开发。

## 另见

- [构建扩展](/building-extensions/introduction)
- [内部原理：架构](/internals/architecture)
- [项目中的 JavaScript](/advanced/javascript)
