---
title: 編譯擴充功能概覽
sidebar_position: 1
---

# 編譯擴充功能

Bilup 不逐個積木地直譯專案。它把專案**編譯**：積木被轉換成 JavaScript，由瀏覽器以原生速度執行。普通擴充功能積木是編譯後的程式碼所呼叫的函式，對大多數情況來說足夠快，但仍然是一次直譯器風格的呼叫。

編譯擴充功能更進一步。它告訴編譯器如何把你的積木*內聯*轉換成 JavaScript，因此完全不會呼叫你的函式。對於數學積木，這就是「呼叫擴充功能並傳回 `Math.pow(a, b)`」與直接把 `Math.pow(a, b)` 嵌入腳本的區別。

## 何時值得

只有當積木很小且執行很多次時，編譯它才有幫助：數學、字串處理和其他緊密迴圈操作。對於以實際工作為主的積木（網路請求、繪製、等待）它毫無作用，而且會增加複雜度。

在以下情況使用編譯積木：

- 操作開銷很低，但每一幀被呼叫數千次，並且在效能分析中能看到直譯器開銷。
- 你能把積木表示為一個簡短的 JavaScript 表示式。

當積木要做任何實質性的事情時、當你在做原型時，或者當額外複雜度不划算時，還是用[普通擴充功能](/building-extensions/introduction)。

## 要求

- 編譯擴充功能必須以[非沙箱](/building-extensions/unsandboxed)方式執行；它們使用 `Scratch.vm.exports`，而它只存在於主頁面中。
- 它們依賴 Bilup 的編譯器，因此在 Bilup 和[打包器](/packager/overview)中執行，但在原版 Scratch 中不行。
- 你總是要提供一個普通方法作為回退，這樣當編譯器關閉時（**Disable Compiler** 設定）或在不帶 Bilup 編譯器的任何環境中，積木仍然可用。

## 兩種做法

Bilup 在 `Scratch.vm.exports` 上提供兩個編譯器進入點：

- **`vm.exports.compiler.register(...)`** 是受支援的穩定方式。你為每個積木註冊一個傳回 JavaScript 原始碼字串的小 `compile` 函式。本節其餘部分講的就是它。
- **`vm.exports.i_will_not_ask_for_help_when_these_break()`** 為*舊的* TurboWarp 風格（修補編譯器的內部產生器）傳回一個相容墊片。它存在是為了讓較舊的編譯擴充功能繼續運作。這個名稱是一個字面警告：它不受支援，按約定沒有文件，並且可能在任何一個版本中失效。只用它來讓遺留擴充功能繼續執行；新的擴充功能用 `compiler.register` 撰寫。見[修補編譯器](/building-extensions/compiled/patching)。

## 開始使用

先讀[普通擴充功能開發](/building-extensions/introduction)；編譯積木仍然是一個普通積木，只是額外掛上了編譯器條目。然後繼續看[擴充功能結構](/building-extensions/compiled/structure)。
