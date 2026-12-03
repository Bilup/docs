---
title: 概览
sidebar_position: 1
---

# Bilup 打包器

Bilup 打包器把一个项目转换成可分发的构建产物。它是项目编译器，不是播放器：它读取 `.sb3`（或 `.sb2`、`.sb`、`project.json`），分析它，然后写出一个包含项目加 Bilup 运行时的新文件。

它存在于四个地方，都由同一个 `@bilup/packager` 包支撑：

| 宿主 | 位置 |
| --- | --- |
| Web 应用 | [packager.bilup.org](https://packager.bilup.org/) |
| 编辑器窗口 | **文件 → 打包项目**（`Ctrl+P`），见[编辑器集成](/packager/editor-integration) |
| 桌面应用 | Bilup Desktop 中的同一菜单项，它捆绑了打包器 |
| Node.js | `require('@bilup/packager')` |

## 输入

打包器一次处理一个项目：

- Scratch 项目 ID 或项目 URL；
- 上传的 `.sb3`、`.sb2`、`.sb` 或 `project.json`；
- 编辑器中当前打开的项目，通过 `postMessage` 传输。

`project.json` 不附带资源。打包器会在打包前下载它引用的资源，所以这类项目的首次加载更慢。未共享的 Scratch 项目无法通过 ID 获取；请下载 `.sb3` 再上传（[详情](/advanced/unshared-projects)）。

## 输出环境

环境就是 `target` 选项。基于 zip 的目标返回 `application/zip`；`html` 返回 `text/html`。

| 分组 | `target` | 说明 |
| --- | --- | --- |
| 纯 HTML | `html` | 单文件，可从 `file://` 和任何主机运行 |
| Zip | `zip` | `index.html`、`script.js` 和项目资源作为独立文件 |
| Zip，单资源 | `zip-one-asset` | 项目和资源打包进一个 blob；不推荐 |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | 基于下载的桌面构建 |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | 基于下载的桌面构建 |
| WKWebView | `webview-mac` | 仅 macOS |

桌面目标不在本地编译。打包器下载匹配的 Electron 或 NW.js 二进制文件，用 SHA-256 校验和验证它，并缓存它。在浏览器中缓存是一个名为 `p4-large-assets` 的 IndexedDB 数据库；在 Node.js 下是 `node_modules/@bilup/packager/.packager-cache` 文件夹。因此针对某个目标的首次构建很慢，之后的构建很快。

一个已知限制：在 NW.js 和 WKWebView 环境中的 macOS 构建无法设置自定义应用图标，总是使用默认图标。

## 选项 {#options}

选项在打包器界面中分组，并与编辑器的运行时设置对应，所以构建结果可以与你测试时一致。引擎的默认值位于 `src/packager/packager.js` 中的 `DEFAULT_OPTIONS`。

### 与编辑器共享

| 选项键 | 作用 |
| --- | --- |
| `turbo` | Turbo 模式：循环不让出重绘 |
| `framerate` | 目标帧率，默认 `30` |
| `interpolation` | 帧插值 |
| `highQualityPen` | 更高画笔分辨率，更少坐标取整 |
| `maxClones` | 克隆数量上限，默认 `300` |
| `fencing` | 让角色保持在舞台内 |
| `miscLimits` | 音效和画笔粗细的限制 |
| `stageWidth`, `stageHeight` | 舞台尺寸，默认 `480` x `360` |
| `compiler.enabled` | 使用 JavaScript 编译器 |
| `compiler.warpTimer` | 卡住循环的 warp 计时器 |
| `cloudVariables.mode`, `cloudVariables.cloudHost` | 云变量传输方式和服务器 |

### 打包器独有

| 选项键 | 作用 |
| --- | --- |
| `target` | 输出环境 |
| `resizeMode` | `preserve-ratio`、`stretch` 或 `dynamic-resize`（[详情](/packager/dynamic-stage-resize)） |
| `autoplay` | 立即开始，而不是等待点击 |
| `loadingScreen.progressBar`, `.text`, `.image`, `.imageMode` | 自定义加载屏幕 |
| `controls.greenFlag`, `.stopAll`, `.fullscreen`, `.pause` | 屏幕上的控件，每个是 `{enabled}` |
| `appearance.background`, `.foreground`, `.accent` | 播放器配色 |
| `app.icon`, `app.packageName`, `app.version`, `app.windowTitle` | 桌面目标的应用元数据 |
| `app.windowMode`, `app.escapeBehavior`, `app.windowControls` | 初始窗口行为 |
| `cloudVariables.specialCloudBehaviors` | 保留的云变量名称（[详情](/packager/special-cloud-behaviors)） |
| `cloudVariables.unsafeCloudBehaviors` | 增加 `eval` 和其他不安全行为 |
| `obfuscateJS`, `precompileScripts`, `removeProjectData`, `antiTamper` | 代码保护；界面把它们归为 关 / 低 / 中 / 高 |
| `encryptProjectData` | 对嵌入的项目数据做 XOR 加密 |
| `extensions`, `bakeExtensions` | 自定义扩展 URL 以及是否嵌入它们 |
| `chunks.gamepad`, `chunks.pointerlock` | 播放器额外的浏览器功能 |
| `cursor.type`, `cursor.custom`, `cursor.center` | 光标处理 |
| `projectId` | 用于云同步和本地云存储的 ID |
| `username` | 侦测积木返回的用户名；`#` 会变成随机数字 |
| `closeWhenStopped` | 所有脚本停止时关闭窗口 |
| `stripElectron` | 从 Electron 构建中删除未使用的文件 |
| `maxTextureDimension` | 提高矢量造型的最大分辨率 |

保护是分层且部分的。打包器自己的帮助文本说得很明确：混淆只是让逻辑不被随手读到，加密之所以能挡住随意查看，是因为密钥存放在同一个文件里。高强度保护会从输出中移除积木逻辑，但需要编译器和一个 `.sb3` 输入。

## Node.js API

包发布为 `@bilup/packager`，仍是 beta。请固定确切版本：

```bash
npm install --save-exact @bilup/packager
```

该模块仅用于 Node，不是为浏览器构建的。加载一次项目，然后为每次构建创建一个打包器。一个 `Packager` 实例只能使用一次。

```js
const fs = require('fs');
const Packager = require('@bilup/packager');

// Load the project. Accepts Buffer, Uint8Array, or ArrayBuffer.
const projectData = fs.readFileSync('project.sb3');
const loadedProject = await Packager.loadProject(projectData, (type, a, b) => {
    // type is a stage name such as "assets" or "compress"
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;

// Change only the options you need; never replace the whole object.
packager.options.target = 'electron-win64';
packager.options.app.icon = new Packager.Image('image/png', fs.readFileSync('icon.png'));
packager.options.app.packageName = 'my-project';

const result = await packager.package();
// result.filename: suggested file name, not sanitised
// result.type:     "text/html" or "application/zip"
// result.data:     Uint8Array
fs.writeFileSync(result.filename, result.data);
```

zip 创建和大型下载的进度通过一个形似 `addEventListener` 的小垫片上报，而不是真正的 `EventTarget`：

```js
packager.addEventListener('zip-progress', ({detail}) => console.log(detail.progress));
packager.addEventListener('large-asset-fetch', ({detail}) => console.log(detail.asset));
```

`packager.abort()` 停止一次构建。`Packager.usesUnsafeOptions(options)` 告诉你当前选项是否会触发不安全警告。由于 API 处于 beta，升级前请阅读变更日志；该模块大约每月随 Bilup Desktop 一起发布。

## 另请参阅

- [编辑器集成](/packager/editor-integration)
- [嵌入](/packager/embedding)
- [离线](/packager/offline)
- [商业使用](/packager/commercial-use)
- [打包项目](/editor/packaging)
