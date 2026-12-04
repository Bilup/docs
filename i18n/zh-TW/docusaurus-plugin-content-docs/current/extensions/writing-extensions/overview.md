---
title: 為擴充功能庫編寫擴充功能
sidebar_position: 1
---

# 為擴充功能庫編寫擴充功能

本系列從空檔案開始，一路做到向 [Bilup 擴充功能庫](https://extensions.bilup.org/) 提交拉取請求。每一頁只加一塊內容，並以一個能在編輯器裡試的點結束，所以請按順序閱讀。

這個擴充功能叫 **時間工具**（Time Kit）。它加三個積木：回報日期和時間，以及回答幾個關於時間段的問題。它很小，但用到的部件和擴充功能庫裡的大型擴充功能一樣：檔案頭、帶選單的積木、翻譯、封面圖，以及倉庫的自動檢查。

擴充功能庫是經過篩選的，所以發佈本身就是工作的一部分。[提交擴充功能](/extensions/push-rules)彙整了規則，倉庫裡的 `CONTRIBUTING.md` 才是權威；兩者不一致時，以倉庫為準。

## 開始之前

- **JavaScript。** 你應該熟悉函式、類別、物件和陣列，並且分得清 `"1"`（字串）和 `1`（數字）。本系列不教這門語言。
- **Node.js 20 或更新版本，以及 git。** 擴充功能庫倉庫的開發伺服器跑在 Node.js 上，提交走的是 git 拉取請求。
- **編輯器和主控台。** 開啟[編輯器](https://com.bilup.org/editor)，學會開啟開發者主控台；擴充功能的大多數問題只會在那裡顯示。
- **一個 Scratch 個人主頁**，如果你希望檔案頭裡的名字能連到某個地方。檔案頭裡的連結必須指向 `scratch.mit.edu`。

## 你會做出什麼

到最後一頁，你會在 [Bilup/extensions](https://github.com/Bilup/extensions) 倉庫的一份副本裡得到這些檔案：

| 檔案 | 用途 |
| --- | --- |
| `extensions/<your-name>/timekit.js` | 擴充功能本體 |
| `images/<your-name>/timekit.svg` | 擴充功能庫用的封面圖 |
| `extensions/extensions.json` | 註冊這個擴充功能的一行 |
| `translations/extension-metadata.json` | 擴充功能庫頁面上顯示的中文名稱和描述 |
| `translations/extension-runtime.json` | 積木和選單的中文文字 |
| `docs/<your-name>/timekit.md` | 擴充功能庫網站上的說明頁，選用 |

## 系列目錄

| 頁面 | 內容 |
| --- | --- |
| [設定開發伺服器](/extensions/writing-extensions/set-up) | 複製倉庫、執行伺服器、把擴充功能載入編輯器 |
| [擴充功能檔案](/extensions/writing-extensions/first-blocks) | 檔案頭、包裝函式、`getInfo()` 和第一個積木 |
| [參數與選單](/extensions/writing-extensions/inputs-and-menus) | 輸入、下拉選單，以及積木實際收到的值 |
| [翻譯](/extensions/writing-extensions/translations) | `Scratch.translate()` 和擴充功能庫讀取的翻譯檔案 |
| [封面圖](/extensions/writing-extensions/cover-image) | 尺寸、格式和署名規則 |
| [註冊與檢查](/extensions/writing-extensions/checks) | `extensions.json`、校驗、Lint 和格式化 |
| [發起拉取請求](/extensions/writing-extensions/publishing) | 稽核、合併，以及之後會發生什麼 |

## 先知道一件事

擴充功能庫裡的擴充功能以**非沙箱**方式執行：程式碼和編輯器共用一個頁面，而不是跑在隔離的框架裡。正是這一點讓積木能全速執行，也正是稽核嚴格的原因。你的積木不能拋錯，必須回傳合法的值，而且絕不能卡在迴圈裡。[非沙箱擴充功能](/building-extensions/unsandboxed)完整說明了這些責任。

如果你只是想在專案裡用自己寫的積木，那完全不必發佈任何東西。[分享你的擴充功能](/building-extensions/share)介紹了其他做法，包括[打包器](/packager/overview)。

## 下一步

從[設定開發伺服器](/extensions/writing-extensions/set-up)開始。
