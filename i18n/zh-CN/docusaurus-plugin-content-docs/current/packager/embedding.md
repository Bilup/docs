---
title: 嵌入
sidebar_position: 2
slug: /packager/embedding
---

# 嵌入打包后的项目

:::info
本页介绍嵌入 [Bilup 打包器](/packager/overview) 的输出。如果要在不打包的情况下嵌入一个已共享的项目，请改看[嵌入](/advanced/embedding)。
:::

打包后的 HTML 构建是一个自包含文件。把它托管在任何能提供文件的地方，然后放进 `<iframe>`：

```html
<iframe
  src="project.html"
  width="480"
  height="360"
  frameborder="0"
  scrolling="no"
  allow="autoplay; fullscreen; gamepad"
  allowfullscreen
></iframe>
```

`src` 取决于你选择的环境：

- `html`：生成的单个 `.html` 文件。
- `zip`：zip 内的 `index.html`，与它的资源一起上传。打包器自己的帮助文本建议 zip 只用于发布到网站；用于聊天或邮件时，请使用纯 HTML。
- `zip-one-asset`：同样的 `index.html`，项目被打包进一个 blob。

## 尺寸

打包后的播放器会缩放舞台以适配 iframe，同时保持项目的宽高比（`resizeMode: 'preserve-ratio'`）。如果 iframe 太小，舞台会缩小；如果 iframe 的宽高比不同，你会在背景色中看到留黑边。

如果你启用了屏幕上的控件（`controls.greenFlag`、`controls.stopAll`、`controls.fullscreen`、`controls.pause`），控制栏会排在舞台上方，其高度会从可用区域中扣除。请把这段高度加到 iframe 上，以免舞台被缩小。控制栏是一行 2rem 的按钮。

如果希望舞台跟随 iframe 而不是缩放，请使用[动态舞台缩放](/packager/dynamic-stage-resize)，并随意设置 iframe 的尺寸。在该模式下，iframe 的尺寸就变成舞台的尺寸，包括非常小的尺寸，所以请在项目中防止尺寸退化。

## 提供与安全

- 纯 HTML 可从 `file://` 和任何 HTTP 主机运行。
- Zip 输出把资源和 `script.js` 作为独立文件加载，所以要提供整个解压后的文件夹，并保持相对路径不变。
- 打包后的项目相对于你的页面是不受沙盒限制的：它是 iframe 中的普通文档，不是沙盒化的部件。如果你不能控制该项目，请把它托管在单独的源上。
- 如果你启用了全屏控件，就需要 `allowfullscreen`。`allow="autoplay"` 可以避免 `autoplay` 开启时的意外：浏览器仍可能在用户交互前阻止声音。
- 云变量连接到配置的 `cloudVariables.cloudHost`。如果你想让构建与已发布项目共享同步命名空间，请设置 `projectId`。

因为构建产物是你自己的文件，嵌入不依赖项目在 Scratch 上是否已共享，这一点与[托管嵌入播放器](/advanced/embedding)不同。

## 不要做什么

不要在没有 `allow-scripts` 和 `allow-same-origin` 的情况下设置 `sandbox`，除非你已经测试过：播放器把数据存在 `localStorage` 中，并且需要运行脚本。不要指望 iframe 能隔离你不信任的项目：只打包你审查过的代码。

## 另请参阅

- [打包器概览](/packager/overview)
- [嵌入已共享的项目](/advanced/embedding)
- [离线](/packager/offline)
