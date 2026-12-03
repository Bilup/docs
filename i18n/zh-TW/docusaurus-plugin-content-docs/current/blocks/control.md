---
title: 控制積木
sidebar_position: 6
---

控制積木決定其他積木何時執行、執行多頻繁。它們大多是包裹一個堆疊的 C 形積木，其餘則停止指令碼或操作分身。專案的結構大部分住在控制積木裡，所以值得弄清哪些會等待、哪些不會。

## 等待

| 積木 | 說明 |
| --- | --- |
| `wait (1) seconds` | 暫停指令碼。值為 0 或更小也仍會讓出一個影格。 |
| `wait until <condition>` | 暫停直到布林值為真，每個影格檢查一次。 |

## 迴圈

| 積木 | 說明 |
| --- | --- |
| `repeat (10)` | 按固定次數執行包裹的堆疊，次數四捨五入為整數。 |
| `forever` | 無限執行包裹的堆疊。它是一塊終止積木，所以後面接不了任何東西。 |
| `repeat until <condition>` | 執行包裹的堆疊直到布林值為真。每輪之前檢查，所以可能一次都不執行。 |
| `for each (i) in (10)` | 把選定的變數設為 1、2、3 等，每個值執行一次堆疊。變數不存在時會建立。 |

每個迴圈在每輪結束時讓出，所以舞臺會重繪，其他指令碼也能繼續。需要迴圈在一個影格內跑完時，給[自製積木](/blocks/my-blocks)勾上 **執行時不重新整理畫面（Run without screen refresh）**。

## 條件

| 積木 | 說明 |
| --- | --- |
| `if <condition> then` | 只在布林值為真時執行包裹的堆疊。 |
| `if <condition> then ... else` | 為真時執行第一個分支，為假時執行第二個。 |

## switch 與 case

| 積木 | 說明 |
| --- | --- |
| `switch (value)` | 開啟一個 switch 結構。把值和每個 `case` 比較。僅 Bilup。 |
| `case (value)` | 值匹配且之前沒有 case 匹配時，執行它的堆疊。僅 Bilup。 |
| `case (value)` (fall-through) | 變體，會繼續進入下一個 case 而不是停止。僅 Bilup。 |
| `default` | 沒有 case 匹配時執行。僅 Bilup。 |
| `break` | 立即離開所在的迴圈或 switch。僅 Bilup。 |

在[設定](/editor/settings)裡開啟 **僅限原版相容積木（Vanilla Compatible Blocks Only）** 時，switch 和 case 積木以及額外的 Strings 積木會隱藏。

## 停止

| 積木 | 說明 |
| --- | --- |
| `stop (all)` | 停止專案裡的每個指令碼。選單：`all`、`this script`、`other scripts in sprite`（或 `other scripts in stage`）。 |

## 分身

| 積木 | 說明 |
| --- | --- |
| `when I start as a clone` | 帽子積木。每個分身被建立時執行一次。 |
| `create clone of (myself)` | 製作角色的副本。選單：`myself` 或任意角色。 |
| `delete this clone` | 刪除正在執行指令碼的分身。終止積木。 |

分身在分身那一刻會帶著父層的造型、位置、大小、效果、變數和區域清單。原始角色不是分身，所以 `delete this clone` 在那裡什麼也不做。除非開啟[無限分身](/advanced/infinite-clones)，Scratch 會把專案限制在 300 個分身。

## 範例

**定時序列。** `repeat (3)` 裡放 `say (Ready) for (1) seconds`，會倒數三次，然後指令碼繼續。步驟之間的 `wait (1) seconds` 讓每條訊息各佔一個影格。

**生成器。** `repeat (10)` 裡放 `create clone of (myself)` 和 `wait (0.2) seconds`，會錯開生成十個分身；每個分身的 `when I start as a clone` 指令碼給它一個隨機位置，跑完後 `delete this clone`。

**按值選選單。** `switch (choice)` 配 `case (1)`、`case (2)` 和 `default`，可以取代一串巢狀的 `if` 積木，也更好擴充。

## 另請參閱

- [Bilup 額外積木](/blocks/bilup-extras)，了解只用於相容的控制積木
- [防卡死計時器](/advanced/warp-timer)，了解迴圈如何讓出
- [自製積木](/blocks/my-blocks)，了解自製積木和 `return`
- [事件積木](/blocks/events)
