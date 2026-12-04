---
title: 自訂擴充功能簡介
sidebar_position: 1
---

# 自訂擴充功能簡介

自訂擴充功能用 JavaScript 為 Bilup 新增積木。本教學從最簡單的擴充功能開始，一次講一個概念，逐步做到功能完整的擴充功能。請按順序閱讀各頁，完成練習後再繼續；每一頁都假設你已經理解了上一頁。

如果你只想使用既有的積木，那這些內容你都不需要。開啟編輯器，點選「新增擴充功能」按鈕（積木區左下角兩個積木旁邊的加號），再挑一個內建擴充功能。本教學是寫給想自己動手寫擴充功能的人的。

## 「擴充功能」可以指什麼

這個詞被用在幾種不同的東西上：

| | 能存取 Bilup 內部 | 能透過 URL 載入 |
|:-:|:-:|:-:|
| 內建擴充功能（畫筆、音樂等） | 是 | 否 |
| 沙箱自訂擴充功能 | 否 | 是 |
| 非沙箱自訂擴充功能 | 是 | 是 |

本頁只講**自訂**擴充功能（沙箱和非沙箱這兩類）。內建擴充功能用的是同一套積木描述格式，但它們被封裝進編輯器本體的建置產物裡，所以開發它們走的是另一套流程，需要接觸 [scratch-vm 原始碼](/contributing/project-structure)。[沙箱和非沙箱的差別](/building-extensions/sandbox)會在後面介紹。

來自 [extensions.bilup.org](https://extensions.bilup.org/) 的擴充功能庫中的擴充功能屬於非沙箱自訂擴充功能，所以這裡講的東西對它們同樣適用。

## 相容性

自訂擴充功能是 Bilup 的功能，繼承自 TurboWarp 一系。用到它們的專案無法上傳到 Scratch 網站。它們在 Bilup 編輯器裡正常運作，也可以用 [Bilup 打包器](/packager/overview)打包成獨立應用程式或網頁，打包器總是以非沙箱方式執行擴充功能。

## 前提條件

寫擴充功能需要會 JavaScript。如果你還分不清 `"1"`（字串）和 `1`（數字），先去學 JavaScript；否則擴充功能開發會非常吃力。本教學不教這門語言。

你還需要瀏覽器的開發者工具。通常在右鍵選單裡的「檢查」，或者在桌面應用程式裡按 Ctrl+Shift+I（macOS 上是 Option+Command+I）。不開啟主控台寫 JavaScript 很痛苦，而且你遇到的大部分問題只會在那裡顯示出來。

## 架設開發環境

載入正在開發的擴充功能有幾種方式。

### 從檔案或貼上的程式碼載入（最簡單）

在編輯器裡點「新增擴充功能」，捲到最底部，選擇「自訂擴充功能」。對話框可以讓你直接貼上 JavaScript，也可以選一個本機檔案。這種方式在任何只有文字編輯器的機器上都能用，但你每次改動都得重新貼上或重新選一次檔案。

### 本機 HTTP 伺服器（推薦）

本機 Web 伺服器讓 Bilup 能按 URL 抓取你的擴充功能，這樣改完之後只要重新載入頁面。如果你裝了 Python，那你已經有一個伺服器了：

```bash
cd path/to/your/extensions
python3 -m http.server 8080
```

它會把目前資料夾發佈在 `http://localhost:8080/`。在這個資料夾裡放一個叫 `hello-world.js` 的檔案，確認你能在瀏覽器裡開啟 [http://localhost:8080/hello-world.js](http://localhost:8080/hello-world.js)，再繼續往下看。

現在先用**不是 8000** 的埠。埠 8000 很特殊：它是 Bilup 信任、允許[非沙箱](/building-extensions/unsandboxed)執行的 URL 之一，隨之而來的是我們還沒準備好的額外責任。先從沙箱開始。

後面我們會介紹[專門為開發做的伺服器](/building-extensions/better-development-server)，但從最原始的設定起步能讓每個環節都看得見。

## 下一步

我們來[寫你的第一個擴充功能](/building-extensions/hello-world)。
