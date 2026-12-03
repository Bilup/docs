---
title: 沙箱是什麼
sidebar_position: 5
---

# 沙箱是什麼

自訂擴充功能分兩種：**沙箱**和**非沙箱**。到目前為止我們用的都是沙箱。本頁解釋這意味著什麼，以及為什麼你通常會更想要另一種。

## 沙箱

在 Bilup 裡，沙箱是一個 `<iframe>`。沙箱擴充功能執行在一個跨來源 iframe 中，它搆不到編輯器和 VM 所在的主頁面。它被隔離在自己的世界裡。

這個 iframe 是用 `sandbox="allow-scripts"` 建立的，並從 `blob:` URL 載入，所以它的來源是不透明的，和 `com.bilup.org` 不同。它還帶著一份權限原則，拒絕攝影機、麥克風、定位、MIDI、USB、螢幕擷取、全螢幕，以及 `tw-iframe-extension-worker.js` 裡列出的其他裝置功能。

這種隔離意味著沙箱擴充功能：

- 無法存取 Bilup 內部（VM、執行階段、渲染器）
- 無法讀取任何沒透過參數傳給它的專案內容，包括變數
- 無法直接和角色互動
- 無法使用攝影機、麥克風或定位，因為 iframe 不被允許請求它們

它仍然可以：

- 呼叫大多數公開的 Web API，受 [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 約束
- 使用很多不需要頁面存取權限的瀏覽器 API，比如 [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)
- 透過網路發起請求：`Scratch.fetch` 和普通的 `fetch` 都能用，因為沙箱擴充功能預設就被信任可以用網路

其他一些 Scratch 改版把擴充功能沙箱放在 `Worker` 裡。Bilup 用的是 iframe，因為它是跨來源的（更安全），而且能暴露更多 Web API。

## 最大的限制

沙箱積木每執行一次，指令至少會暫停一幀，不管這個積木多簡單。「執行時不重新整理畫面」和加速模式都改變不了這一點；這個等待無法避免，因為每次呼叫都得跨過 iframe 的邊界。

這種每個積木一幀的開銷，讓沙箱擴充功能在迴圈裡跑的場合幾乎沒什麼用，這也正是非沙箱擴充功能存在的原因。

## 非沙箱擴充功能

非沙箱擴充功能不在 iframe 裡執行。它作為 `<script>` 標籤載入，和 Bilup 本身執行在同一個頁面裡。所以它：

- **可以**存取 Bilup 內部
- **可以**讀取專案的任何內容，包括變數
- **可以**直接和任何角色互動

而且關鍵在於，執行它的積木是瞬間的。沒有強制的單幀延遲。

代價是信任和責任：因為非沙箱程式碼能做頁面能做的任何事，Bilup 只在特定條件下才以非沙箱方式執行它，而你也要接受一些額外規則。這是[下一頁](/building-extensions/unsandboxed)的主題。

## 練習

1. 用一個什麼都不做的 `COMMAND` 積木載入一個沙箱擴充功能（就像你一直以來那樣）。在一個空專案裡，把它放進 `repeat (10)` 裡，再套四層。注意即便這些積木什麼都不做，迴圈也要花超過一秒。
2. 把這些積木換成 `set my variable to 0`。迴圈現在瞬間就跑完了。非沙箱擴充功能的積木就是這麼表現的。
3. 在沙箱擴充功能裡寫 `console.log(window.origin)`。把它和主頁面主控台裡輸入的 `window.origin` 比較一下。它們不一樣，因為沙箱是另一個來源。

## 下一步

對大多數用途來說非沙箱擴充功能明顯更好，所以[我們來寫一個](/building-extensions/unsandboxed)。
