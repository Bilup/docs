---
title: 簡介
sidebar_position: 1
---

# 簡介

Bilup 是基於 TurboWarp 的 Scratch 修改版，而 TurboWarp 本身是 Scratch 3 的分支。專案使用與 Scratch 相同的積木、角色、造型、音效和舞臺，以及相同的 `.sb3` 檔案格式。在這個基礎上，Bilup 加入了編譯器、編輯器工具和社群平台。

編輯器和社群站點是同一個應用程式：[com.bilup.org](https://com.bilup.org/)。你可以直接開啟它開始創作，不需要帳戶，也沒有東西要安裝。只有在線上部分才需要帳戶：發佈、追蹤以及其他社群功能。

## Bilup 加了什麼

- **一個編譯器。** 積木會被翻譯成 JavaScript，因此大多數專案比標準 Scratch 解譯器執行得更快。如果要對比行為，見[停用編譯器](/advanced/disable-compiler)。
- **對執行時的控制。** 你可以把影格率提高到 30 FPS 以上，並用自訂尺寸替換 480x360 的舞臺。見[自訂 FPS](/advanced/custom-fps)和[自訂舞臺大小](/advanced/custom-stage-size)。
- **主題與外掛。** 內建淺色、深色、午夜和高對比度主題，完全自訂主題，以及帶獨立設定頁面的半透明 **磨砂玻璃（Frosted Glass）** 主題。外掛會改變編輯器和播放器的行為。見[主題](/editor/themes)和[外掛](/editor/addons)。
- **完整的中文本地化。** 編輯器介面和這些文件提供簡體中文（zh-CN）、繁體中文（zh-TW）以及英文版本。
- **即時協作。** 多人可以同時編輯同一個專案，帶線上狀態、游標和聊天。它使用 WebRTC 加信令伺服器；預設是公開伺服器，連線設定裡有一個 **對等端主機（Peer host）** 欄位，學校或實驗室可以指向自己的伺服器。見[即時協作](/editor/collaboration)。
- **Git 版本控制。** 每個專案都可以自帶倉庫，包括歷史、分支、差異和遠端。倉庫可以透過 Bilup Accounts Git 託管在 [git.bilup.org](https://git.bilup.org/)，也可以放在任何通用 Git 遠端。見[Git](/editor/git)。
- **一個擴充功能畫廊。** 內建擴充功能如畫筆、音樂和 Bilup 積木，還有來自 [extensions.bilup.org](https://extensions.bilup.org/) 的社群擴充功能，你可以在編輯器裡直接瀏覽。見[擴充功能概覽](/extensions/overview)。
- **一個打包器。** 它把一個專案變成獨立的網頁或桌面應用程式。見[打包器](/packager/overview)。
- **一個桌面應用程式。** 同一個編輯器，帶原生檔案處理、多視窗、離線庫、內建打包器和自動更新。見[安裝](/getting-started/installation)。
- **編輯器工具。** 偵錯器、[還原點](/editor/restore-points)和自動儲存、變數管理器、查詢欄，以及工作區書籤。**工具（Tools）** 選單裡還有 **效能分析器（Performance Profiler）**、**專案資源管理器（Project Assets Manager）**、**簡單專案分析器（Simple Project Analyzer）** 和一個 **待辦（ToDo）** 清單。這些是外掛；見[外掛](/editor/addons)。
- **Bilup Nova。** 可選的 AI 輔助：你連上自己從受支援服務商取得的 API 金鑰，用它協助編輯積木，並產生簡單的背景和角色外觀。功能集在 [Bilup 官方網站](https://www.bilup.org/)有介紹。

## Bilup Accounts

Bilup Accounts 是整個站點使用的登入方式。登入後可以啟用 **儲存到 Bilup（Save to Bilup）** 和發佈、追蹤其他使用者、通知、帶每日獎勵和裝飾品的錢包，以及在裝置間同步編輯器設定。它與 Scratch 帳戶互相獨立。建置、執行專案或在本地儲存 `.sb3` 檔案都不需要它。見[專案管理](/editor/project-management)。

## 這份文件寫給誰

這份文件面向三類讀者：

- 如果你是**從 Scratch 過來**，你熟悉的一切仍然適用。請從[從 Scratch 遷移](/getting-started/migrating-from-scratch)和[快速開始](/getting-started/quick-start)開始。
- 如果你是**從 TurboWarp 過來**，編輯器會讓你感到熟悉；[從 TurboWarp 遷移](/getting-started/migrating-from-turbowarp)介紹 Bilup 加了什麼、改變了什麼。
- 如果你是**進階使用者或開發者**，Bilup 透過 JavaScript、自訂擴充功能和一套有文件的 API 開放執行時。見 [JavaScript](/advanced/javascript)、[建置擴充功能](/building-extensions/introduction)和 [API 參考](/api-reference/overview)。

## 下一步

- [安裝](/getting-started/installation)：在網頁、桌面應用程式或透過打包器使用 Bilup。
- [快速開始](/getting-started/quick-start)：建置第一個專案。
- [編輯器導覽](/getting-started/editor-tour)：了解各部位在哪裡。

## 另見

- [編輯器介面](/editor/interface)
- [從 Scratch 遷移](/getting-started/migrating-from-scratch)
- [從 TurboWarp 遷移](/getting-started/migrating-from-turbowarp)
