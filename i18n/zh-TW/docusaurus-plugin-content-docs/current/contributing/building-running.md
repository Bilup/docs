---
title: 建置與執行
sidebar_position: 3
---

# 建置與執行

本頁帶你走一遍本機 Bilup 建置。範例使用 scratch-gui，因為大部分開發都在那裡進行。VM、桌面應用程式和文件網站各有自己的步驟，放在最後。

## 前置條件

- [Git](https://git-scm.com/)。
- [Node.js](https://nodejs.org/) 20。編輯器 CI 使用 Node 20。
- [pnpm](https://pnpm.io/) 10，用於 scratch-gui。倉庫提供 `pnpm-lock.yaml`（lockfile 版本 9），CI 安裝 pnpm 10。
- 磁碟空間。編輯器建置及其依賴佔幾 GB。

首次生產建置會執行 `scripts/prepublish.mjs`，它會下載函式庫資源。請給它網路存取。

## 複製編輯器

```bash
mkdir bilup
cd bilup
git clone https://github.com/Bilup/scratch-gui
cd scratch-gui
```

這對介面開發已經夠用。`scratch-gui/package.json` 從 `develop-builds` 這類 GitHub 分支解析 `scratch-vm`、`scratch-render`、`scratch-blocks` 和 `scratch-paint`。

如果你還需要修改某個引擎套件，用完全相同的目錄名把它複製為同級副本：

```bash
cd ..
git clone https://github.com/Bilup/scratch-vm
git clone https://github.com/Bilup/scratch-blocks
git clone https://github.com/Bilup/scratch-render
git clone https://github.com/Bilup/scratch-paint
```

## 安裝與連結

在 `scratch-gui` 中：

```bash
pnpm install
pnpm run link
```

`link` 是可選的。它用你本機的同級副本替換下載的副本。腳本是：

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

由於腳本會呼叫 npm，即使安裝使用 pnpm，npm 也必須在你的 `PATH` 上。如果安裝時 GitHub 依賴失敗並報 `Permission denied (publickey)`，請像 CI 那樣設定 git 對這些位址使用 HTTPS：

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

有一個 `reinstall` 腳本，但它是為 npm 寫的：它刪除 `node_modules` 和 `package-lock.json`，然後執行 `npm i` 和 `npm run link`。在 pnpm 簽出的目錄裡，請自己刪除 `node_modules`，再執行一次 `pnpm install`。

## 執行開發伺服器

```bash
pnpm start
```

除非設定了 `PORT`，否則它會在 8601 埠執行 `webpack-dev-server`。開啟 [http://localhost:8601/](http://localhost:8601/)。開發伺服器提供的頁面和生產建置相同：

| URL | 頁面 |
| --- | --- |
| `/` 或 `/editor.html` | 編輯器 |
| `/embed.html` | 嵌入播放器 |
| `/player.html` | 播放器 |
| `/addons.html` | 外掛設定 |

## 生產建置

```bash
pnpm run build
```

腳本會執行 `prepublish`、清理 `build/` 和 `dist/`，並以已設定好的 `NODE_ENV=production` 執行 webpack。你不需要在指令前加 `NODE_ENV=production`。

輸出是：

- `build/`，用於靜態網站及其 HTML 入口。
- `dist/scratch-gui.js`，UMD 函式庫建置，從 `src/index.js` 匯出。

部署見[部署](/contributing/deploying)。

## 程式碼檢查

```bash
pnpm run lint       # eslint .
pnpm run test:lint  # eslint . --ext .js,.jsx
```

`package.json` 裡沒有格式化腳本。拉取請求合併前，lint 必須通過。

## scratch-vm

VM 使用 npm 和它自己的 tap 測試套件：

```bash
cd scratch-vm
npm install
npm run lint
npm run tap            # all tests
npm run tap:unit       # unit tests only
npx tap test/unit/<file>.js
```

修改積木通常需要一個對應的測試樣本。見[測試](/contributing/testing)。

## 桌面應用程式

桌面倉庫沒有 lockfile。它的 README 使用 npm，而它的 CI 安裝 Yarn。本機開發請按 README 來：

```bash
git clone --recursive https://github.com/Bilup/desktop
cd desktop
npm i
npm run fetch
npm run webpack:prod
npm run electron:package:dir
```

開發時，在兩個終端機裡分別執行渲染程序 watcher 和 Electron：

```bash
npm run webpack:watch
npm run electron:start
```

安裝檔由 `release-automation/build.mjs` 產生。

## 文件網站

本網站是 Docusaurus 3，使用 npm：

```bash
cd docs
npm install
npm start        # local dev server
npm run build    # production build
```

CI 在拉取請求上執行 `npm ci` 和 `npm run build`；見[部署](/contributing/deploying)。

## Go 服務

`api` 和 `accounts-api` 是 Go 服務。它們由各自的 README 說明，不使用 JavaScript 工具鏈建置。連結見[貢獻概覽](/contributing/overview)。

## 另請參閱

- [專案結構](/contributing/project-structure)
- [測試](/contributing/testing)
- [部署](/contributing/deploying)
