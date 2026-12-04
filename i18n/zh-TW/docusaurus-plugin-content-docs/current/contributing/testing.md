---
title: 測試
sidebar_position: 4
---

# 測試

Bilup 保留了 Scratch 的測試設定：scratch-gui 用 Jest，scratch-vm 用 tap。本頁列出真實存在的腳本以及它們執行什麼。

## scratch-gui

所有指令都在 `scratch-gui` 中執行。腳本定義在 `package.json`：

| 腳本 | 執行的指令 | 涵蓋範圍 |
| --- | --- | --- |
| `test` | `test:lint`, `test:unit`, `build`, `test:integration` | 完整鏈條，包含一次生產建置 |
| `test:lint` | `eslint . --ext .js,.jsx` | 僅程式碼檢查 |
| `test:unit` | `jest test/unit/addons` | 僅外掛單元測試 |
| `test:collab` | `jest --config jest.collab.config.js` | 協作引擎 |
| `test:smoke` | `jest --runInBand test/smoke` | 瀏覽器冒煙測試 |
| `test:integration` | `jest --maxWorkers=4 test/integration` | Selenium 整合測試 |

`pnpm test` 很重：它檢查程式碼、執行外掛套件、建置編輯器，然後啟動瀏覽器。開發期間請改執行範圍更窄的腳本。

### 單元測試

`test/unit/` 的內容遠超外掛套件：其中有 `components`、`containers`、`reducers`、`themes`、`git`、`lib`、`rotur` 和 `collaboration` 的目錄。這些組裡只有兩組有腳本：`test:unit` 執行 `test/unit/addons`，`test:collab` 用自己的設定執行 `test/unit/collaboration`。

要執行其他任何檔案或目錄，直接呼叫 Jest：

```bash
npx jest test/unit/reducers
npx jest test/unit/themes
npx jest test/unit/addons/<file>.test.js
```

`test:collab` 使用 `jest.collab.config.js`，它跳過 enzyme/jsdom 的設定，並把 CSS 匯入對應到一個 stub。這就是它能在沒有 DOM 的情況下執行純邏輯協作測試的原因。

### 整合測試

整合測試用 Selenium 和 chromedriver 驅動一次真實建置。它們需要先完成建置：

```bash
pnpm run build
pnpm run test:integration
```

`chromedriver` 固定在 `devDependencies` 中（117.0.3）。如果它與你安裝的 Chrome 不匹配，請安裝匹配的版本。要觀察瀏覽器，設定 `USE_HEADLESS=no`：

```bash
USE_HEADLESS=no npx jest --runInBand test/integration/blocks.test.js
```

只執行一個檔案時 `--runInBand` 很有用，因為套件會啟動真實的瀏覽器工作階段。

## scratch-vm

VM 使用 tap 和 npm：

```bash
npm run test             # lint + tap
npm run tap              # unit and integration tests
npm run tap:unit
npm run tap:integration
npx tap test/unit/<file>.js
```

`npm run coverage` 會在 `test/unit` 和 `test/integration` 上寫出 lcov 報告。`package.json` 中的 tap 設定把逾時設為 300 秒，並設定適中的覆蓋率閾值。

積木和編譯器都在 VM 裡，所以當你改動執行環境行為時，要執行的就是這個套件。新增或修改積木時，在 `test/` 下新增或更新一個樣本，讓行為被固定下來。

## 改動後該執行什麼

| 改動 | 執行 |
| --- | --- |
| 某個 React 元件或容器 | `npx jest test/unit/components` 或對應的路徑 |
| 某個 reducer、selector 或 action creator | `npx jest test/unit/reducers` |
| 主題引擎 | `npx jest test/unit/themes` |
| 即時協作 | `pnpm run test:collab` |
| 某個外掛 | `pnpm run test:unit` |
| 積木、編譯器或執行環境選項 | `cd scratch-vm && npm run tap:unit` |
| 任何需要在瀏覽器中載入專案的改動 | `pnpm run build`，然後 `pnpm run test:integration` |
| 文件 | 在 `docs` 中執行 `npm run build` |

至少要讓程式碼檢查通過，並且編輯器能建置成功，再開啟拉取請求。

## 另請參閱

- [建置與執行](/contributing/building-running)
- [貢獻指南](/contributing/guidelines)
- [部署](/contributing/deploying)
