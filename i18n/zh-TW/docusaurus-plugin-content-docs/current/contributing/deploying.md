---
title: 部署
sidebar_position: 6
---

# 部署

編輯器是靜態網站。生產建置就是一個由 HTML、JavaScript 和資源組成的資料夾，任何靜態主機都能提供服務。本頁說明這個資料夾如何產生、Bilup 如何發佈它，以及本網站如何建置。如果你要執行自己的實例，這些內容與你相關；只貢獻程式碼則不需要。

## 建置產物

在 `scratch-gui` 中：

```bash
pnpm run build
```

建置已經是生產模式。它會寫出：

- `build/`，包含 `editor.html`、`index.html`、`player.html`、`fullscreen.html`、`embed.html` 和 `addons.html`，以及分塊和資源。
- `dist/scratch-gui.js`，UMD 函式庫建置。

`build/` 下的一切都是靜態的。唯一的外部依賴是前端呼叫的 API。

## 官方流水線

部署設定在 `scratch-gui/.github/workflows/CI.yml`。它在推送和拉取請求上執行，但排除 `sync-mw`、`web` 和 `sync-mw-web` 分支。

建置任務：

1. 安裝 pnpm 10 和 Node 20。
2. 設定 git 對 GitHub 依賴使用 HTTPS。
3. 執行 `pnpm install` 和 `pnpm run build`。
4. 把 `static/microbit`、`src/generated` 和 `build` 作為 artifact 上傳。

在推送到 `develop` 時，隨後會執行一個部署任務：

- 它把建置產物提交到一個 `develop-builds` 分支。
- 它簽出 `web` 分支（或建立一個孤立分支），清空它，把 `build/` 的內容複製到根目錄，保留舊的 JS 分塊以免正在進行的頁面載入中斷，把 `functions/` 複製到根目錄，然後強制推送。

工作流程中的註解說明，`com.bilup.org` 就是透過 Cloudflare Pages 從 `web` 分支提供的。這就是 `functions/` 必須放在那裡的倉庫根目錄的原因：`functions/_middleware.js` 和 `functions/api` 只能從那個位置執行。

## 手動部署腳本

`scratch-gui` 還有一個本機 `deploy` 腳本：

```bash
pnpm run deploy
```

它建置、新增 `build/.nojekyll`、把 `functions/` 複製進建置產物，並使用 `gh-pages` 套件把 `build/` 推送到一個 `gh-pages` 分支。這與 CI 是兩條不同的路徑。不要指望它更新 `web` 分支。

## 你必須重現的路由

一次建置用一套檔案服務多個應用程式。如果你自己託管，請保留這些規則：

| 請求 | 提供 |
| --- | --- |
| `/` | `index.html`（社群包會重定向到編輯器） |
| `/editor`、`/editor.html` | `editor.html` |
| `/embed`、`/embed.html` | `embed.html` |
| `/<id>/embed` | 嵌入播放器，或會重定向的 `index.html` |
| `/explore`、`/project/:id` 這類用戶端路由 | `index.html` |

開發伺服器透過 `historyApiFallback` 套用這些重寫。部署的 Cloudflare 設定使用 `functions/_middleware.js`。在其他主機上，請設定等效的重寫，否則重新整理時深層連結會 404。

`functions/_middleware.js` 使用 `HTMLRewriter`，所以它只適用於 Cloudflare。`functions/api` 目錄存放同一環境的 API 代理處理器。

## 自己託管建置

任何靜態主機都可以：Web 伺服器、帶靜態託管的物件儲存，或 CDN。兩個細節：

- 把 `build/` 作為網站根目錄提供，而不是子目錄，除非你在建置時也設定了 `ROOT`。
- 重現上面的路由。純檔案伺服器需要為用戶端路由回退到 `index.html`，並為 HTML 入口設定明確的規則。

編輯器從檔案載入專案不需要社群後端，但登入、發佈、留言和帳號功能會呼叫 `https://api.bilup.org/api` 和 `https://api.accounts.bilup.org`。這些服務是獨立的 Go 部署；見[專案結構](/contributing/project-structure)。

## 本網站

文件網站是 Docusaurus 3：

```bash
cd docs
npm ci
npm run build
```

輸出是 `docs/build/`。`package.json` 裡還有 `npm run deploy`，它執行 `docusaurus deploy`。

`docs/.github/workflows/` 中的 GitHub Actions 不發佈網站。它包含：

- `validate.yml`，在每個拉取請求上執行 `npm ci` 和 `npm run build`。
- `package.yml`，一個定時任務，重新產生 `package-lock.json` 並提交它。

所以文件拉取請求會被一次真實建置檢查，lockfile 每月重新整理。發佈本身沒有在這個倉庫的工作流程中定義。

## 另請參閱

- [建置與執行](/contributing/building-running)
- [專案結構](/contributing/project-structure)
- [貢獻指南](/contributing/guidelines)
