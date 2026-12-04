---
title: 构建与运行
sidebar_position: 3
---

# 构建与运行

本页带你走一遍本地 Bilup 构建。示例使用 scratch-gui，因为大部分开发都在那里进行。VM、桌面应用和文档站点各有自己的步骤，放在最后。

## 前置条件

- [Git](https://git-scm.com/)。
- [Node.js](https://nodejs.org/) 20。编辑器 CI 使用 Node 20。
- [pnpm](https://pnpm.io/) 10，用于 scratch-gui。仓库提供 `pnpm-lock.yaml`（lockfile 版本 9），CI 安装 pnpm 10。
- 磁盘空间。编辑器构建及其依赖占几 GB。

首次生产构建会运行 `scripts/prepublish.mjs`，它会下载库资源。请给它网络访问。

## 克隆编辑器

```bash
mkdir bilup
cd bilup
git clone https://github.com/Bilup/scratch-gui
cd scratch-gui
```

这对界面开发已经够用。`scratch-gui/package.json` 从 `develop-builds` 这类 GitHub 分支解析 `scratch-vm`、`scratch-render`、`scratch-blocks` 和 `scratch-paint`。

如果你还需要修改某个引擎包，用完全相同的目录名把它克隆为同级副本：

```bash
cd ..
git clone https://github.com/Bilup/scratch-vm
git clone https://github.com/Bilup/scratch-blocks
git clone https://github.com/Bilup/scratch-render
git clone https://github.com/Bilup/scratch-paint
```

## 安装与链接

在 `scratch-gui` 中：

```bash
pnpm install
pnpm run link
```

`link` 是可选的。它用你本地的同级副本替换下载的副本。脚本是：

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

由于脚本会调用 npm，即使安装使用 pnpm，npm 也必须在你的 `PATH` 上。如果安装时 GitHub 依赖失败并报 `Permission denied (publickey)`，请像 CI 那样配置 git 对这些地址使用 HTTPS：

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

有一个 `reinstall` 脚本，但它是为 npm 写的：它删除 `node_modules` 和 `package-lock.json`，然后运行 `npm i` 和 `npm run link`。在 pnpm 检出的目录里，请自己删除 `node_modules`，再运行一次 `pnpm install`。

## 运行开发服务器

```bash
pnpm start
```

除非设置了 `PORT`，否则它会在 8601 端口运行 `webpack-dev-server`。打开 [http://localhost:8601/](http://localhost:8601/)。开发服务器提供的页面和生产构建相同：

| URL | 页面 |
| --- | --- |
| `/` 或 `/editor.html` | 编辑器 |
| `/embed.html` | 嵌入播放器 |
| `/player.html` | 播放器 |
| `/addons.html` | 插件设置 |

## 生产构建

```bash
pnpm run build
```

脚本会运行 `prepublish`、清理 `build/` 和 `dist/`，并以已设置好的 `NODE_ENV=production` 运行 webpack。你不需要在命令前加 `NODE_ENV=production`。

输出是：

- `build/`，用于静态站点及其 HTML 入口。
- `dist/scratch-gui.js`，UMD 库构建，从 `src/index.js` 导出。

部署见[部署](/contributing/deploying)。

## 代码检查

```bash
pnpm run lint       # eslint .
pnpm run test:lint  # eslint . --ext .js,.jsx
```

`package.json` 里没有格式化脚本。拉取请求合并前，lint 必须通过。

## scratch-vm

VM 使用 npm 和它自己的 tap 测试套件：

```bash
cd scratch-vm
npm install
npm run lint
npm run tap            # all tests
npm run tap:unit       # unit tests only
npx tap test/unit/<file>.js
```

修改积木通常需要一个对应的测试夹具。见[测试](/contributing/testing)。

## 桌面应用

桌面仓库没有 lockfile。它的 README 使用 npm，而它的 CI 安装 Yarn。本地开发请按 README 来：

```bash
git clone --recursive https://github.com/Bilup/desktop
cd desktop
npm i
npm run fetch
npm run webpack:prod
npm run electron:package:dir
```

开发时，在两个终端里分别运行渲染进程 watcher 和 Electron：

```bash
npm run webpack:watch
npm run electron:start
```

安装包由 `release-automation/build.mjs` 生成。

## 文档站点

本站点是 Docusaurus 3，使用 npm：

```bash
cd docs
npm install
npm start        # local dev server
npm run build    # production build
```

CI 在拉取请求上运行 `npm ci` 和 `npm run build`；见[部署](/contributing/deploying)。

## Go 服务

`api` 和 `accounts-api` 是 Go 服务。它们由各自的 README 说明，不使用 JavaScript 工具链构建。链接见[贡献概览](/contributing/overview)。

## 另请参阅

- [项目结构](/contributing/project-structure)
- [测试](/contributing/testing)
- [部署](/contributing/deploying)
