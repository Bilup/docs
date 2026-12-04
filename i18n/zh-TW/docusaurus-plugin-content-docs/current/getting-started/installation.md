---
title: 安裝
sidebar_position: 2
---

# 安裝

Bilup 免費開源。沒有需要購買的東西，網頁版也無需安裝。你可以用三種方式使用 Bilup：在瀏覽器裡、作為桌面應用程式，或者透過打包器把單一專案建置成獨立版本。

## 在網頁上使用 Bilup

在目前版本的瀏覽器中開啟 [com.bilup.org](https://com.bilup.org/)。這個站點是社群應用程式，它的編輯器位於 [com.bilup.org/editor.html](https://com.bilup.org/editor.html)。兩者載入同一個建置，所以在創作和瀏覽之間切換不需要另開一個程式。

建立或編輯專案、從磁碟開啟 `.sb3`、把專案儲存回磁碟、使用內建擴充功能、打包專案，都不需要帳戶。

## 哪些操作需要帳戶

Bilup Accounts 是站點社群部分的登入方式。它與 Scratch 帳戶互相獨立。

| 操作 | 需要 Bilup Accounts 帳戶 |
| --- | --- |
| 建立和編輯專案 | 不需要 |
| 在電腦上開啟和儲存 `.sb3` 檔案 | 不需要 |
| 使用編譯器、外掛、主題和內建擴充功能 | 不需要 |
| 打包專案 | 不需要 |
| 把專案儲存到 Bilup | 需要 |
| 發佈和分享專案 | 需要 |
| 追蹤使用者、留言和接收通知 | 需要 |
| 錢包、每日獎勵和裝飾品 | 需要 |
| 在裝置間同步設定 | 需要 |

登入後還會啟用 **儲存到 Bilup（Save to Bilup）**；把專案上傳到那裡並不等於發佈。分享是專案頁面上的另一個步驟。見[專案管理](/editor/project-management)。

## 桌面應用程式

桌面應用程式在 Electron 視窗裡執行同一個編輯器。它增加了對 `.sb3`、`.sb2` 和 `.sb` 檔案的原生處理、多個編輯器視窗、為離線使用而打包的庫和擴充功能、內建打包器、當機回報和更新檢查。

目前版本是 **2.1.2**。可以從 [desktop.bilup.org](https://desktop.bilup.org/) 或 [github.com/Bilup/desktop/releases](https://github.com/Bilup/desktop/releases) 下載。

| 平台 | 安裝包 |
| --- | --- |
| Windows 10 及更高版本 | NSIS 安裝程式、可攜版執行檔、Microsoft Store（AppX） |
| macOS | 適用於 Apple Silicon 和 Intel 的通用 DMG、Mac App Store |
| Linux | Debian 套件（`.deb`）、AppImage、`tar.gz`、Snap |

桌面應用程式是可選的。每一項核心編輯功能在網頁上都能用，專案以一般 `.sb3` 檔案在兩邊之間移動。

## 打包專案

[Bilup 打包器](https://packager.bilup.org/)把一個專案建置成可以分發的東西：HTML 檔案或 zip，或者適用於 Windows、macOS、Linux 的桌面應用程式。它是為你自己的專案準備的建置工具，不是 Bilup 本身的安裝程式。

在 **檔案（File）** 中，然後 **打包專案（Package project）**（`Ctrl+P`）把目前專案在打包器中開啟，或者在打包器站點上傳一個 `.sb3`。打包器有自己的執行時選項，包括動態調整舞臺大小、自訂載入畫面、程式碼保護，以及自訂圖示和名稱。見[打包器概覽](/packager/overview)。

## 瀏覽器需求

Bilup 可以在目前版本的 Chrome、Edge、Firefox 和 Safari 中執行。它需要 JavaScript、用於舞臺渲染器的 WebGL，以及用於音效的 Web Audio API。

如果舞臺一直空白，或者編輯器提示 WebGL 無法使用，請檢查瀏覽器設定裡是否啟用了硬體加速和 WebGL。更新顯示卡驅動程式或換一個瀏覽器通常就能解決。

## 下一步

- [快速開始](/getting-started/quick-start)：建置你的第一個專案。
- [編輯器導覽](/getting-started/editor-tour)：了解介面。

## 另見

- [打包器概覽](/packager/overview)
- [專案管理](/editor/project-management)
- [設定](/editor/settings)
