---
title: 運算積木
sidebar_position: 8
---

運算積木做數學、比較值、組合邏輯。它們全是報告積木或布林積木，所以插進其他積木的插槽而不是單獨存在。文字處理放在單獨的 **字串（Strings）** 分類裡（青色，`#00A6A6`），它的積木也列在下面。

## 數學

| 積木 | 說明 |
| --- | --- |
| `( ) + ( )`, `-`, `*`, `/` | 基本算術。點選積木上的箭頭可以增加輸入；最多允許 20 個。 |
| `min` / `max` | 返回最小或最大的輸入。可擴充，所以接受兩個或更多輸入。 |
| `clamp (50) between (0) and (100)` | 把值限制在一個範圍內。僅 Bilup。 |
| `pick random (1) to (10)` | 範圍內的隨機值。輸入是整數時結果也是整數。 |
| `( ) mod ( )` | 用向下取整除法的餘數，所以結果與除數同號。可擴充。 |
| `round ( )` | 四捨五入到最近的整數。 |
| `(abs) of ( )` | 選單：`abs`、`floor`、`ceiling`、`sqrt`、`sin`、`cos`、`tan`、`asin`、`acos`、`atan`、`ln`、`log`、`e ^`、`10 ^`。三角函式按角度計算。 |
| `pi` | 報告 3.14159... |

除法從不報錯：除以零得到 `Infinity` 或 `NaN`。

## 比較與邏輯

| 積木 | 說明 |
| --- | --- |
| `( ) < ( )`, `( ) = ( )`, `( ) > ( )` | 比較兩個值。文字比較不區分大小寫；數字字串按數字比較。 |
| `( ) and ( )`, `( ) or ( )` | 組合布林值。兩者都能擴充到兩個以上輸入。 |
| `not ( )` | 反轉布林值。 |

## 字串

| 積木 | 說明 |
| --- | --- |
| `join (apple) (banana)` | 連接值。可擴充到兩個以上輸入。 |
| `letter (1) of (apple)` | 按位置取一個字元。位置越界返回空字串。 |
| `length of (apple)` | 字元數。 |
| `(apple) contains (a)?` | 第二個值出現在第一個值裡時為真。不區分大小寫。 |
| `letters (2) to (4) of (Hello world!)` | 兩個位置之間的字串片段，含兩端。僅 Bilup。 |
| `index of (a) in (apple)` | 第一個匹配的位置，或者 0。不區分大小寫。僅 Bilup。 |
| `replace (world) in (Hello world!) with (fellow Scratchers)` | 替換每一處匹配。不區分大小寫。僅 Bilup。 |
| `repeat (apple) (3) times` | 把文字重複若干次。僅 Bilup。 |
| `convert (apple) to (UPPERCASE)` | 選單：`lowercase`、`UPPERCASE`。僅 Bilup。 |
| `trim (  apple  )` | 去掉前導和尾隨空白。僅 Bilup。 |
| `newline` | 報告一個換行字元，用於拼接多行文字。僅 Bilup。 |

只屬於 Bilup 的字串積木在開啟 **僅限原版相容積木（Vanilla Compatible Blocks Only）** 時隱藏。`join`、`letter of`、`length` 和 `contains` 會保留，因為 Scratch 有對應的積木。

## 範例

**限制血量。** `set (health) to (clamp ((health) - (damage)) between (0) and (100))` 用一塊積木把值保持在範圍內，而不是兩個巢狀的 `if` 判斷。

**格式化分數。** `join (Score: ) (score)` 為 `say` 積木拼出標籤。給 `join` 加第三個輸入，文字就能變長，不用第二塊積木。

**到中心的距離。** `(sqrt) of (((x position) * (x position)) + ((y position) * (y position)))` 給出到 0,0 的直線距離，適合徑向選單和接近效果。

**檢查詞語。** `if <(answer) contains (yes)> then` 能接受 `yes`、`Yes` 和 `YES`，因為 `contains` 忽略大小寫。

## 另請參閱

- [變數和清單](/blocks/variables)
- [偵測積木](/blocks/sensing)
- [Bilup 額外積木](/blocks/bilup-extras)
