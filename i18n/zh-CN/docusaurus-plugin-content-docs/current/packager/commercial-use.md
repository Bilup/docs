---
title: 商业使用
sidebar_position: 3
slug: /packager/commercial-use
---

# 我可以出售用打包器制作的项目吗？

:::note
本页是相关许可的摘要，不是法律意见。如果涉及金钱或合同，请咨询律师。
:::

简短回答：你可以出售你拥有权利的项目构建产物。你不能做的是出售 Scratch 的商标或他人的资源，仿佛它们是你自己的。

## 你的项目

你制作的项目，包括它的脚本、造型、声音和美术，都属于你。打包它不会把所有权转移给 Bilup，打包器也不会给你的内容添加许可。构建产物如何分发由你决定。

如果项目包含他人的作品，你需要他们的许可。Scratch 网站上共享的大多数项目都在 [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) 下发布，它允许转售，但要求署名，并带有相同方式共享的条件。有些创作者会添加自己的条款或授予额外许可；请查看项目的说明。

## 构建产物中的代码

一个包包含 Bilup 运行时脚手架以及 Scratch 的一部分。相关许可（如生成文件的版权头中所载）：

| 组件 | 许可 |
| --- | --- |
| `@bilup/packager` 及其运行时脚手架 | Mozilla Public License 2.0 (MPL-2.0) |
| Scratch 引擎代码 | BSD 3-Clause |
| Electron（桌面目标） | MIT |

BSD 和 MIT 是宽松许可：你可以使用、修改和再分发这些代码，包括用于商业产品，只要保留版权声明。MPL-2.0 是文件级 copyleft：如果你修改了 MPL 许可的源文件本身，你必须以 MPL-2.0 提供那些修改后的文件。仅打包项目不会修改它们，你自己的项目文件也不受 MPL-2.0 约束。

Bilup 对编辑器和运行时的自身修改以 GPL-3.0 发布，如项目仓库中所述。那约束的是分发编辑器本身，而不是你在其中创作的项目数据。

## Scratch 商标与资源

Scratch 名称、Scratch 标志、Scratch 猫、Gobo、Pico 及其他角色是 Scratch Team 的商标。Scratch 项目的内容许可明确排除商标，所以打包后的构建不应暗示它由 Scratch Team 制作或背书。

如果你使用 Scratch 素材库中的角色、声音或背景，请把它们当作 Scratch 的材料，而不是你的。不要把它们当作原创作品呈现，也不要围绕它们构建品牌。关于 Scratch 自己的措辞，见 [Scratch FAQ](https://scratch.mit.edu/faq) 中对「我是否可以使用／改编 Scratch 支持材料……」和「我可以出售我的 Scratch 项目吗？」的回答。

## 扩展

扩展是独立的软件，有自己的许可。如果你打包的项目从 URL 加载自定义扩展，该扩展的许可适用于它：打包器不会为它重新许可。[Bilup 扩展库](https://extensions.bilup.org/) 中的扩展带有 `License` 头；出售前请检查。

用自定义扩展打包也会改变信任模型：打包器以非沙盒方式运行自定义扩展，所以构建产物可以做到该扩展在玩家电脑上能做到的任何事。

## 实用清单

- 你拥有或已获得项目中每个造型、声音、脚本和扩展的许可。
- 构建产物没有把 Scratch 品牌当作自己的品牌使用。
- 必要的版权声明完整；不要删除生成 HTML 或 `script.js` 中的头部。
- 你保留了所用确切选项的副本，以便之后重建同样的产物。

## 另请参阅

- [打包器概览](/packager/overview)
- [离线](/packager/offline)
- [许可与商业使用](/editor/packaging#licensing-and-commercial-use)
