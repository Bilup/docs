---
title: 貢獻指南
sidebar_position: 5
---

# 貢獻

本頁涵蓋把改動放進 Bilup 的實際流程：程式碼在哪裡、你工作時各套件如何連結、樣式規則，以及如何開啟拉取請求。如果你還沒搭好本機建置，請先讀[建置與執行](/contributing/building-running)。

## 程式碼在哪裡

Bilup 分佈在 [GitHub 上的 Bilup 組織](https://github.com/Bilup) 下的幾個倉庫裡。你最可能接觸的是：

- [scratch-gui](https://github.com/Bilup/scratch-gui) 是編輯器和社群網站。大部分 UI 工作在這裡進行。
- [scratch-vm](https://github.com/Bilup/scratch-vm) 執行專案並持有積木定義和編譯器。它播放音效所用的音訊引擎來自其依賴中的 `scratch-audio` 套件，而不是一個自己獨立簽出的倉庫。
- [scratch-blocks](https://github.com/Bilup/scratch-blocks)、[scratch-render](https://github.com/Bilup/scratch-render) 和 [scratch-paint](https://github.com/Bilup/scratch-paint) 是其他引擎套件。

每個套件做什麼見[專案結構](/contributing/project-structure)。

Bilup 是 TurboWarp 的分支，而 TurboWarp 是 [Scratch](https://scratch.mit.edu/) 的分支。因為這個譜系，你讀到的很多程式碼（以及你做的很多修正）並不專屬於 Bilup。上游也有同樣的 bug，通常最好也在上游回報或修正。

## pnpm 連結工作流程

開發期間引擎套件不從 npm 拉取。它們從你本機的同級簽出符號連結過來，所以 scratch-vm 中的改動會被 scratch-gui 建置直接採用，無需重新發佈任何東西。只有這些套件位於同一個父目錄下作為同級目錄時這才能運作。

在 `scratch-gui` 中：

```bash
pnpm install
pnpm run link   # runs: npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

`link` 會用套件名呼叫 `npm link`，所以它要求同級簽出的名字正好是這些。如果後續安裝重置了連結，再執行一次 `pnpm run link`。`pnpm run reinstall` 會清空 `node_modules` 和 lockfile，重新安裝並重新連結，一步完成。

一個值得記住的後果：由於連結基於相對路徑，你的目錄佈局是建置的一部分。請保持這些簽出按同級目錄命名和放置。

## 樣式規則

有些規則由 linter 強制執行，有些是必須手動遵守的專案約定。

提交前執行 linter：

```bash
pnpm run lint   # eslint check
```

scratch-vm 和 scratch-gui 都用 `npm run lint` 做同樣的檢查；scratch-vm 還有 `npm run fix-js`，它執行 `eslint-auto-fix`，自動修正能修的部分。

有兩條約定 linter 抓不到，但它們是所有倉庫都硬性執行的規則：

- **不寫程式碼註解。** 不要給程式碼加解釋性註解。唯一允許的註解是 lint 需要的標記，例如 `eslint-disable` 行。這條適用於每個 Bilup 倉庫。
- **不用長破折號。** 任何地方都不要用長破折號：程式碼裡、介面文案裡、正文裡都不要用。用逗號、括號，或用「到」表示範圍。

幾條容易踩到的套件特定規則：

- scratch-gui 的 CSS 只用 postcss-simple-vars 處理。沒有 `lighten()` 或 `darken()`；請改用 `color-mix()`。
- css-loader 在 scratch-gui 中會雜湊類名並轉成駝峰形式。裸的 `:global {}` 區塊會靜默丟掉其中的規則；要匯入真正的全域 CSS，請改用 `import '!!style-loader!css-loader!./x.css'`。
- 社群網站的 CSS 自訂屬性使用 `--mw-*` 前綴。編輯器在 `documentElement` 上設定 `--text` 這類不帶前綴的屬性名，所以社群側使用無前綴名稱會衝突。見[主題](/internals/theming)。
- scratch-blocks `core/` 下的改動需要用 Closure 重新編譯，任何新符號都必須在 `goog.global` 區塊中匯出，否則 Closure 會把它剝掉。見[建置與執行](/contributing/building-running)。

## 測試你的改動

開啟拉取請求前，執行相關的測試套件。scratch-gui 和 scratch-vm 有各自的套件和指令，見[測試](/contributing/testing)。至少要讓程式碼檢查通過，並且應用程式能建置成功。

## 開啟拉取請求

1. fork 你要改的倉庫，如果你有權限也可以推送一個分支。不要直接向預設分支提交。
2. 在名稱能說明用途的主題分支上做改動。
3. 執行 `pnpm run lint`（以及測試），確認建置成功。
4. 向對應的 Bilup 倉庫開啟拉取請求。說明改動做了什麼、為什麼。如果它修正 bug，說明如何重現。
5. 如果你的改動跨多個套件（例如 GUI 依賴的 VM 改動），請在描述中註明，讓審查者能簽出匹配的分支。

## 授權

Bilup 繼承 TurboWarp 和 Scratch 的授權。授權是按倉庫區分的：`scratch-gui` 是 GPL-3.0，`scratch-vm` 是 MPL-2.0，原始的 Scratch BSD 授權在需要的地方保留。貢獻即表示你同意你的改動以相同條款發佈。捆綁的外掛來自 [Scratch Addons](https://scratchaddons.com/) 專案；見[外掛系統](/internals/addons-system)。

## 另請參閱

- [建置與執行](/contributing/building-running)
- [專案結構](/contributing/project-structure)
- [測試](/contributing/testing)
- [部署](/contributing/deploying)
- [內部概覽](/internals/overview)
