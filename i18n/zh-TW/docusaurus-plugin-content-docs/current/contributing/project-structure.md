---
title: 專案結構
sidebar_position: 2
---

# 專案結構

Bilup 是多倉庫工作區。每個套件都是獨立的 Git 簽出，作為同級目錄放在同一個父目錄下，這樣才能連結。父目錄本身不是倉庫，也沒有 workspace 清單。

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

## 各個套件

- **scratch-gui** 實作介面、Redux store、外掛、主題引擎和社群網站。大部分工作都在這裡。一次 webpack 建置產出所有頁面。
- **scratch-vm** 執行專案。它包含積木定義（`src/blocks/`）、擴充功能（`src/extensions/`）、執行環境（`src/engine/`）和編譯器（`src/compiler/`）。
- **scratch-render** 繪製舞臺：角色、畫筆、文字氣泡和碰撞查詢。變數監視器這類疊加層由 scratch-gui 繪製，不是 scratch-render。
- **scratch-blocks** 是積木面板和工作區。修改其 `core/` 目錄下的內容需要用 Closure 重新編譯；見[建置與執行](/contributing/building-running)。
- **scratch-paint** 是造型和背景編輯器。它有獨立的 reducer，掛載為 `scratchPaint`。
- **desktop** 用 Electron 包裝編輯器，增加原生檔案處理，並為離線使用打包函式庫和擴充功能。

音效播放來自 `scratch-audio`，它是依賴而不是這裡的同級簽出。`scratch-parser` 和 `@bilup/scratch-storage` 同理。

## scratch-gui 內部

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

- `components/` 存放 UI。每個元件通常是一個資料夾，包含一個 `.jsx` 和配套的 CSS module。
- `containers/` 把元件連接到 Redux 和 VM。見[容器模式](/internals/containers)。
- `reducers/` 是 Redux 狀態。見[狀態管理](/internals/state)。
- `lib/` 存放高階元件（`lib/components/`）、主題引擎（`lib/themes/`）、專案持久化（`lib/persistence/`）、協作（`lib/collaboration/`）、git（`lib/git/`），以及 Bilup 層 `lib/community/` 和 `lib/rotur/`。
- `addons/` 是外掛框架。見[外掛系統](/internals/addons-system)。

## 建置入口

webpack 設定為每個頁面定義一個入口。每個入口在 `build/` 中產出一個 HTML 檔案：

| 入口 | 輸出 | 用途 |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | 編輯器 |
| `src/playground/community.jsx` | `index.html` | 根路徑的社群網站 |
| `src/playground/player.jsx` | `player.html` | 播放器 |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | 全螢幕播放器 |
| `src/playground/embed.jsx` | `embed.html` | 嵌入播放器 |
| `src/playground/addon-settings.jsx` | `addons.html` | iframe 中的外掛設定 |

生產建置還會產生 `dist/scratch-gui.js`，這是一個由 `src/index.js` 建置的 UMD 函式庫。該入口匯出預設的 `GUI`、`AppStateHOC`、各個 reducer 和模式輔助函式，用於把編輯器嵌入另一個應用程式。

路由是建置約定的一部分。開發伺服器把 `/` 和 `/editor` 重寫到 `editor.html`，把 `/embed` 重寫到 `embed.html`。生產環境裡社群包處理 `/`，重定向到 `/editor.html`。`functions/` 目錄存放 Cloudflare Pages Functions，用於部署網站的路由和中間件。

## 套件的連結方式

開發期間引擎套件可以來自 npm 風格的 GitHub 依賴，也可以來自本機簽出。`scratch-gui` 指向 `github:Bilup/scratch-vm#develop-builds` 這類分支，所以全新安裝不需要同級副本也能工作。

要使用本機副本，在 `scratch-gui` 中執行連結腳本：

```bash
pnpm run link
```

腳本本身執行：

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

這意味著在 pnpm 簽出裡 npm 也必須可用。這些套件必須是同級目錄，且目錄名完全一致。如果後續安裝重置了連結，再執行一次腳本。

## Bilup 獨有的服務

有兩個後端不是 Scratch 或 TurboWarp 程式碼：

- **api** 是社群後端：帳號、專案、留言、通知、設定同步。它把資料存成扁平 JSON，用 Cloudflare R2 存放專案 blob，並用位於 `git.bilup.org` 的 Gitea 處理倉庫、fork 和拉取請求。前端透過 `https://api.bilup.org/api` 呼叫它。
- **accounts-api** 是位於 `accounts.bilup.org` 的 Bilup Accounts，基於 Rotur：資料、頭像、權杖、權限、每日獎勵、裝飾和禮物。社交呼叫發往 `https://api.accounts.bilup.org`。

開發編輯器不需要執行其中任何一個。它們在你處理社群網站或帳號功能時才相關。各自的 README 說明安裝步驟。

## 另請參閱

- [建置與執行](/contributing/building-running)
- [內部概覽](/internals/overview)
- [部署](/contributing/deploying)
