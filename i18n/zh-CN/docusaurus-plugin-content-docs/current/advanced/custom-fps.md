---
title: 自定义 FPS
sidebar_position: 7
---

# 自定义 FPS

帧率是项目每秒推进脚本的次数。Scratch 使用 30 FPS，Bilup 开箱也是如此。更高的帧率会让每帧发生的一切发生得更频繁。

## 设置在哪里

打开**设置 → 通用 → 精选（Settings → General → Featured）**，找到**60 FPS（自定义 FPS）（60 FPS (Custom FPS)）**。关闭表示 30 FPS。开启表示 60 FPS。帮助文本里链接到**点击以使用 30 或 60 以外的帧率（Click to use a framerate other than 30 or 60）**，它会打开一个可输入任何大于零的值的提示框。

默认值是 30。当你修改它时，Bilup 会把 `fps` 写进 URL，所以重新加载同一个链接会保持该帧率。**在项目中存储设置（Store settings in project）**会把它写进项目，这样别人打开时也得到相同的帧率。

你也可以在 URL 中设置：

```
https://com.bilup.org/123456789?fps=60
https://com.bilup.org/123456789?fps=0
```

`fps=0` 会被接受，尽管设置里的提示框会拒绝零，所以 URL 是选择它的唯一方式。

## 更高的帧率会破坏什么

每帧移动固定距离的脚本在帧变短时会移动得更快。`forever { move 1 step }` 在 30 FPS 下每秒走 30 步，在 60 FPS 下每秒走 60 步。重力、按帧计数的计时器、动画速度，以及其他任何假定每秒 30 步的东西都是如此：它们跑得两倍快。

这就是为什么该设置自己的帮助文本说大多数项目在 60 下无法正常工作，并建议在你只是想要更平滑的运动时改用[插值](/advanced/interpolation)。插值让脚本速率保持 30，只在中间把绘制变平滑；提高 FPS 则两者都改变。

要让项目不依赖帧率，请测量经过的时间并据此缩放移动。Bilup 以毫秒为单位把当前步的时长暴露为 `runtime.currentStepTime`，侦测类的 `timer` 报告器测量的是真实时间。常见的写法是：

```text
set elapsed to ((timer) - (previous time))
change x by ((speed) * (elapsed))
set previous time to (timer)
```

这在任何帧率下都有效，但它是重写脚本，而不是改一个设置。

## 0 FPS

`fps=0` 表示"跟随显示"。运行时每一动画帧推进一步，`currentStepTime` 会由测得的屏幕刷新时间更新。在 60 Hz 屏幕上，大多数时候它的表现像 60 FPS；在 144 Hz 屏幕上它跑得更快。

因为推进和绘制都由 `requestAnimationFrame` 驱动，标签页隐藏时什么都不会运行。依赖计时器或依赖云变量在后台标签页持续更新的项目会暂停。30 和 60 这样的固定帧率用计时器推进，所以它们在后台继续推进，尽管浏览器会节流后台计时器。

帧率为 0 时会跳过插值。此时显示的刷新频率已经和舞台绘制的频率一样，没有东西可以插值。

## 非常高的值

超过 250 FPS 后，Bilup 不再依赖每帧一次计时器回调。单次计时器回调会补上经过时间里能容纳的所有步数，上限为 25 步，并且如果落后太多就丢弃积压。这避免了浏览器把计时器钳制到约 4 毫秒，也避免了无界的待处理步队列。

极高的帧率是给实验用的。它们消耗 CPU，让按帧计数的脚本变得极快，而且大多数浏览器本来也无法以那样的频率绘制。

## 检查真实帧率

打开**工具 → 调试器（Tools → Debugger）**，进入**性能（Performance）**标签页，查看**每秒帧数（Frames per second）**。图表显示运行时实际达到的速率，在繁重的项目里它常常低于所配置的值。在断定更高帧率是改进之前，先拿它在 30 FPS 下与同一个项目比较。

## 另请参阅

- [插值](/advanced/interpolation)
- [防卡死计时器](/advanced/warp-timer)
- [URL 参数](/advanced/url-parameters)
- [编辑器设置](/editor/settings)
