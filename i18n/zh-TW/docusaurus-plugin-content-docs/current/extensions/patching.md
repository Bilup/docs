---
title: 補丁
sidebar_position: 3
---

# 補丁

**補丁**把原始 JavaScript 放進積木裡。專案編譯時，積木中的程式碼被拼接進編譯後的指令碼，並在那裡執行。這個擴充功能以 id `patching` 與編輯器捆綁。

從**新增擴充功能**載入它並選擇**補丁**。

:::warning
補丁被標記為與 Scratch 不相容。使用它的專案無法上傳到 Scratch 網站。
:::

## 積木

三個積木形狀相同，只在如何處理結果上不同。

### js `[code]` — 回報積木

```scratch
(js [1 * 3])
```

把程式碼當作表示式求值並回報值。預設是 `1 * 3`，回報 `3`。

### js `[code]` — 布林積木

```scratch
<js [1 === 1]>
```

把程式碼當作表示式求值，並把結果當作真/假值。預設是 `1 === 1`。

### js `[code]` — 指令積木

```scratch
js [console.log("hello")]
```

把程式碼當作語句執行，用於產生副作用。預設會把 `hello` 輸出到瀏覽器主控臺。

回報積木和布林積木形式裡只寫一個表示式。指令形式接受語句，所以用分號分隔的多條語句在這裡可以用。

## 它需要編譯器

這些積木只在編譯輸出中工作。每個積木都附帶一個總是丟擲 `Patching blocks require the compiler` 的函式，而編譯器會用你的程式碼替換這個積木。關閉編譯器時就沒有東西來替換它，積木會在執行時失敗。

編譯器預設開啟。如果某個專案的補丁積木突然丟擲這條訊息，檢查設定裡是不是把編譯關掉了；見[停用編譯器](/advanced/disable-compiler)和 [JavaScript 與編譯器](/advanced/javascript)。

## 安全

:::warning
補丁以與頁面其餘部分相同的許可權執行你放進積木裡的任何 JavaScript。
:::

- 程式碼可以讀取和更改專案能碰的任何東西，包括 VM、專案資料和網路請求。
- 語法錯誤或丟擲的異常會破壞它被插入的那條編譯執行緒，而不只是那一個積木。
- 你開啟含有補丁積木的專案時會額外彈出警告：*“This project contains JavaScript patching blocks.”* 對話方塊會說明這段程式碼對 Bilup 有完全存取許可權，可能竊取你的登入工作階段或接管你的帳號。只有在你親自編寫或檢查過這個專案時才繼續。

把補丁積木當作貼上到瀏覽器主控臺裡的程式碼。如果你不會把某個字串貼上到那裡，就不要把它放進積木。

## 安全用法

補丁適合快速實驗和小型單行程式碼：記錄一個值、讀取一個全域變數，或者在除錯時呼叫瀏覽器 API。它不適合用來搭建專案邏輯，因為程式碼對積木編輯器不可見、無法翻譯，也不受任何檢查。

如果你需要結構化、能參與編譯專案的 JavaScript，帶有積木定義和正規輸入，請改用[編譯擴充功能](/building-extensions/compiled/overview)。[舊式補丁方式](/building-extensions/compiled/patching)頁面介紹了編譯器支援的 JavaScript 通常怎麼寫。

## 另請參閱

- [JavaScript 與編譯器](/advanced/javascript)
- [停用編譯器](/advanced/disable-compiler)
- [Bilup 積木](/extensions/bilup-blocks)
- [自訂擴充功能](/extensions/custom-extension)
