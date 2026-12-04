---
title: 打包專案
sidebar_position: 24
---

**Bilup 打包器（Bilup Packager）** 把專案變成一個不依賴編輯器的獨立建置。你可以產生單一 HTML 檔案、ZIP，或適用於 Windows、macOS、Linux 的原生應用程式。打包產物內嵌 Bilup 執行時和編譯器，因此能以你選擇的設定全速執行。

打包器是位於 [packager.bilup.org](https://packager.bilup.org/) 的獨立 Web 應用。編輯器可以直接把當前專案交給它。

## 開啟打包器

選擇 **檔案（File）→ 打包專案（Package project）**（`Ctrl+P`）。編輯器會開啟打包器並透過 `postMessage` 握手傳遞當前專案；不會先寫入檔案。

你也可以單獨開啟打包器，在其中載入專案。

## 匯入專案

打包器接受：

- Scratch 專案 ID 或專案 URL。
- 上傳的 `.sb3`、`.sb2`、`.sb` 或 `project.json`。
- 來自編輯器的當前專案。

未分享的 Scratch 專案無法按 ID 載入。請下載 `.sb3` 再上傳。

## 輸出

| 輸出 | 用途 |
| --- | --- |
| **HTML 檔案（HTML file）** | 一個自包含檔案，可託管、嵌入或離線開啟。 |
| **ZIP** | HTML 及其資源作為獨立檔案。 |
| **Electron** | 使用 Electron 執行時的桌面應用程式。 |
| **NW.js** | 使用 NW.js 的桌面應用程式。 |
| **WKWebView** | 使用 WKWebView 的 macOS 封裝。 |

在 macOS 上，NW.js 和 WKWebView 輸出無法使用自訂應用程式圖示。其他環境可以。

大型二進位檔案（例如 Electron 執行時）會按需下載並快取在本機，所以桌面目標的首次建置比之後更慢。

## 執行時選項

打包器公開與編輯器相同的執行時控制項：

- 幀率和[自訂 FPS](/advanced/custom-fps)。
- [插值](/advanced/interpolation)。
- [高質量畫筆](/advanced/high-quality-pen)。
- [自訂舞臺大小](/advanced/custom-stage-size)。
- [防卡死計時器](/advanced/warp-timer)。
- 編譯器開或關。
- 雲端變數伺服器。

它還增加了打包器獨有的選項：

- **動態舞臺縮放（Dynamic stage resize）**，讓舞臺跟隨視窗或全螢幕尺寸。
- 為具有保留名稱的雲端變數提供的**特殊雲端行為（Special cloud behaviours）**。
- 自訂載入畫面。
- 螢幕控制項。
- 壓縮和程式碼保護。
- 自訂圖示、應用程式名稱和版本。

具體控制項取決於所選的輸出。桌面目標會顯示圖示和版本欄位；純 HTML 建置不會。

## 在程式碼中使用打包器

引擎以 `@bilup/packager` 發布。Node API 載入專案，然後為目標環境呼叫建置器：

```js
const Packager = require('@bilup/packager');

const loadedProject = await Packager.loadProject(buffer, (type, a, b) => {
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;
packager.options.turbo = true;

const result = await packager.package();
// result.data is a Uint8Array, result.type is "text/html" or "application/zip".
```

該 API 被標記為 beta，可能在不同版本之間變化。桌面應用程式和 Web 打包器使用同一個引擎。

## 打包與分享

這是兩條不同的分發路徑：

- **分享** 把專案發布到 Bilup 社群站點。人們在瀏覽器播放器中遊玩，專案頁面提供周邊頁面、留言和統計。
- **打包** 產生由你自己分發的檔案或應用程式。它不依賴 Bilup 站點，也不包含 Bilup 播放器的介面外殼。

一個專案可以既分享又打包。

## 授權與商業使用 {#licensing-and-commercial-use}

Bilup 的修改是 GPL-3.0。你可以出售用 Bilup 製作的遊戲，包括打包建置。Scratch 的商標和資源規則仍然適用：不要以暗示背書的方式使用 Scratch 品牌，也不要把 Scratch 資源當作自己的重新分發。

## 另請參閱

- [打包器概覽](/packager/overview) 取得完整選項列表
- [編輯器整合](/packager/editor-integration)
- [嵌入打包後的專案](/packager/embedding)
- [離線打包器](/packager/offline)和[商業使用](/packager/commercial-use)
- [專案管理](/editor/project-management)
