---
title: 安装
sidebar_position: 2
---

# 安装

Bilup 免费开源。没有需要购买的东西，网页版也无需安装。你可以用三种方式使用 Bilup：在浏览器里、作为桌面应用，或者通过打包器把单个项目构建成独立版本。

## 在网页上使用 Bilup

在当前版本的浏览器中打开 [com.bilup.org](https://com.bilup.org/)。这个站点是社区应用，它的编辑器位于 [com.bilup.org/editor.html](https://com.bilup.org/editor.html)。两者加载同一个构建，所以在创作和浏览之间切换不需要另开一个程序。

创建或编辑项目、从磁盘打开 `.sb3`、把项目保存回磁盘、使用内置扩展、打包项目，都不需要账户。

## 哪些操作需要账户

Bilup Accounts 是站点社区部分的登录方式。它与 Scratch 账户相互独立。

| 操作 | 需要 Bilup Accounts 账户 |
| --- | --- |
| 创建和编辑项目 | 不需要 |
| 在电脑上打开和保存 `.sb3` 文件 | 不需要 |
| 使用编译器、插件、主题和内置扩展 | 不需要 |
| 打包项目 | 不需要 |
| 把项目保存到 Bilup | 需要 |
| 发布和分享项目 | 需要 |
| 关注用户、评论和接收通知 | 需要 |
| 钱包、每日奖励和装饰品 | 需要 |
| 在设备间同步设置 | 需要 |

登录后还会启用 **保存到 Bilup（Save to Bilup）**；把项目上传到那里并不等于发布。分享是项目页面上的另一个步骤。见[项目管理](/editor/project-management)。

## 桌面应用

桌面应用在 Electron 窗口里运行同一个编辑器。它增加了对 `.sb3`、`.sb2` 和 `.sb` 文件的原生处理、多个编辑器窗口、为离线使用而打包的库和扩展、内置打包器、崩溃报告和更新检查。

当前版本是 **2.1.2**。可以从 [desktop.bilup.org](https://desktop.bilup.org/) 或 [github.com/Bilup/desktop/releases](https://github.com/Bilup/desktop/releases) 下载。

| 平台 | 安装包 |
| --- | --- |
| Windows 10 及更高版本 | NSIS 安装程序、便携版可执行文件、Microsoft Store（AppX） |
| macOS | 适用于 Apple Silicon 和 Intel 的通用 DMG、Mac App Store |
| Linux | Debian 包（`.deb`）、AppImage、`tar.gz`、Snap |

桌面应用是可选的。每一项核心编辑功能在网页上都能用，项目以普通 `.sb3` 文件在两边之间移动。

## 打包项目

[Bilup 打包器](https://packager.bilup.org/)把一个项目构建成可以分发的东西：HTML 文件或 zip，或者适用于 Windows、macOS、Linux 的桌面应用。它是为你自己的项目准备的构建工具，不是 Bilup 本身的安装程序。

在 **文件（File）** 中，然后 **打包项目（Package project）**（`Ctrl+P`）把当前项目在打包器中打开，或者在打包器站点上传一个 `.sb3`。打包器有自己的运行时选项，包括动态调整舞台大小、自定义加载界面、代码保护，以及自定义图标和名称。见[打包器概览](/packager/overview)。

## 浏览器要求

Bilup 可以在当前版本的 Chrome、Edge、Firefox 和 Safari 中运行。它需要 JavaScript、用于舞台渲染器的 WebGL，以及用于声音的 Web Audio API。

如果舞台一直空白，或者编辑器提示 WebGL 不可用，请检查浏览器设置里是否启用了硬件加速和 WebGL。更新显卡驱动或换一个浏览器通常就能解决。

## 下一步

- [快速开始](/getting-started/quick-start)：构建你的第一个项目。
- [编辑器导览](/getting-started/editor-tour)：了解界面。

## 另见

- [打包器概览](/packager/overview)
- [项目管理](/editor/project-management)
- [设置](/editor/settings)
