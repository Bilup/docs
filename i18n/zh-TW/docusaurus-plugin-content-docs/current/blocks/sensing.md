---
title: 偵測積木
sidebar_position: 7
---

偵測積木讀取指令碼周圍的世界：碰撞、指標和鍵盤、計時器、日期以及其他角色的屬性。它們大多是報告積木或布林積木，所以插進其他積木的插槽而不是單獨使用。選中舞臺時，只對角色有效的積木（碰到、距離、拖曳模式）會隱藏。

## 碰撞與距離

| 積木 | 說明 |
| --- | --- |
| `touching (mouse-pointer)?` | 選單：`mouse-pointer`、`edge` 或任意角色。 |
| `touching color (#color)?` | 這個角色的任意像素在螢幕上與那個顏色重疊時為真。 |
| `color (#color) is touching (#color)?` | 把這個角色上的一種顏色與螢幕上別處的顏色比較。 |
| `distance to (mouse-pointer)` | 從這個角色到某個目標或指標的距離，單位為像素。 |

碰撞偵測用造型的可見像素，而不是它的包圍盒，所以空心的造型在中心空處不會被判定為碰到。移除圍欄後，這些積木也能偵測到舞臺外的位置。

## 詢問與回答

| 積木 | 說明 |
| --- | --- |
| `ask (What's your name?) and wait` | 顯示輸入框，並暫停這個指令碼直到回答到達。 |
| `answer` | 最近一次的回答，以文字形式。 |

問題會排隊：如果兩個角色同時提問，第二個問題要等第一個回答完。停止專案會清空佇列。

## 指標與鍵盤

| 積木 | 說明 |
| --- | --- |
| `key (space) pressed?` | 鍵被按住時為真。選單包括字母、方向鍵和 `any`。 |
| `mouse down?` | 任意滑鼠鍵被按住時為真。 |
| `mouse x` / `mouse y` | 指標在舞臺座標中的位置。 |
| `set drag mode (draggable)` | 選單：`draggable`、`not draggable`。僅角色。 |

`mouse down?` 不區分按鍵。Bilup Blocks 擴充功能加了按按鍵區分的版本；見 [Bilup 額外積木](/blocks/bilup-extras)。

## 舞臺、時間與音效

| 積木 | 說明 |
| --- | --- |
| `stage width` / `stage height` | 舞臺尺寸，單位為像素，預設 480 × 360。僅 Bilup。 |
| `loudness` | 麥克風電平，從 0 到 100。沒有可用麥克風時報告 -1。 |
| `timer` | 自上次重設計時器或專案啟動以來的秒數。 |
| `reset timer` | 把計時器設回 0。 |
| `current (year)` | 選單：`year`、`month`、`date`、`day of week`、`hour`、`minute`、`second`。 |
| `days since 2000` | 自 2000 年 1 月 1 日以來的天數，帶小數部分。 |
| `online?` | 裝置報告有網路連線時為真。僅 Bilup。 |
| `username` | 已登入使用者的名字；沒人登入時是空字串。 |

## 其他角色

| 積木 | 說明 |
| --- | --- |
| `(x position) of (Stage)` | 讀取其他角色或舞臺的屬性。選單：`x position`、`y position`、`direction`、`costume #`、`costume name`、`size`、`volume`、`backdrop #`、`backdrop name`。 |

第二個選單還會列出目標的變數，所以 `(score) of (Player)` 不用把變數設為全域也能用。讀取目標沒有的屬性返回 0。

## 範例

**拖放。** 給角色 `set drag mode (draggable)`，然後用 `wait until <not <touching (mouse-pointer)?>>` 偵測拖曳結束，再吸附到格線。

**碼錶。** 開始時 `reset timer`，然後在 `forever` 迴圈裡用 `timer`，配 `join (Time: ) (round (timer))` 顯示已經過的秒數。

**跟隨領頭者。** 跟隨角色在 `glide` 積木裡用 `(x position) of (Leader)` 和 `(y position) of (Leader)`，這樣領頭者自己的指令碼不需要知道跟隨角色存在。

## 另請參閱

- [事件積木](/blocks/events)，用於 `when key pressed` 和 `when this sprite clicked`
- [運算積木](/blocks/operators)，用於比較偵測到的值
- [自訂舞臺大小](/advanced/custom-stage-size)
- [Bilup 額外積木](/blocks/bilup-extras)
