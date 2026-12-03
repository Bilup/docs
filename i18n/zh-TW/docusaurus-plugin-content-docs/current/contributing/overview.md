---
title: 貢獻概覽
sidebar_position: 1
---

# 為 Bilup 做貢獻

Bilup 是建構在 TurboWarp 之上的 Scratch 修改版，而 TurboWarp 本身建構在 Scratch 之上。你讀到的大部分程式碼是普通的 Scratch 和 TurboWarp 程式碼，Bilup 特有的部分位於它們之上。如果你以前為 Scratch 或 TurboWarp 做過貢獻，你已經掌握了大部分所需知識。

本節面向在 Bilup 本身上工作的人：修復編輯器中的 bug、修改 VM、撰寫外掛，或執行一次建置。如果你只想為自己的專案撰寫自訂擴充功能，請改讀[建置擴充功能](/building-extensions/introduction)，那不需要簽出編輯器。

## 倉庫

Bilup 不是一個倉庫，而是一組並排簽出的程式碼副本：

| 倉庫 | 技術棧 | 建置工具 | 職責 |
| --- | --- | --- | --- |
| `scratch-gui` | JavaScript, React, Redux | pnpm, webpack | 編輯器、外掛、主題、社群 SPA |
| `scratch-vm` | JavaScript | npm, webpack, tap | 執行環境、積木、編譯器 |
| `scratch-render` | JavaScript, WebGL | npm | 舞臺渲染器 |
| `scratch-paint` | JavaScript, React | npm | 造型編輯器 |
| `scratch-blocks` | JavaScript, Blockly 分支 | npm, Closure | 積木工作區 |
| `desktop` | Electron | npm（見其 README） | 桌面應用程式 |
| `packager` | JavaScript | npm | 獨立專案打包器 |
| `extensions` | JavaScript | npm | 擴充功能庫 |
| `api` | Go | Go 工具鏈 | 社群後端 |
| `accounts-api` | Go | Go 工具鏈 | Bilup Accounts 後端 |
| `docs` | Markdown, Docusaurus | npm | 本網站 |

每個倉庫都有自己的 `README.md`、腳本和發佈流程。[專案結構](/contributing/project-structure)頁面說明每個倉庫負責什麼。

## 開始之前

- 你需要 [Git](https://git-scm.com/) 和較新的 [Node.js](https://nodejs.org/)。編輯器和文件的 CI 使用 Node 20；桌面倉庫的 README 要求 Node 18 或更高。
- `scratch-gui` 使用 pnpm。它的 `pnpm-lock.yaml` 是版本 9，而 CI 安裝的是 pnpm 10。`scratch-vm` 和 `docs` 提供 `package-lock.json`，使用 npm。
- 桌面倉庫沒有 lockfile。它的 README 使用 npm，而它的 CI 安裝 Yarn。本機開發請按 README 來。
- 建置編輯器需要幾 GB 的磁碟和記憶體，首次建置會下載函式庫資源。

## 目錄佈局的約定

沒有 `pnpm-workspace.yaml`。編輯器不要求同時簽出同級的其他倉庫：`scratch-gui/package.json` 從 GitHub 分支解析 `scratch-vm`、`scratch-render`、`scratch-blocks` 和 `scratch-paint`。這對介面開發已經夠用。

當你還需要修改這些套件之一時，把它複製到 `scratch-gui` 旁邊並連結。[建置與執行](/contributing/building-running)頁面介紹各套件的安裝、連結、開發伺服器和建置。

## 如何閱讀本節

1. [專案結構](/contributing/project-structure)說明倉庫佈局和編輯器的原始碼目錄。
2. [建置與執行](/contributing/building-running)是實際操作：安裝、連結、執行、建置。
3. [測試](/contributing/testing)涵蓋 scratch-gui 和 scratch-vm 中真實存在的測試腳本。
4. [貢獻指南](/contributing/guidelines)涵蓋樣式檢查、提交、拉取請求和文件改動。
5. [部署](/contributing/deploying)說明編輯器和本網站的建置與發佈。

如果你想在修改之前理解編輯器，[內部](/internals/overview)一節是本節的對讀材料。

## 僅內部使用的服務

`api` 和 `accounts-api` 是 Go 服務，有自己的安裝步驟、環境變數和部署流程。不要對它們使用 JavaScript 的建置步驟。請閱讀：

- [github.com/Bilup/api](https://github.com/Bilup/api)，這是社群 API（扁平 JSON 儲存、Cloudflare R2 blob，以及位於 `git.bilup.org` 的 Gitea）。
- [github.com/Bilup/accounts-api](https://github.com/Bilup/accounts-api)，這是 Bilup Accounts（資料、權杖、權限、獎勵）。

開發編輯器不需要執行這兩個服務。只有在你處理社群網站或帳號功能時它們才相關。

## 另請參閱

- [內部概覽](/internals/overview)
- [建置擴充功能](/building-extensions/introduction)
- [測試](/contributing/testing)
