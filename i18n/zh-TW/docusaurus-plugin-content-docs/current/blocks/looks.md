---
title: 外觀積木
sidebar_position: 3
---

外觀積木改變角色或舞臺顯示的內容：造型、背景、大小、圖形效果、圖層和對話氣泡。選中舞臺時，只對角色有效的外觀積木（說話、顯示/隱藏、大小、圖層）會消失，因為舞臺只有一個可見造型，也沒有自己的大小。

## 說話與思考

| 積木 | 說明 |
| --- | --- |
| `say (Hello!)` | 顯示對話氣泡，直到被替換或清除。 |
| `say (Hello!) for (2) seconds` | 顯示氣泡，等待，然後清除。 |
| `think (Hmm...)` | 顯示思考氣泡，直到被替換或清除。 |
| `think (Hmm...) for (2) seconds` | 顯示思考氣泡，等待，然後清除。 |

說或思考空值會清除氣泡。氣泡在 330 個字元處被截斷。

## 造型與背景

| 積木 | 說明 |
| --- | --- |
| `switch costume to (costume1)` | 接受造型名稱或編號。手動輸入 `next costume` 和 `previous costume` 這兩個字串也能用。 |
| `next costume` | 前進一個造型，到末尾會繞回。 |
| `switch backdrop to (backdrop1)` | 僅舞臺。選單還提供 `next backdrop`、`previous backdrop` 和 `random backdrop`。 |
| `switch backdrop to (backdrop1) and wait` | 切換，然後等待 `when backdrop switches to` 指令碼執行完。 |
| `next backdrop` | 前進舞臺背景。 |
| `costume (number)` / `costume (name)` | 報告這個角色目前的造型。 |
| `backdrop (number)` / `backdrop (name)` | 報告舞臺目前的背景。 |
| `costumes` | 報告所有造型名稱，形式為 JSON 陣列。僅 Bilup。 |

## 大小與效果

| 積木 | 說明 |
| --- | --- |
| `change size by (10)` / `set size to (100) %` | 僅角色。 |
| `size` | 以百分比報告大小。 |
| `change (color) effect by (25)` / `set (color) effect to (0)` | 選單：`color`、`fisheye`、`whirl`、`pixelate`、`mosaic`、`brightness`、`ghost`。 |
| `clear graphic effects` | 重設目標上的所有效果。 |

`ghost` 限制在 0-100，`brightness` 限制在 -100-100；其他效果沒有限制。把 `ghost` 設為 100 會讓角色完全透明，但仍然可以點選，也仍然能碰到其他角色。

## 圖層

| 積木 | 說明 |
| --- | --- |
| `go to (front) layer` | 選單：`front`、`back`。僅角色。 |
| `go (forward) (1) layers` | 選單：`forward`、`backward`。相對目前圖層移動。 |

## 範例

**造型動畫。** 一個 `forever` 迴圈裡放 `next costume` 和 `wait (0.1) seconds`，就循環出一段走路動畫。預設影格率下大約每秒十個影格。

**淡出。** 先 `set (ghost) effect to (50)`，再在 `repeat (10)` 迴圈裡用 `change (ghost) effect by (5)` 配一個短等待，最後角色完全不可見。`clear graphic effects` 能讓它回來。

**切換場景。** `switch backdrop to (Night) and wait` 保證背景已經就位，下一塊積木才執行，所以負責擺放角色的 `when backdrop switches to (Night)` 指令碼在指令碼繼續時已經執行完了。

## 另請參閱

- [造型](/editor/costumes)
- [舞臺](/editor/stage)
- [事件積木](/blocks/events)，用於 `when backdrop switches to`
- [Bilup 額外積木](/blocks/bilup-extras)
