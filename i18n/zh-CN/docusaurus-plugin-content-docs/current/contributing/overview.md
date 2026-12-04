---
title: 贡献概览
sidebar_position: 1
---

# 为 Bilup 做贡献

Bilup 是构建在 TurboWarp 之上的 Scratch 修改版，而 TurboWarp 本身构建在 Scratch 之上。你读到的大部分代码是普通的 Scratch 和 TurboWarp 代码，Bilup 特有的部分位于它们之上。如果你以前为 Scratch 或 TurboWarp 做过贡献，你已经掌握了大部分所需知识。

本节面向在 Bilup 本身上工作的人：修复编辑器中的 bug、修改 VM、编写插件，或运行一次构建。如果你只想为自己的项目编写自定义扩展，请改读[构建扩展](/building-extensions/introduction)，那不需要检出编辑器。

## 仓库

Bilup 不是一个仓库，而是一组并排检出的代码副本：

| 仓库 | 技术栈 | 构建工具 | 职责 |
| --- | --- | --- | --- |
| `scratch-gui` | JavaScript, React, Redux | pnpm, webpack | 编辑器、插件、主题、社区 SPA |
| `scratch-vm` | JavaScript | npm, webpack, tap | 运行时、积木、编译器 |
| `scratch-render` | JavaScript, WebGL | npm | 舞台渲染器 |
| `scratch-paint` | JavaScript, React | npm | 造型编辑器 |
| `scratch-blocks` | JavaScript, Blockly 分叉 | npm, Closure | 积木工作区 |
| `desktop` | Electron | npm（见其 README） | 桌面应用 |
| `packager` | JavaScript | npm | 独立项目打包器 |
| `extensions` | JavaScript | npm | 扩展库 |
| `api` | Go | Go 工具链 | 社区后端 |
| `accounts-api` | Go | Go 工具链 | Bilup Accounts 后端 |
| `docs` | Markdown, Docusaurus | npm | 本站点 |

每个仓库都有自己的 `README.md`、脚本和发布流程。[项目结构](/contributing/project-structure)页面说明每个仓库负责什么。

## 开始之前

- 你需要 [Git](https://git-scm.com/) 和较新的 [Node.js](https://nodejs.org/)。编辑器和文档的 CI 使用 Node 20；桌面仓库的 README 要求 Node 18 或更高。
- `scratch-gui` 使用 pnpm。它的 `pnpm-lock.yaml` 是版本 9，而 CI 安装的是 pnpm 10。`scratch-vm` 和 `docs` 提供 `package-lock.json`，使用 npm。
- 桌面仓库没有 lockfile。它的 README 使用 npm，而它的 CI 安装 Yarn。本地开发请按 README 来。
- 构建编辑器需要几 GB 的磁盘和内存，首次构建会下载库资源。

## 目录布局的约定

没有 `pnpm-workspace.yaml`。编辑器不要求同时检出同级的其他仓库：`scratch-gui/package.json` 从 GitHub 分支解析 `scratch-vm`、`scratch-render`、`scratch-blocks` 和 `scratch-paint`。这对界面开发已经够用。

当你还需要修改这些包之一时，把它克隆到 `scratch-gui` 旁边并链接。[构建与运行](/contributing/building-running)页面介绍各包的安装、链接、开发服务器和构建。

## 如何阅读本节

1. [项目结构](/contributing/project-structure)说明仓库布局和编辑器的源码目录。
2. [构建与运行](/contributing/building-running)是实际操作：安装、链接、运行、构建。
3. [测试](/contributing/testing)覆盖 scratch-gui 和 scratch-vm 中真实存在的测试脚本。
4. [贡献指南](/contributing/guidelines)覆盖样式检查、提交、拉取请求和文档改动。
5. [部署](/contributing/deploying)说明编辑器和本站点如何构建与发布。

如果你想在修改之前理解编辑器，[内部](/internals/overview)一节是本节的对读材料。

## 仅内部使用的服务

`api` 和 `accounts-api` 是 Go 服务，有自己的安装步骤、环境变量和部署流程。不要对它们使用 JavaScript 的构建步骤。请阅读：

- [github.com/Bilup/api](https://github.com/Bilup/api)，这是社区 API（扁平 JSON 存储、Cloudflare R2 blob，以及位于 `git.bilup.org` 的 Gitea）。
- [github.com/Bilup/accounts-api](https://github.com/Bilup/accounts-api)，这是 Bilup Accounts（资料、令牌、权限、奖励）。

开发编辑器不需要运行这两个服务。只有在你处理社区站点或账户功能时它们才相关。

## 另请参阅

- [内部概览](/internals/overview)
- [构建扩展](/building-extensions/introduction)
- [测试](/contributing/testing)
