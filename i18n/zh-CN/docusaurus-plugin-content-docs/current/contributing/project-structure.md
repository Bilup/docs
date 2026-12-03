---
title: 项目结构
sidebar_position: 2
---

# 项目结构

Bilup 是多仓库工作区。每个包都是独立的 Git 检出，作为同级目录放在同一个父目录下，这样才能链接。父目录本身不是仓库，也没有 workspace 清单。

```
bilup/
├── scratch-gui/       # editor + community site (one webpack build)
├── scratch-vm/        # runtime, blocks, compiler
├── scratch-render/    # WebGL stage renderer
├── scratch-paint/     # costume and backdrop editor
├── scratch-blocks/    # block workspace (Blockly fork)
├── extensions/        # extension gallery
├── packager/          # standalone project packager
├── desktop/           # Electron desktop app
├── desktop-extras/    # PeerJS signalling CLI for LAN collaboration
├── website/           # marketing site
├── api/               # community backend (Go)
├── accounts-api/      # Bilup Accounts backend (Go)
└── docs/              # this documentation site
```

## 各个包

- **scratch-gui** 实现界面、Redux store、插件、主题引擎和社区站点。大部分工作都在这里。一次 webpack 构建产出所有页面。
- **scratch-vm** 运行项目。它包含积木定义（`src/blocks/`）、扩展（`src/extensions/`）、运行时（`src/engine/`）和编译器（`src/compiler/`）。
- **scratch-render** 绘制舞台：角色、画笔、文字气泡和碰撞查询。变量监视器这类叠加层由 scratch-gui 绘制，不是 scratch-render。
- **scratch-blocks** 是积木面板和工作区。修改其 `core/` 目录下的内容需要用 Closure 重新编译；见[构建与运行](/contributing/building-running)。
- **scratch-paint** 是造型和背景编辑器。它有独立的 reducer，挂载为 `scratchPaint`。
- **desktop** 用 Electron 包装编辑器，增加原生文件处理，并为离线使用打包库和扩展。

声音播放来自 `scratch-audio`，它是依赖而不是这里的同级检出。`scratch-parser` 和 `@bilup/scratch-storage` 同理。

## scratch-gui 内部

```
scratch-gui/src/
├── components/    # presentation React components (foo/foo.jsx + foo.css)
├── containers/    # Redux-connected wrappers around components
├── reducers/      # Redux reducers, one file per slice
├── lib/           # service layer, HOCs, themes, persistence
├── addons/        # addon framework, settings store, window system
├── community/     # the community single-page app
├── playground/    # webpack entry points
├── css/           # global styles
├── generated/     # generated files
├── examples/      # example integrations
└── index.js       # public exports for the library build
```

- `components/` 存放 UI。每个组件通常是一个文件夹，包含一个 `.jsx` 和配套的 CSS module。
- `containers/` 把组件连接到 Redux 和 VM。见[容器模式](/internals/containers)。
- `reducers/` 是 Redux 状态。见[状态管理](/internals/state)。
- `lib/` 存放高阶组件（`lib/components/`）、主题引擎（`lib/themes/`）、项目持久化（`lib/persistence/`）、协作（`lib/collaboration/`）、git（`lib/git/`），以及 Bilup 层 `lib/community/` 和 `lib/rotur/`。
- `addons/` 是插件框架。见[插件系统](/internals/addons-system)。

## 构建入口

webpack 配置为每个页面定义一个入口。每个入口在 `build/` 中产出一个 HTML 文件：

| 入口 | 输出 | 用途 |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | 编辑器 |
| `src/playground/community.jsx` | `index.html` | 根路径的社区站点 |
| `src/playground/player.jsx` | `player.html` | 播放器 |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | 全屏播放器 |
| `src/playground/embed.jsx` | `embed.html` | 嵌入播放器 |
| `src/playground/addon-settings.jsx` | `addons.html` | iframe 中的插件设置 |

生产构建还会生成 `dist/scratch-gui.js`，这是一个由 `src/index.js` 构建的 UMD 库。该入口导出默认的 `GUI`、`AppStateHOC`、各个 reducer 和模式辅助函数，用于把编辑器嵌入另一个应用。

路由是构建约定的一部分。开发服务器把 `/` 和 `/editor` 重写到 `editor.html`，把 `/embed` 重写到 `embed.html`。生产环境里社区包处理 `/`，重定向到 `/editor.html`。`functions/` 目录存放 Cloudflare Pages Functions，用于部署站点的路由和中间件。

## 包的链接方式

开发期间引擎包可以来自 npm 风格的 GitHub 依赖，也可以来自本地检出。`scratch-gui` 指向 `github:Bilup/scratch-vm#develop-builds` 这类分支，所以全新安装不需要同级副本也能工作。

要使用本地副本，在 `scratch-gui` 中运行链接脚本：

```bash
pnpm run link
```

脚本本身运行：

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

这意味着在 pnpm 检出里 npm 也必须可用。这些包必须是同级目录，且目录名完全一致。如果后续安装重置了链接，再运行一次脚本。

## Bilup 独有的服务

有两个后端不是 Scratch 或 TurboWarp 代码：

- **api** 是社区后端：账户、项目、评论、通知、设置同步。它把数据存成扁平 JSON，用 Cloudflare R2 存放项目 blob，并用位于 `git.bilup.org` 的 Gitea 处理仓库、fork 和拉取请求。前端通过 `https://api.bilup.org/api` 调用它。
- **accounts-api** 是位于 `accounts.bilup.org` 的 Bilup Accounts，基于 Rotur：资料、头像、令牌、权限、每日奖励、装饰和礼物。社交调用发往 `https://api.accounts.bilup.org`。

开发编辑器不需要运行其中任何一个。它们在你处理社区站点或账户功能时才相关。各自的 README 说明安装步骤。

## 另请参阅

- [构建与运行](/contributing/building-running)
- [内部概览](/internals/overview)
- [部署](/contributing/deploying)
