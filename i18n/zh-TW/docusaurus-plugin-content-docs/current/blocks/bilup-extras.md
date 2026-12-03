---
title: Bilup 額外積木
sidebar_position: 11
---

Bilup 建在 TurboWarp 上，TurboWarp 建在 Scratch 上；兩者都加過原版 Scratch 沒有的積木。本頁按分類把它們收集在一起。Pen、Music 這類擴充功能積木在[擴充功能](/extensions/overview)下介紹。

## 這些積木在積木區裡怎麼出現

- 大多數預設就在積木區裡，和它們的 Scratch 鄰居在同一個分類。
- [設定](/editor/settings)裡的 **僅限原版相容積木（Vanilla Compatible Blocks Only）** 會移除 **素材** 和 **Bilup** 分類，並隱藏下面標記為 *僅 Bilup* 的積木。
- 有些只存在於執行時；見[相容積木](#compatibility-blocks)。

## Bilup 積木（`tw`）

**Bilup** 積木區分類，擴充功能 id `tw`，標記為與 Scratch 不相容。

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `last key pressed` | 報告 | 最近按下的鍵的名字，比如 `space` 或 `a`。 |
| `(0) mouse button down?` | 布林 | 選單：`(0) primary`、`(1) middle`、`(2) secondary`。接受報告積木。 |

## 運動

| 積木 | 說明 |
| --- | --- |
| `point towards x: (0) y: (0)` | 朝向一個座標而不是選單裡的目標。僅 Bilup。 |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | 從一個座標朝向另一個座標。僅 Bilup。 |

## 外觀

| 積木 | 說明 |
| --- | --- |
| `costumes` | 把所有造型名稱報告為 JSON 陣列字串。僅 Bilup。 |

## 控制

| 積木 | 說明 |
| --- | --- |
| `for each (i) in (10)` | 每個值執行一次堆疊，把變數設為 1、2、3 等。 |
| `switch (value)` | 開始一個 switch 結構。僅 Bilup。 |
| `case (value)` | 值匹配且之前沒有 case 匹配時執行。僅 Bilup。 |
| `case (value)` (fall-through) | 繼續進入下一個 case 而不是停止。僅 Bilup。 |
| `default` | 沒有 case 匹配時執行。僅 Bilup。 |
| `break` | 離開最近的迴圈或 switch。僅 Bilup。 |

### 相容積木 {#compatibility-blocks}

為從 Scratch 2 匯入的專案保留。它們不在積木區裡。

| 積木 | 行為 |
| --- | --- |
| `while <condition>` | 布林值保持為真時重複它的堆疊。 |
| `all at once` | 像 `if <true>` 一樣執行它的堆疊；它不移除畫面重新整理。 |
| `counter` | 報告共用的計數器值。 |
| `increment counter` | 給計數器加一。 |
| `clear counter` | 把計數器設回 0。 |

## 運算與字串

| 積木 | 說明 |
| --- | --- |
| `letters (1) to (3) of (apple)` | 兩個位置之間的字串片段。僅 Bilup。 |
| `index of (a) in (apple)` | 第一個匹配的位置，或者 0。不區分大小寫。僅 Bilup。 |
| `replace (a) in (apple) with (b)` | 替換每一處匹配。不區分大小寫。僅 Bilup。 |
| `repeat (ab) (3) times` | 重複文字。僅 Bilup。 |
| `convert (apple) to (UPPERCASE)` | 選單：`lowercase`、`UPPERCASE`。僅 Bilup。 |
| `trim (  apple  )` | 去掉前導和尾隨空白。僅 Bilup。 |
| `newline` | 報告一個換行字元。僅 Bilup。 |
| `min` / `max` | 最小或最大的輸入，可擴充到兩個以上輸入。僅 Bilup。 |
| `clamp (50) between (0) and (100)` | 把值限制在一個範圍內。僅 Bilup。 |
| `pi` | 報告 3.14159... |

## 偵測

| 積木 | 說明 |
| --- | --- |
| `online?` | 裝置報告有網路連線（`navigator.onLine`）時為真。 |
| `stage width` / `stage height` | 舞臺尺寸，單位為像素，遵循[自訂舞臺大小](/advanced/custom-stage-size)。僅 Bilup。 |

## 變數與清單

執行時實作了一個 `data_listjson` opcode，把清單報告為 JSON 陣列，但編輯器沒有為它定義積木，所以在 Bilup 裡做的專案用不了它。

## 自製積木

| 積木 | 說明 |
| --- | --- |
| `return (value)` | 結束自製積木並把值交回呼叫者。僅 Bilup。 |
| `is compiled?` | 編譯器正在執行專案時為真。 |
| `is Bilup?` | 在 Bilup 裡始終為真。 |

`is compiled?` 和 `is Bilup?` 是參數報告積木，而不是獨立的積木區積木；兩者都在 Bilup 分類的頂部。

## 素材

**素材** 分類（`#6E7A8A`）與專案自訂的素材庫配合，並新增一個 **管理素材（Manage assets）** 按鈕。原版模式下隱藏。

- `load asset (name) as (costume)`、`unload asset (name)`、`unload all assets`
- `(text) of asset (name)`、`byte (1) of asset (name)`、`asset (name) (exists)?`
- `set asset (name) to (Hello!) as (text)`、`delete asset (name)`、`all asset names`、`assets in folder (folder)`

屬性選單提供 `text`、`data URI`、`base64`、`URL`、`size`、`format` 和 `folder`；寫入積木接受 `text`、`base64` 或 `URL`。

## 範例

**右鍵選單。** 在 `when this sprite clicked` 裡用 `if <(2) mouse button down?> then` 開啟上下文選單，這是 `mouse down?` 單獨做不到的。

**按鍵顯示。** 在 `forever` 迴圈裡用 `join (Last key: ) (last key pressed)` 顯示玩家最近碰的鍵，不用逐個檢查每個鍵。

## 另請參閱

- [積木概覽](/blocks/overview)
- [Bilup 積木擴充功能](/extensions/bilup-blocks)
- [擴充功能概覽](/extensions/overview)
- [停用編譯器](/advanced/disable-compiler)
