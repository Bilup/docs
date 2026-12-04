---
title: 離線打包器
sidebar_position: 6
slug: /packager/offline
---

# 離線打包器

[Bilup 打包器](/packager/overview) 完全在你的瀏覽器中執行，也有幾種方式可以在沒有網路連線的情況下執行它，這在網路封鎖 `com.bilup.org` 或你離線時很有用。

大型執行環境資源（用於原生建置的 Electron、NW.js 和 WKWebView 執行檔）**不會**捆綁進打包器。某個輸出格式需要它們時會單獨下載，打包器在首次下載後快取它們，所以你只會取得每個一次。即使在 `com.bilup.org` 被封鎖的地方，這些下載通常仍能運作。

## 獨立 HTML 建置

要完全離線使用，請下載打包器本身的獨立副本：

1. 前往 [github.com/Bilup/packager/releases](https://github.com/Bilup/packager/releases)。
2. 在最新版本的 Assets 下，下載獨立 HTML 檔案（檔名包含 `standalone`）。
3. 在瀏覽器中開啟那個 HTML 檔案。

這個檔案沒有更新檢查器，所以想要更新時請自己查看更新的版本。

## 可安裝的 Web 應用程式

[packager.bilup.org](https://packager.bilup.org/) 是一個 Web 應用程式，在你載入一次之後會盡量繼續離線工作。這是實驗性的，所以不要為重要的事情依賴它；要保證離線可用，請優先使用獨立 HTML 建置。

## 另請參閱

- [打包器概覽](/packager/overview)
