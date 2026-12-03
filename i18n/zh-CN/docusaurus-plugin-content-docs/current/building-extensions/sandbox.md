---
title: 沙箱是什么
sidebar_position: 5
---

# 沙箱是什么

自定义扩展分两种：**沙箱**和**非沙箱**。到目前为止我们用的都是沙箱。本页解释这意味着什么，以及为什么你通常会更想要另一种。

## 沙箱

在 Bilup 里，沙箱是一个 `<iframe>`。沙箱扩展运行在一个跨源 iframe 中，它够不到编辑器和 VM 所在的主页面。它被隔离在自己的世界里。

这个 iframe 是用 `sandbox="allow-scripts"` 创建的，并从 `blob:` URL 加载，所以它的源是不透明的，和 `com.bilup.org` 不同。它还带着一份权限策略，拒绝摄像头、麦克风、定位、MIDI、USB、屏幕捕获、全屏，以及 `tw-iframe-extension-worker.js` 里列出的其他设备特性。

这种隔离意味着沙箱扩展：

- 无法访问 Bilup 内部（VM、运行时、渲染器）
- 无法读取任何没通过参数传给它的项目内容，包括变量
- 无法直接和角色交互
- 无法使用摄像头、麦克风或定位，因为 iframe 不被允许请求它们

它仍然可以：

- 调用大多数公开的 Web API，受 [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 约束
- 使用很多不需要页面访问权限的浏览器 API，比如 [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)
- 通过网络发起请求：`Scratch.fetch` 和普通的 `fetch` 都能用，因为沙箱扩展默认就被信任可以用网络

其他一些 Scratch 改版把扩展沙箱放在 `Worker` 里。Bilup 用的是 iframe，因为它是跨源的（更安全），而且能暴露更多 Web API。

## 最大的限制

沙箱积木每运行一次，脚本至少会暂停一帧，不管这个积木多简单。“运行时不刷新屏幕”和加速模式都改变不了这一点；这个等待无法避免，因为每次调用都得跨过 iframe 的边界。

这种每个积木一帧的开销，让沙箱扩展在循环里跑的场合几乎没什么用，这也正是非沙箱扩展存在的原因。

## 非沙箱扩展

非沙箱扩展不在 iframe 里运行。它作为 `<script>` 标签加载，和 Bilup 本身运行在同一个页面里。所以它：

- **可以**访问 Bilup 内部
- **可以**读取项目的任何内容，包括变量
- **可以**直接和任何角色交互

而且关键在于，运行它的积木是瞬时的。没有强制的单帧延迟。

代价是信任和责任：因为非沙箱代码能做页面能做的任何事，Bilup 只在特定条件下才以非沙箱方式运行它，而你也要接受一些额外规则。这是[下一页](/building-extensions/unsandboxed)的主题。

## 练习

1. 用一个什么都不做的 `COMMAND` 积木加载一个沙箱扩展（就像你一直以来那样）。在一个空项目里，把它放进 `repeat (10)` 里，再套四层。注意即便这些积木什么都不做，循环也要花超过一秒。
2. 把这些积木换成 `set my variable to 0`。循环现在瞬间就跑完了。非沙箱扩展的积木就是这么表现的。
3. 在沙箱扩展里写 `console.log(window.origin)`。把它和主页面控制台里输入的 `window.origin` 比较一下。它们不一样，因为沙箱是另一个源。

## 下一步

对大多数用途来说非沙箱扩展明显更好，所以[我们来写一个](/building-extensions/unsandboxed)。
