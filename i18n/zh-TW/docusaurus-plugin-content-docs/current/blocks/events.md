---
title: 事件積木
sidebar_position: 5
---

事件積木啟動指令碼。它們大多是帽子積木，坐在堆疊頂部，其餘則傳送廣播，觸發專案中任何地方的帽子積木。只有某個帽子積木被觸發時指令碼才會執行，所以事件是你搭的每個堆疊的入口。

## 帽子積木

| 積木 | 說明 |
| --- | --- |
| `when green flag clicked` | 專案開始時執行。再次點選綠旗會從頭重新啟動指令碼。 |
| `when (space) key pressed` | 字母、方向鍵和 `any` 的選單。 |
| `when this sprite clicked` | 角色被點選時執行。舞臺不顯示。 |
| `when stage clicked` | 背景被點選時執行。選中舞臺時顯示，替代角色版本。 |
| `when backdrop switches to (backdrop1)` | 舞臺切換到該背景時執行。 |
| `when (timer) > (10)` | 選單：`timer`、`loudness`。邊緣觸發：值越過閾值時觸發，而不是持續觸發。 |
| `when I receive (message1)` | 收到匹配的廣播時執行。 |

## 廣播

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `broadcast (message1)` | 堆疊 | 啟動每個匹配的 `when I receive` 指令碼，然後不等待直接繼續。 |
| `broadcast (message1) and wait` | 堆疊 | 啟動接收方並暫停，直到它們全部執行完。 |

訊息來自一個選單。在選單裡選 **新訊息（New message）** 會往專案裡加一個名字；所有角色和舞臺共用這份清單。廣播名稱是專案級的，所以兩個角色不需要知道對方存在就能通訊。

## 範例

**開始關卡。** `when green flag clicked` 設定變數，然後 `broadcast (Start)` 和 `broadcast (Spawn Enemies)`。每個接收指令碼都保持簡短，並放在它控制的角色上。

**過場動畫的時機。** `broadcast (Scene 1) and wait` 後接 `switch backdrop to (Scene 2)`，保證第一幕的指令碼在背景切換前已經執行完。

**按鍵選單。** `when (up arrow) key pressed` 把選擇標記上移，另一個 `when (enter) key pressed` 指令碼對目前選項執行操作。每個鍵都有自己的帽子積木，而不是一條很長的條件鏈。

## 另請參閱

- [控制積木](/blocks/control)，了解等待和迴圈
- [偵測積木](/blocks/sensing)，了解 `when ... >` 背後的值
- [外觀積木](/blocks/looks)，用於 `switch backdrop to ... and wait`
