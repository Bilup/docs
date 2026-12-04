---
title: 为扩展库编写扩展
sidebar_position: 1
---

# 为扩展库编写扩展

本系列从空文件开始，一路做到向 [Bilup 扩展库](https://extensions.bilup.org/) 提交拉取请求。每一页只加一块内容，并以一个能在编辑器里试的点结束，所以请按顺序阅读。

这个扩展叫 **时间工具**（Time Kit）。它加三个积木：报告日期和时间，以及回答几个关于时间段的问题。它很小，但用到的部件和扩展库里的大扩展一样：文件头、带菜单的积木、翻译、封面图，以及仓库的自动检查。

扩展库是经过筛选的，所以发布本身就是工作的一部分。[提交扩展](/extensions/push-rules)汇总了规则，仓库里的 `CONTRIBUTING.md` 才是权威；两者不一致时，以仓库为准。

## 开始之前

- **JavaScript。** 你应该熟悉函数、类、对象和数组，并且分得清 `"1"`（字符串）和 `1`（数字）。本系列不教这门语言。
- **Node.js 20 或更新版本，以及 git。** 扩展库仓库的开发服务器跑在 Node.js 上，提交走的是 git 拉取请求。
- **编辑器和控制台。** 打开[编辑器](https://com.bilup.org/editor)，学会打开开发者控制台；扩展的大多数问题只会在那里显示。
- **一个 Scratch 个人主页**，如果你希望文件头里的名字能链到某个地方。文件头里的链接必须指向 `scratch.mit.edu`。

## 你会做出什么

到最后一页，你会在 [Bilup/extensions](https://github.com/Bilup/extensions) 仓库的一份副本里得到这些文件：

| 文件 | 用途 |
| --- | --- |
| `extensions/<your-name>/timekit.js` | 扩展本体 |
| `images/<your-name>/timekit.svg` | 扩展库用的封面图 |
| `extensions/extensions.json` | 注册这个扩展的一行 |
| `translations/extension-metadata.json` | 扩展库页面上显示的中文名称和描述 |
| `translations/extension-runtime.json` | 积木和菜单的中文文本 |
| `docs/<your-name>/timekit.md` | 扩展库网站上的帮助页，可选 |

## 系列目录

| 页面 | 内容 |
| --- | --- |
| [搭建开发服务器](/extensions/writing-extensions/set-up) | 克隆仓库、运行服务器、把扩展加载进编辑器 |
| [扩展文件](/extensions/writing-extensions/first-blocks) | 文件头、包装函数、`getInfo()` 和第一个积木 |
| [参数与菜单](/extensions/writing-extensions/inputs-and-menus) | 输入、下拉菜单，以及积木实际收到的值 |
| [翻译](/extensions/writing-extensions/translations) | `Scratch.translate()` 和扩展库读取的翻译文件 |
| [封面图](/extensions/writing-extensions/cover-image) | 尺寸、格式和署名规则 |
| [注册与检查](/extensions/writing-extensions/checks) | `extensions.json`、校验、Lint 和格式化 |
| [发起拉取请求](/extensions/writing-extensions/publishing) | 审核、合并，以及之后会发生什么 |

## 先知道一件事

扩展库里的扩展以**非沙箱**方式运行：代码和编辑器共用一个页面，而不是跑在隔离的框架里。正是这一点让积木能全速运行，也正是审核严格的原因。你的积木不能抛错，必须返回合法的值，而且绝不能卡在循环里。[非沙箱扩展](/building-extensions/unsandboxed)完整讲了这些责任。

如果你只是想在项目里用自己写的积木，那完全不必发布任何东西。[分享你的扩展](/building-extensions/share)介绍了其他做法，包括[打包器](/packager/overview)。

## 下一步

从[搭建开发服务器](/extensions/writing-extensions/set-up)开始。
