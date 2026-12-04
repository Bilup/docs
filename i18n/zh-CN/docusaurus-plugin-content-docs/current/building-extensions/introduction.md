---
title: 自定义扩展简介
sidebar_position: 1
---

# 自定义扩展简介

自定义扩展用 JavaScript 为 Bilup 添加新积木。本教程从最简单的扩展开始，一次讲一个概念，逐步做到功能完整的扩展。请按顺序阅读各页，完成练习后再继续；每一页都假设你已经理解了上一页。

如果你只想使用已有的积木，那这些内容你都不需要。打开编辑器，点击“添加扩展”按钮（积木区左下角两个积木旁边的加号），再挑一个内置扩展。本教程是写给想自己动手写扩展的人的。

## “扩展”可以指什么

这个词被用在几种不同的东西上：

| | 能访问 Bilup 内部 | 能通过 URL 加载 |
|:-:|:-:|:-:|
| 内置扩展（画笔、音乐等） | 是 | 否 |
| 沙箱自定义扩展 | 否 | 是 |
| 非沙箱自定义扩展 | 是 | 是 |

本页只讲**自定义**扩展（沙箱和非沙箱这两类）。内置扩展用的是同一套积木描述格式，但它们被打包进编辑器本体的构建产物里，所以开发它们走的是另一套流程，需要接触 [scratch-vm 源码](/contributing/project-structure)。[沙箱和非沙箱的区别](/building-extensions/sandbox)会在后面介绍。

来自 [extensions.bilup.org](https://extensions.bilup.org/) 的扩展库中的扩展属于非沙箱自定义扩展，所以这里讲的东西对它们同样适用。

## 兼容性

自定义扩展是 Bilup 的功能，继承自 TurboWarp 一系。用到了它们的项目无法上传到 Scratch 网站。它们在 Bilup 编辑器里正常工作，也可以用 [Bilup 打包器](/packager/overview)打包成独立应用或网页，打包器总是以非沙箱方式运行扩展。

## 前提条件

写扩展需要会 JavaScript。如果你还分不清 `"1"`（字符串）和 `1`（数字），先去学 JavaScript；否则扩展开发会非常吃力。本教程不教这门语言。

你还需要浏览器的开发者工具。通常在右键菜单里的“检查”，或者在桌面应用里按 Ctrl+Shift+I（macOS 上是 Option+Command+I）。不打开控制台写 JavaScript 很痛苦，而且你遇到的大部分问题只会在那里显示出来。

## 搭建开发环境

加载正在开发的扩展有几种方式。

### 从文件或粘贴的代码加载（最简单）

在编辑器里点“添加扩展”，滚到底部，选择“自定义扩展”。对话框可以让你直接粘贴 JavaScript，也可以选一个本地文件。这种方式在任何只有文本编辑器的机器上都能用，但你每次改动都得重新粘贴或重新选一次文件。

### 本地 HTTP 服务器（推荐）

本地 Web 服务器让 Bilup 能按 URL 拉取你的扩展，这样改完之后只要刷新页面。如果你装了 Python，那你已经有一个服务器了：

```bash
cd path/to/your/extensions
python3 -m http.server 8080
```

它会把当前文件夹发布在 `http://localhost:8080/`。在这个文件夹里放一个叫 `hello-world.js` 的文件，确认你能在浏览器里打开 [http://localhost:8080/hello-world.js](http://localhost:8080/hello-world.js)，再继续往下看。

现在先用**不是 8000** 的端口。端口 8000 很特殊：它是 Bilup 信任、允许[非沙箱](/building-extensions/unsandboxed)运行的 URL 之一，随之而来的是我们还没准备好的额外责任。先从沙箱开始。

后面我们会介绍[专门为开发做的服务器](/building-extensions/better-development-server)，但从最原始的配置起步能让每个环节都看得见。

## 下一步

我们来[写你的第一个扩展](/building-extensions/hello-world)。
