---
slug: /
title: Bilup 文档
hide_table_of_contents: true
---

# Bilup 文档

Bilup 是基于 TurboWarp 构建的 Scratch 修改版。它保留 Scratch 编辑器，并加入一个把积木编译成 JavaScript 的编译器、大量插件与主题、项目打包器、调试器、Git 版本控制、实时协作，以及带账户的社区站点。

编辑器和社区出自同一个构建。你可以在浏览器里完全使用 Bilup：[com.bilup.org](https://com.bilup.org/)，无需账户，也无需安装；当你要发布项目、关注他人、在设备间同步设置时，用 Bilup Accounts 登录。

## 从这里开始

- [简介](/getting-started/introduction) — Bilup 是什么，面向谁。
- [安装](/getting-started/installation) — 网页端、桌面应用，或者打包构建。
- [快速开始](/getting-started/quick-start) — 构建并运行第一个项目。
- [编辑器导览](/getting-started/editor-tour) — 编辑器的每个区域，并附上对应参考页面的链接。

## 从 Scratch 或 TurboWarp 而来

- [从 Scratch 迁移](/getting-started/migrating-from-scratch) — 哪些保持不变，哪些是新增的。
- [从 TurboWarp 迁移](/getting-started/migrating-from-turbowarp) — Bilup 在 TurboWarp 之上增加了什么。

## 编辑器

[编辑器参考](/editor/interface)介绍界面、[菜单栏](/editor/menu-bar)、[工作区](/editor/workspace)、[积木区](/editor/blocks-palette)、[角色](/editor/sprites)、[造型](/editor/costumes)、[声音](/editor/sounds)和[舞台](/editor/stage)。本节其余内容介绍原生 Scratch 没有的功能：[设置](/editor/settings)、[主题](/editor/themes)、[插件](/editor/addons)、[自定义积木](/editor/custom-blocks)、[Git](/editor/git)、[实时协作](/editor/collaboration)、[调试器](/editor/debugger)、[书签](/editor/bookmarks)、[变量管理器](/editor/variable-manager)和[打包](/editor/packaging)。

## 积木

[积木概览](/blocks/overview)说明积木形状、积木区，以及各个分类对应哪个页面。每个分类都有自己的参考页：[运动](/blocks/motion)、[外观](/blocks/looks)、[声音](/blocks/sound)、[事件](/blocks/events)、[控制](/blocks/control)、[侦测](/blocks/sensing)、[运算](/blocks/operators)、[变量与列表](/blocks/variables)和[自制积木](/blocks/my-blocks)。原生 Scratch 没有的积木汇总在 [Bilup 额外积木](/blocks/bilup-extras)。

## 扩展

[扩展概览](/extensions/overview)介绍加载、沙箱和内置库。单独页面分别介绍[画笔](/extensions/pen)、[音乐](/extensions/music)、[视频侦测](/extensions/video-sensing)、[文字朗读](/extensions/text-to-speech)、[翻译](/extensions/translate)、硬件扩展、[Bilup 积木](/extensions/bilup-blocks)、[补丁](/extensions/patching)和[自定义扩展](/extensions/custom-extension)。

## 高级

[高级](/advanced/javascript)汇总改变项目运行方式的设置与运行时选项：[自定义 FPS](/advanced/custom-fps)、[插值](/advanced/interpolation)、[高质量画笔](/advanced/high-quality-pen)、[自定义舞台大小](/advanced/custom-stage-size)、[无限克隆](/advanced/infinite-clones)、[移除围栏](/advanced/remove-fencing)、[移除限制](/advanced/remove-limits)、[防卡死计时器](/advanced/warp-timer)和[禁用编译器](/advanced/disable-compiler)。它也介绍[云变量](/advanced/cloud-variables)、[嵌入](/advanced/embedding)、[URL 参数](/advanced/url-parameters)和 [CORS](/advanced/cors)。

## 打包器

[打包器概览](/packager/overview)把一个项目变成独立的 HTML 页面、Electron 应用、NW.js 应用或 WKWebView 包，既可以在 [packager.bilup.org](https://packager.bilup.org/) 使用，也可以在编辑器里通过 **文件（File） → 打包项目（Package project）** 使用。

## 构建扩展

[构建扩展](/building-extensions/introduction)是开发者指南：积木注册、输入项、帽子积木、异步积木、沙箱与非沙箱扩展，以及兼容性和分享规则。

## API 与内部实现

[API 参考](/api-reference/overview)记录了虚拟机、运行时、线程，以及扩展、插件和 GUI 的 API。[内部实现](/internals/overview)面向修改 Bilup 本身的人，讲解架构、容器、状态和主题。

## 相关站点

- [Bilup 编辑器与社区](https://com.bilup.org/)
- [打包器](https://packager.bilup.org/)
- [桌面应用](https://desktop.bilup.org/)
- [扩展画廊](https://extensions.bilup.org/)
- [官方网站](https://www.bilup.org/)
- [GitHub 上的 Bilup](https://github.com/Bilup)
- [GitHub 上的本文档](https://github.com/Bilup/docs)

Bilup 自身的修改部分以 GPL-3.0 免费开源，与 Scratch Team 或 MIT 没有隶属关系。有疑问可以发到 support@bilup.org。
