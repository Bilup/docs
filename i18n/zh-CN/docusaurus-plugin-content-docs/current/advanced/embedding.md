---
title: 嵌入
sidebar_position: 4
---

# 嵌入

嵌入是没有编辑器的播放器：一个舞台、绿旗和停止控件、一个全屏按钮，除此之外什么都没有。用 `<iframe>` 把它放到页面上。

```html
<iframe
  src="https://com.bilup.org/123456789/embed"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

把 `123456789` 换成数字形式的 Scratch 项目 ID。`/ID/embed` 路径由社区应用提供，它会把请求转发给嵌入播放器，并把 ID 放在片段里（`/embed#123456789`）。片段形式加载的是同一个项目，所以下面两个都可以：

```
https://com.bilup.org/123456789/embed
https://com.bilup.org/embed#123456789
```

对于你自己托管的文件，跳过 ID，改为给嵌入传 `project_url`：

```html
<iframe
  src="https://com.bilup.org/embed.html?project_url=https%3A%2F%2Fexample.com%2Fproject.sb3"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

主机应发送 `Access-Control-Allow-Origin` 响应头。如果直接抓取失败，Bilup 会通过自己的同源 `/api/proxy` 端点重试该文件，这让许多 `project_url` 链接在不支持 CORS 的主机上也能用。这个回退是给项目文件用的，而且可能受限流影响；支持 CORS 的主机更稳妥。见 [CORS](/advanced/cors)。

Bilup 社区站点上的项目由站点自己用 `embed.html?platform_project=<id>` 嵌入。该 URL 由社区应用生成，对第三方来说不是稳定的接口。如果你需要为社区项目提供长期的嵌入，请下载 `.sb3`，用支持 CORS 的方式托管，或者通过 [Packager](/packager/overview)运行它。

## 尺寸

舞台默认是 480x360。`482x412` 的框架按原始尺寸显示它，剩下约 50 像素的高度给控制栏，水平方向还有一点余量。用 `border: 0` 时，多出来的宽度是可选的；`480x410` 是刚好贴合。你可以用任何尺寸，因为舞台会缩放以适配框架并保持宽高比。

如果舞台尺寸不是 4:3，框架仍然可用，但黑边会变。项目加载完成后，嵌入会把真实尺寸报告给父页面：

```js
window.addEventListener('message', event => {
  if (!event.data || event.data.type !== 'mw:stage-size') return;
  console.log(event.data.width, event.data.height);
});
```

你可以用这条消息来设置 iframe 的尺寸，例如当项目使用了[自定义舞台尺寸](/advanced/custom-stage-size)时。

要让框架填满容器，把它包进一个宽高比盒子：

```html
<div style="position: relative; width: 100%; aspect-ratio: 4 / 3;">
  <iframe
    src="https://com.bilup.org/123456789/embed"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allow="autoplay; fullscreen"
    allowfullscreen
  ></iframe>
</div>
```

## 全屏

`allowfullscreen` 是必需的。没有它，播放器的全屏按钮会被浏览器阻止，因为 iframe 不能自行进入全屏。`allow="fullscreen"` 令牌在较新的权限语法里起同样的作用；两个都保留没有害处，还能覆盖旧版浏览器。

`allow="autoplay"` 让项目在观看者与页面交互之后开始播放音频。它不能覆盖浏览器"点击或轻触之前音频不能开始"的规则。

## 沙箱

沙箱是可选的。它限制被嵌入页面能做什么，社区播放器对未获得完全访问权限的项目会使用一个。它使用的令牌是：

```html
<iframe
  src="https://com.bilup.org/123456789/embed"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
  sandbox="allow-scripts allow-forms allow-pointer-lock allow-downloads allow-popups allow-popups-to-escape-sandbox"
></iframe>
```

| 令牌 | 为什么需要它 |
| --- | --- |
| `allow-scripts` | 播放器是一个 JavaScript 应用；没有它什么都不会做。 |
| `allow-pointer-lock` | 捕获鼠标指针的项目需要它。 |
| `allow-downloads` | 让项目可以提供文件下载。 |
| `allow-forms` | 让播放器能提交表单，一些提示框和扩展会用到。 |
| `allow-popups` | 让项目打开的链接能创建窗口。 |
| `allow-popups-to-escape-sandbox` | 让这些窗口保持可用，而不是继承沙箱。 |

不要给你无法控制的内容的沙箱再加上 `allow-same-origin`，如果它已经有 `allow-scripts`。这两个组合在一起会让被嵌入的页面移除自己的沙箱。嵌入还运行一个存储兼容层，所以使用本地存储的项目在沙箱内真实存储不可用时仍能工作。

带沙箱的嵌入读不到你的页面。没有沙箱的跨源 iframe 同样读不到，因为浏览器的同源策略仍然生效。没有沙箱的嵌入真正得到的是对 `com.bilup.org` 上自身来源的正常访问，包括它的存储和已登录状态，所以对你无法信任的项目请使用沙箱。

## 在运行时加载项目

嵌入在启动之后会监听 `LOAD_SB3` 消息。这对自定义加载器，或对无法通过 ID 访问的项目很有用。

```js
const frame = document.querySelector('iframe');
frame.contentWindow.postMessage({
  type: 'LOAD_SB3',
  data: 'https://example.com/project.sb3',
  title: 'Optional title'
}, 'https://com.bilup.org');
```

`data` 可以是一个 URL 字符串、一个 `ArrayBuffer`，或一个装着 `.sb3` 字节的 `Uint8Array`。URL 由嵌入去抓取，所以它必须允许 CORS。加载完成后，嵌入会回复发送方：

```js
window.addEventListener('message', event => {
  if (!event.data || event.data.type !== 'LOAD_SB3_RESPONSE') return;
  // status is 'success' or 'error'; message has the detail
  console.log(event.data.status, event.data.message);
});
```

请求可以从嵌入自己的来源、从 `http://localhost:3000`、`:8080` 和 `:8601`、从 `file://` 页面，以及从任何 HTTPS 页面发出。localhost 以外的纯 HTTP 来源会被拒绝。这个检查限制的是谁能把项目推进框架；它不能替代对你放进 URL 的其他内容做清理。

## 另请参阅

- [URL 参数](/advanced/url-parameters)
- [未共享项目](/advanced/unshared-projects)
- [Packager：嵌入](/packager/embedding)
- [CORS](/advanced/cors)
