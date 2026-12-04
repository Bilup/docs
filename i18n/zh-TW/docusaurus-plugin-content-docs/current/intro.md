---
slug: /
title: Bilup 文件
hide_table_of_contents: true
---

# Bilup 文件

Bilup 是基於 TurboWarp 建構的 Scratch 修改版。它保留 Scratch 編輯器，並加入一個把積木編譯成 JavaScript 的編譯器、大量外掛與主題、專案打包器、偵錯器、Git 版本控制、即時協作，以及附帳戶的社群站點。

編輯器和社群出自同一個建構。你可以在瀏覽器裡完整使用 Bilup：[com.bilup.org](https://com.bilup.org/)，不需要帳戶，也不需要安裝；當你要發佈專案、追蹤他人、在裝置間同步設定時，用 Bilup Accounts 登入。

## 從這裡開始

- [簡介](/getting-started/introduction) — Bilup 是什麼，寫給誰看。
- [安裝](/getting-started/installation) — 網頁、桌面應用程式，或打包建置。
- [快速開始](/getting-started/quick-start) — 建置並執行第一個專案。
- [編輯器導覽](/getting-started/editor-tour) — 編輯器的每個區域，並附上對應參考頁面的連結。

## 從 Scratch 或 TurboWarp 過來

- [從 Scratch 遷移](/getting-started/migrating-from-scratch) — 哪些保持不變，哪些是新增的。
- [從 TurboWarp 遷移](/getting-started/migrating-from-turbowarp) — Bilup 在 TurboWarp 之上加了什麼。

## 編輯器

[編輯器參考](/editor/interface)介紹介面、[選單列](/editor/menu-bar)、[工作區](/editor/workspace)、[積木區](/editor/blocks-palette)、[角色](/editor/sprites)、[造型](/editor/costumes)、[音效](/editor/sounds)和[舞臺](/editor/stage)。本節其餘內容介紹原生 Scratch 沒有的功能：[設定](/editor/settings)、[主題](/editor/themes)、[外掛](/editor/addons)、[自訂積木](/editor/custom-blocks)、[Git](/editor/git)、[即時協作](/editor/collaboration)、[偵錯器](/editor/debugger)、[書籤](/editor/bookmarks)、[變數管理器](/editor/variable-manager)和[打包](/editor/packaging)。

## 積木

[積木概覽](/blocks/overview)說明積木形狀、積木區，以及各分類對應哪個頁面。每個分類都有自己的參考頁：[運動](/blocks/motion)、[外觀](/blocks/looks)、[音效](/blocks/sound)、[事件](/blocks/events)、[控制](/blocks/control)、[偵測](/blocks/sensing)、[運算](/blocks/operators)、[變數與清單](/blocks/variables)和[自製積木](/blocks/my-blocks)。原生 Scratch 沒有的積木彙整在 [Bilup 額外積木](/blocks/bilup-extras)。

## 擴充功能

[擴充功能概覽](/extensions/overview)介紹載入、沙箱和內建庫。個別頁面分別介紹[畫筆](/extensions/pen)、[音樂](/extensions/music)、[影片偵測](/extensions/video-sensing)、[文字朗讀](/extensions/text-to-speech)、[翻譯](/extensions/translate)、硬體擴充功能、[Bilup 積木](/extensions/bilup-blocks)、[補丁](/extensions/patching)和[自訂擴充功能](/extensions/custom-extension)。

## 進階

[進階](/advanced/javascript)彙整改變專案執行方式的設定與執行時選項：[自訂 FPS](/advanced/custom-fps)、[插值](/advanced/interpolation)、[高質量畫筆](/advanced/high-quality-pen)、[自訂舞臺大小](/advanced/custom-stage-size)、[無限分身](/advanced/infinite-clones)、[移除圍欄](/advanced/remove-fencing)、[移除雜項限制](/advanced/remove-limits)、[防卡死計時器](/advanced/warp-timer)和[停用編譯器](/advanced/disable-compiler)。它也介紹[雲端變數](/advanced/cloud-variables)、[嵌入](/advanced/embedding)、[URL 引數](/advanced/url-parameters)和 [CORS](/advanced/cors)。

## 打包器

[打包器概覽](/packager/overview)把一個專案變成獨立的 HTML 頁面、Electron 應用程式、NW.js 應用程式或 WKWebView 套件，既可以在 [packager.bilup.org](https://packager.bilup.org/) 使用，也可以在編輯器裡透過 **檔案（File） → 打包專案（Package project）** 使用。

## 建置擴充功能

[建置擴充功能](/building-extensions/introduction)是開發者指南：積木註冊、輸入、帽子積木、非同步積木、沙箱與非沙箱擴充功能，以及相容性和分享規則。

## API 與內部實作

[API 參考](/api-reference/overview)記錄虛擬機器、執行時、執行緒，以及擴充功能、外掛和 GUI 的 API。[內部實作](/internals/overview)說明架構、容器、狀態和主題，寫給修改 Bilup 本身的人。

## 相關站點

- [Bilup 編輯器與社群](https://com.bilup.org/)
- [打包器](https://packager.bilup.org/)
- [桌面應用程式](https://desktop.bilup.org/)
- [擴充功能畫廊](https://extensions.bilup.org/)
- [官方網站](https://www.bilup.org/)
- [GitHub 上的 Bilup](https://github.com/Bilup)
- [GitHub 上的本文件](https://github.com/Bilup/docs)

Bilup 自身的修改部分以 GPL-3.0 免費開源，與 Scratch Team 或 MIT 沒有隸屬關係。有疑問可以寄到 support@bilup.org。
