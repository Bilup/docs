---
title: 運動積木
sidebar_position: 2
---

運動積木移動和旋轉角色。它們對舞臺沒有作用，所以選中舞臺時，積木區顯示的是「已選中舞臺：沒有運動積木」的提示，而不是這些積木。座標沿用 Scratch 的約定：x 從左（負）到右（正），y 從下（負）到上（正），0,0 是舞臺中心。

## 積木

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `move (10) steps` | 堆疊 | 朝目前方向前進。負值後退。 |
| `turn right (15) degrees` | 堆疊 | 順時針旋轉。 |
| `turn left (15) degrees` | 堆疊 | 逆時針旋轉。 |
| `go to (mouse-pointer)` | 堆疊 | 選單：`mouse-pointer`、`random position` 或任意角色。 |
| `go to x: (0) y: (0)` | 堆疊 | 跳到精確位置。 |
| `glide (1) secs to (mouse-pointer)` | 堆疊 | 選單和 `go to` 相同，但在時間裡插值。 |
| `glide (1) secs to x: (0) y: (0)` | 堆疊 | 插值到某個位置。時間為 0 時瞬間跳過去。 |
| `point in direction (90)` | 堆疊 | 90 是右，0 是上，-90 是左，180 是下。 |
| `point towards (mouse-pointer)` | 堆疊 | 選單：`mouse-pointer`、`random direction` 或任意角色。 |
| `point towards x: (0) y: (0)` | 堆疊 | 朝向一個座標而不是某個目標。僅 Bilup。 |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | 堆疊 | 從一個座標朝向另一個座標。僅 Bilup。 |
| `change x by (10)` / `set x to (0)` | 堆疊 | 調整或設定水平位置。 |
| `change y by (10)` / `set y to (0)` | 堆疊 | 調整或設定垂直位置。 |
| `if on edge, bounce` | 堆疊 | 角色碰到舞臺邊緣時反轉方向。 |
| `set rotation style (left-right)` | 堆疊 | 選單：`left-right`、`don't rotate`、`all around`。 |
| `x position` / `y position` | 報告 | 目前座標。 |
| `direction` | 報告 | 目前方向，單位為度。 |

`go to`、`glide to` 和 `point towards` 會按名字列出其他所有角色，所以角色可以跟隨目標而不必知道它的座標。

## 範例

**方向鍵移動。** 在 `forever` 迴圈裡放四個 `if <key ... pressed?>` 判斷，每個執行 `change x by (5)` 或 `change y by (5)`。這樣兩個軸都能移動，而不改變角色的方向。

**平滑的攝影機跟隨。** 在 `forever` 迴圈裡，`glide (0.2) secs to (Player)` 讓攝影機角色跟在移動目標附近，同時把突然的跳動抹平。

**沒有目標的瞄準。** `point towards x: (MouseX) y: (MouseY)` 接收兩個偵測報告積木，所以砲塔可以瞄準指標，即使指標不是角色。帶 `from` 的變體讓一個角色朝向另一個角色的座標，而不必改變指令碼屬於哪個角色。

## 另請參閱

- [舞臺](/editor/stage)，了解舞臺尺寸和座標
- [角色](/editor/sprites)
- [偵測積木](/blocks/sensing)，用於讀取其他角色的位置
- [Bilup 額外積木](/blocks/bilup-extras)
