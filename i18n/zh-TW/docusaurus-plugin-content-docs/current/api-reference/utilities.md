---
title: 實用工具
sidebar_position: 9
---

`scratch-vm/src/util/` 存放引擎到處使用的小型輔助模組。擴充功能作者最常需要 `Cast`；其餘在你
直接操作 VM 時很方便。`Cast` 作為 `Scratch.Cast` 暴露給擴充功能（見
[擴充功能 API](/api-reference/extension-api)）。

## Cast

`util/cast.js` 按 Scratch 積木的方式轉換值。Scratch 是鬆散型別的，所以一個期望數字的積木必須
接受 `"5"`、`true` 或 `"apple"` 並表現可預測。始終用 `Cast` 而不是裸的 JavaScript 轉換來強制
轉換輸入，這樣你的積木與 Scratch 的規則完全一致。

- `Cast.toNumber(value)`：轉成數字，非數字輸入和 `NaN` 都當作 `0`。
- `Cast.toBoolean(value)`：按 Scratch 的規則轉成布林值（字串 `""`、`"0"` 和 `"false"` —— 最後
  一個不區分大小寫 —— 都是假）。
- `Cast.toString(value)`：轉成字串。
- `Cast.compare(v1, v2)`：Scratch 的比較。傳回負數、`0` 或正數，兩邊看起來都像數字時按數字比較，
  否則不區分大小寫比較。
- `Cast.toListIndex(index, length, acceptAll)`：把 Scratch 清單索引（包括 `"last"`、`"random"`、
  `"all"`）變成真實索引，或變成 `Cast.LIST_INVALID` 和 `Cast.LIST_ALL` 之一。
- `Cast.toRgbColorList(value)` / `Cast.toRgbColorObject(value)`：把顏色（`#rrggbb` 字串或十進位
  制數）解析成 `[r, g, b]` 或 `{r, g, b, a}`。無法解析的十六進位制字串變成黑色。
- `Cast.isInt(value)`：值是否是整數（或整數值的字串）。
- `Cast.isWhiteSpace(value)`：值是否是 `null`、空或只有空白。

## Color

`util/color.js` 在各種顏色表示之間轉換。值是 `{r, g, b}` 物件（0 到 255）、`#rrggbb` 十六進位
制字串、HSV 物件（`{h, s, v}`）或 24 位元十進位制數。

`Color.decimalToHex`、`Color.decimalToRgb`、`Color.hexToRgb`、`Color.rgbToHex`、
`Color.rgbToDecimal`、`Color.hexToDecimal`、`Color.hsvToRgb`、`Color.rgbToHsv`，以及用來混合
兩種顏色的 `Color.mixRgb(rgb0, rgb1, fraction1)`。常量 `Color.RGB_BLACK` 和 `Color.RGB_WHITE`
省去了手寫那些物件。

## MathUtil

`util/math-util.js`：

- `MathUtil.degToRad(deg)` / `MathUtil.radToDeg(rad)`。
- `MathUtil.clamp(n, min, max)`：限制在一個範圍內。
- `MathUtil.wrapClamp(n, min, max)`：圍繞一個範圍環繞（像方向一樣）。
- `MathUtil.tan(angle)`：以度為單位的正切，在極點傳回 `Infinity` 而不是一個巨大的浮點數。
- `MathUtil.scale(i, iMin, iMax, oMin, oMax)`：把一個數字從一個範圍重新對映到另一個。
- `MathUtil.reducedSortOrdering(elts)`：渲染器按圖層排序時使用的比較器。
- `MathUtil.inclusiveRandIntWithout(lower, upper, excluded)`：一個範圍內的隨機整數，跳過一個值。

## StringUtil

`util/string-util.js`（`StringUtil`）：

- `StringUtil.unusedName(name, existingNames)`：追加 `2`、`3`、… 直到名字唯一。
- `StringUtil.caseInsensitiveUnusedName(name, existingNames)`：同上，忽略大小寫。
- `StringUtil.withoutTrailingDigits(s)`：去掉結尾的數字。
- `StringUtil.splitFirst(text, separator)`：只在第一次出現處分割，分隔符不存在時傳回
  `[text, null]`。
- `StringUtil.stringify(obj)`：`JSON.stringify`，但把 `Infinity`、`-Infinity` 和 `NaN` 寫成 `0`
  而不是 `null`，這正是儲存專案需要的。
- `StringUtil.replaceUnsafeChars(unsafe)`：把 `<`、`>`、`&`、`'` 和 `"` 換成它們的名稱，用於
  非面向使用者的字串（那些用 XML 轉義）。

## 其他助手

- `util/uid.js`：為積木、變數和目標產生唯一 ID。
- `util/new-block-ids.js`：就地把一組積木的 ID 重寫，保持內部參照一致（貼上和分享積木時使用）。
- `util/base64-util.js`（`Base64Util`）：用於素材的 `base64ToUint8Array`、`uint8ArrayToBase64`、
  `arrayBufferToBase64`。
- `util/timer.js`（`Timer`）：排程器和積木使用的毫秒計時器，帶 `time()`、`start()`、
  `timeElapsed()`，以及跟隨執行環境時鐘的自己的 `setTimeout`。
- `util/clone.js`（`Clone`）：`Clone.simple(original)`，一次 JSON 來回的深拷貝，丟棄 JSON 無法
  表達的任何東西。
- `util/variable-util.js`（`VariableUtil`）：跨目標收集和重寫變數參照，全域變數被重新命名或合併
  時使用。
- `util/get-monitor-id.js`：為帶欄位的報告積木建置唯一的監視器 ID。
- `util/xml-escape.js`：為 scratch-blocks XML 轉義文字。
- `util/async-limiter.js`（`AsyncLimiter`）：以並行上限執行非同步任務；擴充功能載入器用它，使
  同一時間只有一個非沙箱擴充功能在註冊。
- `util/log.js`：VM 的日誌器。

## 另見

- [擴充功能 API](/api-reference/extension-api)：`Scratch.Cast`
- [VM API](/api-reference/vm-api)
- [積木註冊](/api-reference/block-registration)
