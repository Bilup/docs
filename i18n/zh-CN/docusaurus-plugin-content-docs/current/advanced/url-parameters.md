---
title: URL 参数
sidebar_position: 3
---

# URL 参数

Bilup 在页面加载时从查询字符串读取选项。参数可以开启某个功能或设置某个值，这让链接可复现，也让嵌入能携带正确的选项。

语法是标准的：`?` 开始查询，`name=value` 对用 `&` 连接，开关没有值。

```
https://com.bilup.org/123456789?turbo&fps=60&username=alice
```

除特别说明外，这些参数在 `/editor.html` 的编辑器、播放器和嵌入播放器里都有效。它们在启动时应用一次；之后修改设置可能重写 URL，所以从地址栏复制的链接反映当前状态。

## 加载项目

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| 项目 ID（路径） | 按数字 ID 加载项目。 | `https://com.bilup.org/123456789` |
| `project_url` | 从直链加载 `.sb3` 或 `project.json`。主机必须允许 [CORS](/advanced/cors)；省略协议时按 `https://` 处理。 | `?project_url=https://example.com/project.sb3` |
| `clone` | 在打开项目之前从 git 仓库克隆它。 | `?clone=https://git.bilup.org/user/repo.git` |
| `token` | 按 ID 加载时提供 Scratch 项目令牌，而不是向元数据服务索取。 | `?token=abc123` |

`project_url` 和项目 ID 是二选一的关系。当同时有 `project_url` 和 `platform_project` 时，嵌入把它们当作一个项目：ID 给它命名，URL 提供数据。

## 运行时

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `fps` | 设置[帧率](/advanced/custom-fps)。接受 `0` 或正数；负数会弹出警告并被拒绝。 | `?fps=60` |
| `60fps` | 用于 60 FPS 的旧开关。存在 `fps` 时被忽略。Bilup 自己更新 URL 时会移除它。 | `?60fps` |
| `turbo` | 开启涡轮模式。 | `?turbo` |
| `interpolate` | 开启[插值](/advanced/interpolation)。 | `?interpolate` |
| `hqpen` | 开启[高质量画笔](/advanced/high-quality-pen)。 | `?hqpen` |
| `nocompile` | [禁用编译器](/advanced/disable-compiler)。 | `?nocompile` |
| `stuck` | 开启[防卡死计时器](/advanced/warp-timer)。`warp_timer` 可作为别名接受。 | `?stuck` |
| `clones` | 设置克隆数量上限。必须是 0 或更大的数字；其他值会弹出警告并被忽略。 | `?clones=1000` |
| `offscreen` | [移除围栏](/advanced/remove-fencing)，让角色可以离开舞台。 | `?offscreen` |
| `limitless` | [移除杂项限制](/advanced/remove-limits)。 | `?limitless` |

`fps=0` 跟随显示器的刷新率：运行时每一动画帧推进一步，标签页隐藏时推进和绘制都会停止。设置会拒绝 0，所以 URL 是设置它的唯一方式。

## 显示

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `size` | 以 `WIDTHxHEIGHT` 设置[自定义舞台尺寸](/advanced/custom-stage-size)。只在启动时读取一次。 | `?size=640x360` |
| `scale` | 在全屏时把舞台宽度限制为舞台自身宽度的 `scale` 倍。`scale=1` 保持原始尺寸。 | `?scale=1` |
| `fullscreen-background` | 设置全屏时舞台背后的颜色。值是 CSS，所以要把 `#` 转义为 `%23`。 | `?fullscreen-background=%23111` |
| `startFullscreen` | 进入一次全屏，然后把自己从 URL 里移除，这样之后刷新不会再次强制全屏。 | `?startFullscreen` |

`size` 在每一边都被钳制在 1 到 4096 像素之间。设置字段标的是 0–1024，但它们使用同一个 4096 上限，所以两条路径接受相同的范围。

## 账号与云变量 {#accounts-and-cloud}

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `username` | 设置 `username` 积木和[云变量](/advanced/cloud-variables)使用的名称。它不会写入本地存储。 | `?username=alice` |
| `cloud_host` | 把云变量指向另一个 WebSocket 服务器。当你修改**云变量服务器（Cloud Variable Server）**时，编辑器会写入该参数。 | `?cloud_host=wss://clouddata.turbowarp.org` |

默认云主机是 `wss://clouddata.turbowarp.org`。云变量只在项目有 ID 时才连接，所以从本地文件打开的项目即使设了用户名和主机也不会同步。

## 协作

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `room` | 在存在用户名后加入一个[实时协作](/editor/collaboration)房间。读取之后，Bilup 会把 `room` 和 `username` 从 URL 中移除。 | `?room=ABCD12` |

## 扩展 {#extension}

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `extension` | 从 URL 加载扩展。重复该参数可加载多个。除非已经受信任，否则每一个都会走通常的扩展安全提示。 | `?extension=https://example.com/a.js` |

```
https://com.bilup.org/?extension=https://example.com/a.js&extension=https://example.com/b.js
```

## 仅嵌入参数

这些只由[嵌入播放器](/advanced/embedding)读取。

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `autoplay` | 项目加载后启动并按下绿旗。 | `?autoplay` |
| `addons` | 在嵌入内启动插件系统。它是开关，不是列表。 | `?addons` |
| `settings-button` | 在嵌入的舞台标题栏添加**打开设置（Open settings）**按钮。 | `?settings-button` |

声音仍然不能在观看者与页面交互之前开始，所以 `autoplay` 会启动脚本，但不会绕过浏览器的音频策略。

## 另请参阅

- [嵌入](/advanced/embedding)
- [云变量](/advanced/cloud-variables)
- [CORS](/advanced/cors)
- [编辑器设置](/editor/settings)
