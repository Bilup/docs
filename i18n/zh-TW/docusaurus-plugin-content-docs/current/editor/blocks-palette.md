---
title: 積木區
sidebar_position: 8
---

積木區是 **程式碼（Code）** 標籤頁左側的一列。它包含你可以使用的所有積木，按分類分組，也是你搭建指令碼時積木的來源。把積木從積木區拖到[工作區](/editor/workspace)即可新增它。

## 分類及其顏色

每個分類有一種顏色，其積木繼承該顏色。下面的順序就是積木區使用的順序。

| 分類 | 顏色 | 說明 |
| --- | --- | --- |
| 動作（Motion） | `#4C97FF` | |
| 外觀（Looks） | `#9966FF` | |
| 音效（Sound） | `#CF63CF` | |
| 資源（Assets） | `#6E7A8A` | 僅 Bilup。在原始模式下隱藏。 |
| 事件（Events） | `#FFBF00` | |
| 控制（Control） | `#FFAB19` | |
| 偵測（Sensing） | `#5CB1D6` | |
| 運算（Operators） | `#59C059` | |
| 字串（Strings） | `#00A6A6` | 僅 Bilup，在原始模式下部分隱藏。 |
| 補丁（Patching） | `#9966FF` | 僅在你新增補丁擴充功能後出現。 |
| 變數（Variables） | `#FF8C1A` | 清單積木是略有不同的橘色，`#FF661A`。 |
| 自制積木（My Blocks） | `#FF6680` | |
| Bilup 積木（Bilup Blocks） | `#75C1C4` | `tw` 擴充功能。載入後成為第一個擴充功能分類。 |
| 擴充功能分類（Extension categories） | 因擴充功能而異 | 按載入順序新增在下方。 |

最左側邊緣的一條彩色圓點是目錄：點選一個圓點直接跳到該分類。

## 僅 Bilup 的分類

有四個分類在原始 Scratch 中沒有對應物：

- **資源** 包含專案自訂資源儲存的積木（`assets_load`、`assets_get`、`assets_set`、`assets_delete` 等），以及一個 **管理資源（Manage assets）** 按鈕。當 **僅原始相容積木（Vanilla Compatible Blocks Only）** 開啟時它會消失。
- **字串** 收集文字積木：`join`、`letter of`、`length`、`contains`，在 Bilup 側還有 `letters of`、`index of`、`replace`、`repeat`、`change case`、`trim` 和 `newline`。原始模式保留共有的那些，隱藏其餘。
- **補丁** 向編譯後的專案注入 JavaScript，可作為報告器、布林值或指令。它被標記為與 Scratch 不相容，只有在新增擴充功能後才存在。
- **Bilup 積木** 是 `tw` 擴充功能，在積木區中以分類名 **Bilup** 顯示。它開啟時有兩個報告器，**is compiled?** 和 **is Bilup?**，然後是該分類的其餘積木。

**變數** 還容納 **建立變數（Make a Variable）** 和 **建立清單（Make a List）** 按鈕（參見[變數和清單](/editor/variables)），**自制積木** 則容納用於[自制積木](/editor/custom-blocks)的 **製作積木（Make a Block）**。

## 擴充功能分類

積木區左下角的 **新增擴充功能（Add Extension）** 開啟[擴充功能庫](/extensions/overview)。新增擴充功能會把它的分類附加到積木區底部。需要硬體的擴充功能還會新增一個用於連線裝置的狀態按鈕，基於攝影機的擴充功能在第一次執行時會請求權限。

該庫還提供 **自訂擴充功能（Custom Extension）**、**自訂擴充功能庫（Custom Extension Gallery）** 和 `gallery` 項目，後者從編輯器內部開啟 Bilup 擴充功能庫。擴充功能庫中的擴充功能由社群貢獻，並以非沙箱方式載入，因此載入前該庫會顯示警告。擴充功能庫目錄在 [extensions.bilup.org](https://extensions.bilup.org/) 列出目前擴充功能。

被標記為與 Scratch 不相容的擴充功能，包括 Bilup 積木和補丁，在載入前會顯示提示，並且不會在 scratch.mit.edu 上執行。

## 搜尋積木區

積木區底部的放大鏡按鈕在工作區上方開啟[查詢欄](/editor/find-bar)。在那裡輸入積木名稱的一部分，該列會列出每個分類中的匹配積木，以及變數、清單和自制積木。`Ctrl+F` 直接開啟它，`F3` 和 `Shift+F3` 在結果之間切換。

查詢欄還有區分大小寫開關、正規表示式模式，以及用於有很多角色的專案的 **搜尋所有角色（Search all sprites）** 選項。

## 改變積木區的行為

幾個[外掛](/editor/addons)會改變積木區：

| 外掛 | 效果 |
| --- | --- |
| 自動隱藏積木區（Auto-hiding block palette） | 在你懸停之前隱藏積木區，帶一個保持開啟的鎖和分類點選模式。 |
| 兩欄分類選單（Two-column category menu） | 把分類列表分成積木區頂部的兩欄，Scratch 2.0 風格。 |
| 積木區分類圖示（Block palette category icons） | 在每個分類的彩色圓圈內繪製圖示。 |
| 積木固定（Block Pinning） | 將常用積木固定到工具箱頂部。 |

你也可以拖動積木區的右邊緣來改變其寬度。自動隱藏外掛開啟時，由它控制積木區。

## 改變積木區的設定

| 設定 | 效果 |
| --- | --- |
| **僅原始相容積木** | 隱藏原始 Scratch 無法執行的積木：`return` 積木、switch/case 積木、額外的字串積木和整個資源分類。可擴充運算子保留，因為它們以原始相容的方式儲存。 |
| **取消積木區裁剪（Unclip Block Palette）** | 懸停積木區時，比積木區寬的積木會溢出邊緣，而不是被截斷。 |
| **隱藏擴充功能按鈕（Hide Extension Button）** | 移除新增擴充功能按鈕。 |
| **隱藏可擴充運算子箭頭（Hide Extendable Operator Arrows）** | 隱藏 `+`、`and`、`or` 和 `join` 上新增或移除輸入的箭頭。右鍵點選積木仍然有效。 |
| **積木延遲載入（Block Lazy Loading）** | 僅繪製視口附近的積木，讓大型專案保持回應。 |

## 另請參閱

- [積木概覽](/blocks/overview)
- [積木工作區](/editor/workspace)
- [自制積木](/editor/custom-blocks)和[變數和清單](/editor/variables)
- [擴充功能概覽](/extensions/overview)和[Bilup 積木](/extensions/bilup-blocks)
