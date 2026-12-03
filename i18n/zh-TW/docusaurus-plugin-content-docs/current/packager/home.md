---
title: Bilup 打包器
slug: /packager/
hide_table_of_contents: true
---

# Bilup 打包器

Bilup 打包器把 Scratch 或 Bilup 專案變成一個可以交付的檔案：一個 HTML 檔案、一個給網站用的 zip，或一個 Windows、macOS 或 Linux 的桌面應用程式。輸出捆綁了 Bilup 執行環境，所以它不需要編輯器，也不需要 Bilup 網站就能執行。

引擎是 `@bilup/packager` 套件。它執行在瀏覽器中（[packager.bilup.org](https://packager.bilup.org/)）、Bilup 編輯器的一個視窗中、Bilup Desktop 中，以及作為 Node.js 模組。

## 開啟它的方式

| 位置 | 方式 |
| --- | --- |
| Web | 開啟 [packager.bilup.org](https://packager.bilup.org/) 並載入一個專案。 |
| 編輯器 | 選擇 **檔案 → 打包專案**（`Ctrl+P`）。目前專案會直接傳送過去。 |
| 桌面應用程式 | Bilup Desktop 中的同一選單項，使用捆綁的打包器副本。 |
| Node.js | `require('@bilup/packager')`，自己驅動引擎。 |

## 它接受什麼

- Scratch 專案 ID 或專案 URL。
- 上傳的 `.sb3`、`.sb2`、`.sb` 或 `project.json`。
- 編輯器中目前開啟的專案。

## 它產出什麼

| 環境 | `target` 值 | 輸出 |
| --- | --- | --- |
| 純 HTML | `html` | 一個自包含的 `.html` 檔案 |
| Zip | `zip` | 包含 `index.html`、`script.js` 和資源的 zip |
| Zip，單一資源 | `zip-one-asset` | 專案打包成一個 blob 的 zip |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | 包含可執行桌面應用程式的 zip |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | 包含可執行桌面應用程式的 zip |
| WKWebView | `webview-mac` | 一個 macOS 應用程式包 |

## 開始使用

- [概覽](/packager/overview)：輸入、選項和 Node.js API 都在一處。
- [編輯器整合](/packager/editor-integration)：**打包專案** 傳送了什麼。
- [嵌入](/packager/embedding)：把 HTML 輸出放進你自己的頁面。
- [動態舞臺縮放](/packager/dynamic-stage-resize) 和 [特殊雲端行為](/packager/special-cloud-behaviors)：兩個打包器獨有的執行環境功能。
- [離線](/packager/offline)：在無法正常連線到 `com.bilup.org` 的情況下打包。
- [商業使用](/packager/commercial-use)：出售建置產物時的授權。

打包器與編輯器共享執行環境選項，所以只要選項一致，專案在編輯器中的行為與建置中的行為相同。確切的對應見[選項表](/packager/overview#options)。
