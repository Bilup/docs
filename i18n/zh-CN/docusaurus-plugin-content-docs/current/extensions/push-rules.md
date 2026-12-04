---
title: 提交扩展
hide_table_of_contents: true
---

# 提交扩展

[extensions.bilup.org](https://extensions.bilup.org/) 是一个经过筛选的非沙箱扩展画廊，维护在 [Bilup/extensions](https://github.com/Bilup/extensions) 仓库中。本页是提交要求的摘要。仓库里的 `CONTRIBUTING.md` 才是权威；如果两者不一致，以仓库为准。

刚接触扩展？先从[自定义扩展简介](/building-extensions/introduction)和[非沙箱扩展](/building-extensions/unsandboxed)开始。画廊扩展以非沙箱方式运行，所以那一页上的规则都适用。

## 文件放在哪里

源码放在 `extensions/`。把新作品放进你自己的文件夹：`extensions/<your-name>/<extension>.js`。文件夹只是用于组织，别人仍可能编辑这个文件。`npm start` 会在 `http://localhost:8000/<your-name>/<extension>.js` 提供它，而 8000 端口被信任可用于非沙箱加载，所以你测试的就是真实路径。

## 文件头

每个扩展在任何代码之前都以行注释开头：

```js
// Name: ExtensionName
// ID: extensionid
// Description: ExtensionDescription
// By: YourName <https://scratch.mit.edu/users/yourname>
// Original: TheOriginalAuthor <https://scratch.mit.edu/users/author>
// License: MPL-2.0
```

块注释（`/* */`）不会被解析。字段如下：

| 字段 | 必需 | 规则 |
| --- | --- | --- |
| `Name` | 是 | 显示在画廊和扩展库中；接近 `getInfo()` 返回的 `name` |
| `ID` | 是 | 小写，并且与 `getInfo()` 返回的 `id` 完全一致 |
| `Description` | 是 | 显示在画廊和扩展库中；以 `.`、`!` 或 `?` 结尾 |
| `By` | 否 | 署名你自己；可以重复 |
| `Original` | 否 | 署名你的作品所基于的那位作者；可以重复 |
| `License` | 是 | 有效的 SPDX 标识符，区分大小写 |

`By` 和 `Original` 使用 `Name` 或 `Name <link>`，链接必须指向 Scratch 个人主页；校验会拒绝其他主机。

## 封面图

在扩展相同的路径放一张图片，用图片扩展名：`extensions/<name>/<extension>.js` 对应 `images/<name>/<extension>.svg`。所以放在顶层的扩展使用 `images/<name>.svg`。

- 优先 **SVG**；也接受 **PNG** 和 **JPG**。使用 600×300。
- 宽高比必须正好是 2:1，否则校验失败。
- 避免使用文字；它无法被翻译。
- 在 `images/README.md` 里记录每张图的署名来源；图片以 GPL-3.0 授权。

## 注册它

把扩展的路径加到 `extensions/extensions.json`，不要带 `extensions/` 前缀，也不要带 `.js`。列表顺序就是画廊顺序，所以把相关的扩展放在一起。文件里允许写注释。

## 翻译

有两个文件存放翻译，都以 `<extensionID>@<translationsID>` 为键：

- `translations/extension-metadata.json` —— 名称和描述。
- `translations/extension-runtime.json` —— 积木文字、菜单和其他运行时字符串。

画廊要求中文（`zh-cn`、`zh-tw`）和英文。英文是代码中的 `default`，所以这些 JSON 文件承载中文字符串。

把每个可翻译的字符串包起来：

```js
Scratch.translate({default: 'move [STEPS] steps', id: 'block.move'});
```

把裸的 `translationsID` 用作 `id`；**不要**包含 `extensionID@` 前缀，因为构建时会加上。按用途给 ID 分组（`block.move`、`menu.units`），并在译者需要上下文时加上 `description`。

## 许可

一切都必须开源并与 GPLv3 兼容，因为扩展会随 Bilup Desktop 一起分发。

- **新扩展推荐 MPL-2.0**；MIT 是历史上的默认选项。把 SPDX 标识符写进文件头。
- 不允许：4.0 之前的 Creative Commons BY-SA、NoDerivs，以及 NonCommercial 或“仅个人使用”类许可。
- 示例是 CC-BY-4.0；网站、开发服务器和图片是 GPL-3.0。

## 检查与审核

```bash
npm run validate
npm run lint
npm run format
```

校验会强制检查文件头、描述标点、SPDX 许可、只允许 Scratch 作者链接，以及 2:1 的图片比例。Lint 会抓常见的 JavaScript 错误，包括绕过 `Scratch.fetch()` 的请求。两个都必须通过；Prettier 只需运行一次。

检查通过且有一位审核者批准后，拉取请求就会被合并。审核者会确认扩展遵循规范、积木设计良好、每个都被测试过，以及代码是除你之外的人也能维护的。

## 会被拒绝的东西

强烈不建议：重复已有功能的扩展、非常小众的扩展、主要目的是变现的扩展，以及玩笑扩展。不允许通过 `eval()` 或 `new Function()` 运行项目提供的代码。扩展会被无限期维护，所以一个坏掉的发布就会破坏真实项目；在重命名任何东西之前，先读[维护兼容性](/building-extensions/compatibility)。

## AI 政策

- 任何情况下都不接受 AI 生成的图片。
- 说明你用了哪些工具，用了多少。
- 不要提交完全由 AI 生成的代码；必须有一个人类理解并测试每一处改动。
- 审核者是志愿者，可能在决定是否审核时考虑 AI 使用情况。

## 提交

1. **对 [Bilup/extensions](https://github.com/Bilup/extensions) 开一个拉取请求**。这是正常路径：检查自动运行，审核是公开的。
2. **在 [www.bilup.org](https://www.bilup.org/) 链接的 QQ 群里询问**，并 @ 维护者（`@maintainers`）。git 不方便时用这个。
3. **发邮件到 support@bilup.org。** 这可行，但不推荐：没有自动检查，没有公开审核，而且是最慢的途径。

无论你用哪条路径，发布之后都要保持扩展 ID 和积木 opcode 稳定。
