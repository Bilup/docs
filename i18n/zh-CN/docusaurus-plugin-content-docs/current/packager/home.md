---
title: Bilup 打包器
slug: /packager/
hide_table_of_contents: true
---

# Bilup 打包器

Bilup 打包器把 Scratch 或 Bilup 项目变成一个可以交付的文件：一个 HTML 文件、一个给网站用的 zip，或一个 Windows、macOS 或 Linux 的桌面应用。输出捆绑了 Bilup 运行时，所以它不需要编辑器，也不需要 Bilup 网站就能运行。

引擎是 `@bilup/packager` 包。它运行在浏览器中（[packager.bilup.org](https://packager.bilup.org/)）、Bilup 编辑器的一个窗口中、Bilup Desktop 中，以及作为 Node.js 模块。

## 打开它的方式

| 位置 | 方式 |
| --- | --- |
| Web | 打开 [packager.bilup.org](https://packager.bilup.org/) 并加载一个项目。 |
| 编辑器 | 选择 **文件 → 打包项目**（`Ctrl+P`）。当前项目会直接发送过去。 |
| 桌面应用 | Bilup Desktop 中的同一菜单项，使用捆绑的打包器副本。 |
| Node.js | `require('@bilup/packager')`，自己驱动引擎。 |

## 它接受什么

- Scratch 项目 ID 或项目 URL。
- 上传的 `.sb3`、`.sb2`、`.sb` 或 `project.json`。
- 编辑器中当前打开的项目。

## 它产出什么

| 环境 | `target` 值 | 输出 |
| --- | --- | --- |
| 纯 HTML | `html` | 一个自包含的 `.html` 文件 |
| Zip | `zip` | 包含 `index.html`、`script.js` 和资源的 zip |
| Zip，单资源 | `zip-one-asset` | 项目打包成一个 blob 的 zip |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | 包含可运行桌面应用的 zip |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | 包含可运行桌面应用的 zip |
| WKWebView | `webview-mac` | 一个 macOS 应用包 |

## 开始使用

- [概览](/packager/overview)：输入、选项和 Node.js API 都在一处。
- [编辑器集成](/packager/editor-integration)：**打包项目** 发送了什么。
- [嵌入](/packager/embedding)：把 HTML 输出放进你自己的页面。
- [动态舞台缩放](/packager/dynamic-stage-resize) 和 [特殊云行为](/packager/special-cloud-behaviors)：两个打包器独有的运行时功能。
- [离线](/packager/offline)：在没有能正常连接 `com.bilup.org` 的网络时打包。
- [商业使用](/packager/commercial-use)：出售构建产物时的许可。

打包器与编辑器共享运行时选项，所以只要选项一致，项目在编辑器中的行为与构建中的行为相同。确切的映射见[选项表](/packager/overview#options)。
