---
title: 概覽
sidebar_position: 1
---

# Bilup 打包器

Bilup 打包器把一個專案轉換成可分發的建置產物。它是專案編譯器，不是播放器：它讀取 `.sb3`（或 `.sb2`、`.sb`、`project.json`），分析它，然後寫出一個包含專案加 Bilup 執行環境的新檔案。

它存在於四個地方，都由同一個 `@bilup/packager` 套件支撐：

| 宿主 | 位置 |
| --- | --- |
| Web 應用程式 | [packager.bilup.org](https://packager.bilup.org/) |
| 編輯器視窗 | **檔案 → 打包專案**（`Ctrl+P`），見[編輯器整合](/packager/editor-integration) |
| 桌面應用程式 | Bilup Desktop 中的同一選單項，它捆綁了打包器 |
| Node.js | `require('@bilup/packager')` |

## 輸入

打包器一次處理一個專案：

- Scratch 專案 ID 或專案 URL；
- 上傳的 `.sb3`、`.sb2`、`.sb` 或 `project.json`；
- 編輯器中目前開啟的專案，透過 `postMessage` 傳輸。

`project.json` 不附帶資源。打包器會在打包前下載它引用的資源，所以這類專案的首次載入更慢。未共享的 Scratch 專案無法透過 ID 取得；請下載 `.sb3` 再上傳（[詳細資訊](/advanced/unshared-projects)）。

## 輸出環境

環境就是 `target` 選項。基於 zip 的目標回傳 `application/zip`；`html` 回傳 `text/html`。

| 分組 | `target` | 說明 |
| --- | --- | --- |
| 純 HTML | `html` | 單一檔案，可從 `file://` 和任何主機執行 |
| Zip | `zip` | `index.html`、`script.js` 和專案資源作為獨立檔案 |
| Zip，單一資源 | `zip-one-asset` | 專案和資源打包進一個 blob；不推薦 |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | 基於下載的桌面建置 |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | 基於下載的桌面建置 |
| WKWebView | `webview-mac` | 僅 macOS |

桌面目標不在本機編譯。打包器下載匹配的 Electron 或 NW.js 二進位檔，用 SHA-256 校驗和驗證它，並快取它。在瀏覽器中快取是一個名為 `p4-large-assets` 的 IndexedDB 資料庫；在 Node.js 下是 `node_modules/@bilup/packager/.packager-cache` 資料夾。因此針對某個目標的首次建置很慢，之後的建置很快。

一個已知限制：在 NW.js 和 WKWebView 環境中的 macOS 建置無法設定自訂應用程式圖示，總是使用預設圖示。

## 選項 {#options}

選項在打包器介面中分組，並與編輯器的執行環境設定對應，所以建置結果可以與你測試時一致。引擎的預設值位於 `src/packager/packager.js` 中的 `DEFAULT_OPTIONS`。

### 與編輯器共享

| 選項鍵 | 作用 |
| --- | --- |
| `turbo` | Turbo 模式：迴圈不讓出重繪 |
| `framerate` | 目標影格率，預設 `30` |
| `interpolation` | 影格插值 |
| `highQualityPen` | 更高畫筆解析度，更少座標取整 |
| `maxClones` | 分身數量上限，預設 `300` |
| `fencing` | 讓角色保持在舞臺內 |
| `miscLimits` | 音效和畫筆粗細的限制 |
| `stageWidth`, `stageHeight` | 舞臺尺寸，預設 `480` x `360` |
| `compiler.enabled` | 使用 JavaScript 編譯器 |
| `compiler.warpTimer` | 卡住迴圈的 warp 計時器 |
| `cloudVariables.mode`, `cloudVariables.cloudHost` | 雲端變數傳輸方式和伺服器 |

### 打包器獨有

| 選項鍵 | 作用 |
| --- | --- |
| `target` | 輸出環境 |
| `resizeMode` | `preserve-ratio`、`stretch` 或 `dynamic-resize`（[詳細資訊](/packager/dynamic-stage-resize)） |
| `autoplay` | 立即開始，而不是等待點擊 |
| `loadingScreen.progressBar`, `.text`, `.image`, `.imageMode` | 自訂載入畫面 |
| `controls.greenFlag`, `.stopAll`, `.fullscreen`, `.pause` | 畫面上的控制項，每個是 `{enabled}` |
| `appearance.background`, `.foreground`, `.accent` | 播放器配色 |
| `app.icon`, `app.packageName`, `app.version`, `app.windowTitle` | 桌面目標的應用程式中繼資料 |
| `app.windowMode`, `app.escapeBehavior`, `app.windowControls` | 初始視窗行為 |
| `cloudVariables.specialCloudBehaviors` | 保留的雲端變數名稱（[詳細資訊](/packager/special-cloud-behaviors)） |
| `cloudVariables.unsafeCloudBehaviors` | 增加 `eval` 和其他不安全行為 |
| `obfuscateJS`, `precompileScripts`, `removeProjectData`, `antiTamper` | 程式碼保護；介面把它們歸為 關 / 低 / 中 / 高 |
| `encryptProjectData` | 對嵌入的專案資料做 XOR 加密 |
| `extensions`, `bakeExtensions` | 自訂擴充功能 URL 以及是否嵌入它們 |
| `chunks.gamepad`, `chunks.pointerlock` | 播放器額外的瀏覽器功能 |
| `cursor.type`, `cursor.custom`, `cursor.center` | 游標處理 |
| `projectId` | 用於雲端同步和本機雲端儲存的 ID |
| `username` | 偵測積木回傳的使用者名稱；`#` 會變成隨機數字 |
| `closeWhenStopped` | 所有腳本停止時關閉視窗 |
| `stripElectron` | 從 Electron 建置中刪除未使用的檔案 |
| `maxTextureDimension` | 提高向量造型的最大解析度 |

保護是分層且部分的。打包器自己的說明文字說得很明確：混淆只是讓邏輯不被隨手讀到，加密之所以能擋住隨意查看，是因為金鑰存放在同一個檔案裡。高強度保護會從輸出中移除積木邏輯，但需要編譯器和一個 `.sb3` 輸入。

## Node.js API

套件發佈為 `@bilup/packager`，仍是 beta。請固定確切版本：

```bash
npm install --save-exact @bilup/packager
```

該模組僅用於 Node，不是為瀏覽器建置的。載入一次專案，然後為每次建置建立一個打包器。一個 `Packager` 實例只能使用一次。

```js
const fs = require('fs');
const Packager = require('@bilup/packager');

// Load the project. Accepts Buffer, Uint8Array, or ArrayBuffer.
const projectData = fs.readFileSync('project.sb3');
const loadedProject = await Packager.loadProject(projectData, (type, a, b) => {
    // type is a stage name such as "assets" or "compress"
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;

// Change only the options you need; never replace the whole object.
packager.options.target = 'electron-win64';
packager.options.app.icon = new Packager.Image('image/png', fs.readFileSync('icon.png'));
packager.options.app.packageName = 'my-project';

const result = await packager.package();
// result.filename: suggested file name, not sanitised
// result.type:     "text/html" or "application/zip"
// result.data:     Uint8Array
fs.writeFileSync(result.filename, result.data);
```

zip 建立和大型下載的進度透過一個形似 `addEventListener` 的小墊片上報，而不是真正的 `EventTarget`：

```js
packager.addEventListener('zip-progress', ({detail}) => console.log(detail.progress));
packager.addEventListener('large-asset-fetch', ({detail}) => console.log(detail.asset));
```

`packager.abort()` 停止一次建置。`Packager.usesUnsafeOptions(options)` 告訴你目前選項是否會觸發不安全警告。由於 API 處於 beta，升級前請閱讀變更日誌；該模組大約每月隨 Bilup Desktop 一起發佈。

## 另請參閱

- [編輯器整合](/packager/editor-integration)
- [嵌入](/packager/embedding)
- [離線](/packager/offline)
- [商業使用](/packager/commercial-use)
- [打包專案](/editor/packaging)
