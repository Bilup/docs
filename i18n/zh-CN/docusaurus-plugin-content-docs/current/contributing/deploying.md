---
title: 部署
sidebar_position: 6
---

# 部署

编辑器是静态站点。生产构建就是一个由 HTML、JavaScript 和资源组成的文件夹，任何静态主机都能提供服务。本页说明这个文件夹如何产生、Bilup 如何发布它，以及本站点如何构建。如果你要运行自己的实例，这些内容与你相关；只贡献代码则不需要。

## 构建产物

在 `scratch-gui` 中：

```bash
pnpm run build
```

构建已经是生产模式。它会写出：

- `build/`，包含 `editor.html`、`index.html`、`player.html`、`fullscreen.html`、`embed.html` 和 `addons.html`，以及分块和资源。
- `dist/scratch-gui.js`，UMD 库构建。

`build/` 下的一切都是静态的。唯一的外部依赖是前端调用的 API。

## 官方流水线

部署配置在 `scratch-gui/.github/workflows/CI.yml`。它在推送和拉取请求上运行，但排除 `sync-mw`、`web` 和 `sync-mw-web` 分支。

构建任务：

1. 安装 pnpm 10 和 Node 20。
2. 配置 git 对 GitHub 依赖使用 HTTPS。
3. 运行 `pnpm install` 和 `pnpm run build`。
4. 把 `static/microbit`、`src/generated` 和 `build` 作为 artifact 上传。

在推送到 `develop` 时，随后会运行一个部署任务：

- 它把构建产物提交到一个 `develop-builds` 分支。
- 它检出 `web` 分支（或创建一个孤立分支），清空它，把 `build/` 的内容复制到根目录，保留旧的 JS 分块以免正在进行的页面加载中断，把 `functions/` 复制到根目录，然后强制推送。

工作流中的注释说明，`com.bilup.org` 就是通过 Cloudflare Pages 从 `web` 分支提供的。这就是 `functions/` 必须放在那里的仓库根目录的原因：`functions/_middleware.js` 和 `functions/api` 只能从那个位置运行。

## 手动部署脚本

`scratch-gui` 还有一个本地 `deploy` 脚本：

```bash
pnpm run deploy
```

它构建、添加 `build/.nojekyll`、把 `functions/` 复制进构建产物，并使用 `gh-pages` 包把 `build/` 推送到一个 `gh-pages` 分支。这与 CI 是两条不同的路径。不要指望它更新 `web` 分支。

## 你必须复现的路由

一次构建用一套文件服务多个应用。如果你自己托管，请保留这些规则：

| 请求 | 提供 |
| --- | --- |
| `/` | `index.html`（社区包会重定向到编辑器） |
| `/editor`、`/editor.html` | `editor.html` |
| `/embed`、`/embed.html` | `embed.html` |
| `/<id>/embed` | 嵌入播放器，或会重定向的 `index.html` |
| `/explore`、`/project/:id` 这类客户端路由 | `index.html` |

开发服务器通过 `historyApiFallback` 应用这些重写。部署的 Cloudflare 配置使用 `functions/_middleware.js`。在其他主机上，请配置等效的重写，否则刷新时深链接会 404。

`functions/_middleware.js` 使用 `HTMLRewriter`，所以它只适用于 Cloudflare。`functions/api` 目录存放同一环境的 API 代理处理器。

## 自己托管构建

任何静态主机都可以：Web 服务器、带静态托管的对象存储，或 CDN。两个细节：

- 把 `build/` 作为站点根目录提供，而不是子目录，除非你在构建时也设置了 `ROOT`。
- 复现上面的路由。纯文件服务器需要为客户端路由回退到 `index.html`，并为 HTML 入口配置明确的规则。

编辑器从文件加载项目不需要社区后端，但登录、发布、评论和账户功能会调用 `https://api.bilup.org/api` 和 `https://api.accounts.bilup.org`。这些服务是独立的 Go 部署；见[项目结构](/contributing/project-structure)。

## 本站点

文档站点是 Docusaurus 3：

```bash
cd docs
npm ci
npm run build
```

输出是 `docs/build/`。`package.json` 里还有 `npm run deploy`，它运行 `docusaurus deploy`。

`docs/.github/workflows/` 中的 GitHub Actions 不发布站点。它包含：

- `validate.yml`，在每个拉取请求上运行 `npm ci` 和 `npm run build`。
- `package.yml`，一个定时任务，重新生成 `package-lock.json` 并提交它。

所以文档拉取请求会被一次真实构建检查，lockfile 每月刷新。发布本身没有在这个仓库的工作流中定义。

## 另请参阅

- [构建与运行](/contributing/building-running)
- [项目结构](/contributing/project-structure)
- [贡献指南](/contributing/guidelines)
