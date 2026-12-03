---
title: 打包项目
sidebar_position: 24
---

**Bilup 打包器（Bilup Packager）** 把项目变成一个不依赖编辑器的独立构建。你可以生成单个 HTML 文件、ZIP，或适用于 Windows、macOS、Linux 的原生应用。打包产物内嵌 Bilup 运行时和编译器，因此能以你选择的设置全速运行。

打包器是位于 [packager.bilup.org](https://packager.bilup.org/) 的独立 Web 应用。编辑器可以直接把当前项目交给它。

## 打开打包器

选择 **文件（File）→ 打包项目（Package project）**（`Ctrl+P`）。编辑器会打开打包器并通过 `postMessage` 握手传递当前项目；不会先写入文件。

你也可以单独打开打包器，在其中加载项目。

## 导入项目

打包器接受：

- Scratch 项目 ID 或项目 URL。
- 上传的 `.sb3`、`.sb2`、`.sb` 或 `project.json`。
- 来自编辑器的当前项目。

未分享的 Scratch 项目无法按 ID 加载。请下载 `.sb3` 再上传。

## 输出

| 输出 | 用途 |
| --- | --- |
| **HTML 文件（HTML file）** | 一个自包含文件，可托管、嵌入或离线打开。 |
| **ZIP** | HTML 及其资源作为独立文件。 |
| **Electron** | 使用 Electron 运行时的桌面应用。 |
| **NW.js** | 使用 NW.js 的桌面应用。 |
| **WKWebView** | 使用 WKWebView 的 macOS 封装。 |

在 macOS 上，NW.js 和 WKWebView 输出无法使用自定义应用图标。其他环境可以。

大型二进制文件（例如 Electron 运行时）会按需下载并缓存在本地，所以桌面目标的首次构建比之后更慢。

## 运行时选项

打包器提供与编辑器相同的运行时控件：

- 帧率和[自定义帧率](/advanced/custom-fps)。
- [插值](/advanced/interpolation)。
- [高质量画笔](/advanced/high-quality-pen)。
- [自定义舞台大小](/advanced/custom-stage-size)。
- [防卡死计时器](/advanced/warp-timer)。
- 编译器开或关。
- 云变量服务器。

它还增加了打包器独有的选项：

- **动态舞台缩放（Dynamic stage resize）**，让舞台跟随窗口或全屏尺寸。
- 为具有保留名称的云变量提供的**特殊云行为（Special cloud behaviours）**。
- 自定义加载屏幕。
- 屏幕控件。
- 压缩和代码保护。
- 自定义图标、应用名称和版本。

具体控件取决于所选的输出。桌面目标会显示图标和版本字段；纯 HTML 构建不会。

## 在代码中使用打包器

引擎以 `@bilup/packager` 发布。Node API 加载项目，然后为目标环境调用构建器：

```js
const Packager = require('@bilup/packager');

const loadedProject = await Packager.loadProject(buffer, (type, a, b) => {
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;
packager.options.turbo = true;

const result = await packager.package();
// result.data is a Uint8Array, result.type is "text/html" or "application/zip".
```

该 API 被标记为 beta，可能在不同版本之间变化。桌面应用和 Web 打包器使用同一个引擎。

## 打包与分享

这是两条不同的分发路径：

- **分享** 把项目发布到 Bilup 社区站点。人们在浏览器播放器中游玩，项目页面提供周边页面、评论和统计。
- **打包** 生成由你自己分发的文件或应用。它不依赖 Bilup 站点，也不包含 Bilup 播放器的界面外壳。

一个项目可以既分享又打包。

## 许可与商业使用 {#licensing-and-commercial-use}

Bilup 的修改是 GPL-3.0。你可以出售用 Bilup 制作的游戏，包括打包构建。Scratch 的商标和资源规则仍然适用：不要以暗示背书的方式使用 Scratch 品牌，也不要把 Scratch 资源当作自己的重新分发。

## 另请参阅

- [打包器概览](/packager/overview) 获取完整选项列表
- [编辑器集成](/packager/editor-integration)
- [嵌入打包后的项目](/packager/embedding)
- [离线打包器](/packager/offline)和[商业使用](/packager/commercial-use)
- [项目管理](/editor/project-management)
