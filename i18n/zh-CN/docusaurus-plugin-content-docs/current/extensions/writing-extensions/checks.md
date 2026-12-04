---
title: 注册与检查
sidebar_position: 7
---

# 注册与检查

扩展能在编辑器里跑，有封面图，也知道中文了。在进入审核之前，它还要在仓库里注册，并通过拉取请求上会跑的同一套检查。

## 注册扩展

把它的路径加到 `extensions/extensions.json`，不要带 `extensions/` 前缀，也不要带 `.js`：

```json
[
  // This file supports comments
  "your-name/timekit"
]
```

这个列表同时决定扩展库里的顺序，所以把你的扩展放在相关扩展旁边，而不是一长串列表的末尾。文件里已经有别的条目；添加你的那一行，不要替换整个文件。

注册做两件事：把扩展放到扩展库网站上，并开启下面说的文件头校验。没注册的扩展仍然由开发服务器提供，这就是你之前就能测试它的原因。

## 校验

```bash
npm run validate
```

校验会读取每个已注册的扩展和每一张图片，检查：

| 检查项 | 失败时的信息 |
| --- | --- |
| 文件头存在且完整 | `Missing // ID:`、`Missing // Name:`、`Missing // Description:`、`Missing // License:` |
| 描述以 `.`、`!` 或 `?` 结尾 | `Description is missing punctuation: ...` |
| 许可是真实的 SPDX 标识符 | `... is not a valid SPDX license` |
| `By` 和 `Original` 的链接指向 Scratch | `Link for Your Name does not point to a Scratch user` |
| 图片正好是 2:1 | `Aspect ratio must be exactly 2, but found ...` |
| SVG 不含 `<text>` 元素 | `SVG must not contain <text> elements` |

这些信息会指出文件名，所以失败通常只需要改一行。校验必须通过，它不是警告。

## Lint

```bash
npm run lint
```

Lint 抓 JavaScript 错误，以及让扩展库中的扩展保持安全的一些专门规则。你最可能遇到的几条：

| 信息 | 该怎么做 |
| --- | --- |
| `All extension code must be within (function (Scratch) { ... })(Scratch);` | 把声明移进包装函数 |
| `Use Scratch.fetch() instead of fetch()` | 替换这个调用；非沙箱扩展访问网络必须请求许可 |
| `Use Scratch.fetch() instead of XMLHttpRequest` | 同上，只是针对更老的 API |
| `Use Scratch.vm instead of window.vm` | 两者都能用，但前者是受支持的写法 |
| `eval`、`new Function` 和 `javascript:` URL | 完全不允许；它们会执行不受信任的代码 |
| `x ??= y syntax is too new` / `Object.hasOwn(...) is too new` | 换成老写法 `x = x ?? y` 和 `Object.prototype.hasOwnProperty.call(...)` |
| `Async function has no 'await' expression` | 去掉 `async`；在积木里返回 Promise 和返回值的行为差别很大 |

有理由时可以用注释关掉某条规则，但评议会追问原因。改代码通常比解释例外更省事。

## 格式化

```bash
npm run format
```

它会在整个仓库上运行 Prettier，让你的文件符合统一风格。在最后一次改代码之后运行它，然后重新跑 `npm run validate` 和 `npm run lint`，因为格式化会挪动代码。只格式化自己的文件可以这样：

```bash
npx prettier --write extensions/your-name/timekit.js
```

## 可选：帮助页

如果积木需要比标签更多的说明，在 `docs/your-name/timekit.md` 加一个 markdown 页面，并把 `getInfo()` 里的 `docsURI` 指向 `https://extensions.bilup.org/your-name/timekit`。扩展库会用 [scratchblocks](https://scratchblocks.github.io/) 渲染它。大多数扩展不需要；积木本身说得清楚就跳过。

## 再测一次

检查判断不了积木的行为好不好，所以加载构建后的版本，把这份清单走一遍：

- 每个积木都返回标签承诺的东西，包括午夜和中午。
- 每个菜单里都能拖入报告积木，并且积木不会因此出错。
- 积木在 `repeat` 循环里能正常工作，也不会拖慢项目。
- 保存项目、刷新页面、重新打开，积木和选项都还在。
- 控制台没有报错。
- 编辑器语言为中文时显示中文标签，且文字没有溢出积木。

## 下一步

一切都通过了，去[发起拉取请求](/extensions/writing-extensions/publishing)。
