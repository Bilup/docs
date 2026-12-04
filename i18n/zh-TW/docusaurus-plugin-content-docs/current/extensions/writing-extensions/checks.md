---
title: 註冊與檢查
sidebar_position: 7
---

# 註冊與檢查

擴充功能能在編輯器裡跑，有封面圖，也知道中文了。在進入稽核之前，它還要在倉庫裡註冊，並通過拉取請求上會跑的同一套檢查。

## 註冊擴充功能

把它的路徑加到 `extensions/extensions.json`，不要帶 `extensions/` 前綴，也不要帶 `.js`：

```json
[
  // This file supports comments
  "your-name/timekit"
]
```

這個清單同時決定擴充功能庫裡的順序，所以把你的擴充功能放在相關擴充功能旁邊，而不是一長串清單的末尾。檔案裡已經有別的條目；加入你的那一行，不要取代整個檔案。

註冊做兩件事：把擴充功能放到擴充功能庫網站上，並開啟下面說的檔案頭校驗。沒註冊的擴充功能仍然由開發伺服器提供，這就是你之前就能測試它的原因。

## 校驗

```bash
npm run validate
```

校驗會讀取每個已註冊的擴充功能和每一張圖片，檢查：

| 檢查項 | 失敗時的訊息 |
| --- | --- |
| 檔案頭存在且完整 | `Missing // ID:`、`Missing // Name:`、`Missing // Description:`、`Missing // License:` |
| 描述以 `.`、`!` 或 `?` 結尾 | `Description is missing punctuation: ...` |
| 授權是真實的 SPDX 識別符號 | `... is not a valid SPDX license` |
| `By` 和 `Original` 的連結指向 Scratch | `Link for Your Name does not point to a Scratch user` |
| 圖片正好是 2:1 | `Aspect ratio must be exactly 2, but found ...` |
| SVG 不含 `<text>` 元素 | `SVG must not contain <text> elements` |

這些訊息會指出檔名，所以失敗通常只需要改一行。校驗必須通過，它不是警告。

## Lint

```bash
npm run lint
```

Lint 抓 JavaScript 錯誤，以及讓擴充功能庫中的擴充功能保持安全的一些專門規則。你最可能遇到的幾條：

| 訊息 | 該怎麼做 |
| --- | --- |
| `All extension code must be within (function (Scratch) { ... })(Scratch);` | 把宣告移進包裝函式 |
| `Use Scratch.fetch() instead of fetch()` | 取代這個呼叫；非沙箱擴充功能存取網路必須請求許可 |
| `Use Scratch.fetch() instead of XMLHttpRequest` | 同上，只是針對更舊的 API |
| `Use Scratch.vm instead of window.vm` | 兩者都能用，但前者是受支援的寫法 |
| `eval`、`new Function` 和 `javascript:` URL | 完全不允許；它們會執行不受信任的程式碼 |
| `x ??= y syntax is too new` / `Object.hasOwn(...) is too new` | 換成舊寫法 `x = x ?? y` 和 `Object.prototype.hasOwnProperty.call(...)` |
| `Async function has no 'await' expression` | 去掉 `async`；在積木裡回傳 Promise 和回傳值的行為差別很大 |

有理由時可以用註解關掉某條規則，但稽核會追問原因。改程式碼通常比解釋例外更省事。

## 格式化

```bash
npm run format
```

它會在整個倉庫上執行 Prettier，讓你的檔案符合統一風格。在最後一次改程式碼之後執行它，然後重新跑 `npm run validate` 和 `npm run lint`，因為格式化會挪動程式碼。只格式化自己的檔案可以這樣：

```bash
npx prettier --write extensions/your-name/timekit.js
```

## 選用：說明頁

如果積木需要比標籤更多的說明，在 `docs/your-name/timekit.md` 加一個 markdown 頁面，並把 `getInfo()` 裡的 `docsURI` 指向 `https://extensions.bilup.org/your-name/timekit`。擴充功能庫會用 [scratchblocks](https://scratchblocks.github.io/) 呈現它。大多數擴充功能不需要；積木本身說得清楚就跳過。

## 再測一次

檢查判斷不了積木的行為好不好，所以載入建置後的版本，把這份清單走一遍：

- 每個積木都回傳標籤承諾的東西，包括午夜和中午。
- 每個選單裡都能拖入報告積木，而且積木不會因此出錯。
- 積木在 `repeat` 迴圈裡能正常運作，也不會拖慢專案。
- 儲存專案、重新整理頁面、重新開啟，積木和選項都還在。
- 主控台沒有錯誤。
- 編輯器語言為中文時顯示中文標籤，且文字沒有溢出積木。

## 下一步

一切都通過了，去[發起拉取請求](/extensions/writing-extensions/publishing)。
