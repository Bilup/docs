---
title: 變數和清單
sidebar_position: 9
---

變數分類裝兩種儲存：變數，每個儲存一個值；清單，按順序儲存許多值。積木區的分類名是 **變數**；內部這些積木是 `data_` opcode。用分類頂部的 **建立一個變數（Make a Variable）** 和 **建立一個清單（Make a List）** 建立儲存，或者在[變數管理器](/editor/variable-manager)裡批次編輯。

變數或清單要麼是**適用於所有角色**（全域，所有角色和舞臺共用），要麼是**僅適用於目前角色**（只屬於一個角色，並複製到它的每個分身）。雲端變數總是全域的。

## 變數

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `(variable)` | 報告 | 目前值。在積木區勾選它的核取方塊，舞臺上會顯示監視器。 |
| `set (variable) to (0)` | 堆疊 | 存一個值。 |
| `change (variable) by (1)` | 堆疊 | 加一個數字，把目前值當作數字處理。 |
| `show variable (variable)` | 堆疊 | 顯示舞臺監視器。 |
| `hide variable (variable)` | 堆疊 | 隱藏舞臺監視器。 |

## 清單

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `(list)` | 報告 | 所有項目連接成一個字串：項目之間用空格，或者每個項目都是單字元時什麼都不加。 |
| `add (thing) to (list)` | 堆疊 | 追加一項。 |
| `delete (1) of (list)` | 堆疊 | 按位置刪除一項。選單還提供 `last` 和 `all`。 |
| `delete all of (list)` | 堆疊 | 清空清單。 |
| `insert (thing) at (1) of (list)` | 堆疊 | 插在某個位置之前，後面的項往下移。 |
| `replace item (1) of (list) with (thing)` | 堆疊 | 覆蓋一項。 |
| `item (1) of (list)` | 報告 | 讀取一項。位置越界返回空字串。 |
| `item # of (thing) in (list)` | 報告 | 第一個匹配的位置，或者 0。 |
| `length of (list)` | 報告 | 項目數。 |
| `(list) contains (thing)?` | 布林 | 項目存在時為真。 |
| `show list (list)` / `hide list (list)` | 堆疊 | 顯示或隱藏清單監視器。 |

清單下標從 1 開始。匹配預設寬鬆：`123` 和 `"123"` 算同一項。[設定](/editor/settings)裡的 **區分大小寫的清單（Case Sensitive Lists）** 會讓 `contains` 和 `item # of` 改為比較精確文字。

## 範例

**分數和最高分。** 碰撞指令碼裡 `change (score) by (10)`，然後 `if <(score) > (high score)> then set (high score) to (score)`。兩個變數都是全域的，所以遊戲結束的角色也能讀到它們。

**敵人佇列。** `add (enemy type) to (queue)` 填充清單；`item (1) of (queue)` 讀下一個，`delete (1) of (queue)` 刪掉它。這樣不用額外的變數就能實現先進先出。

**洗牌。** 用卡牌名稱填滿清單，然後用 `repeat (length of (cards))` 配合 `pick random (1) to (length of (cards))` 交換項目。在 `for each` 迴圈裡用 `item (i) of (cards)` 讀取，就按新的順序發牌。

**雲端計數器。** 雲端變數每次被設定都會更新到伺服器，所以 `change (global score) by (1)` 對連到同一個雲端伺服器的每個玩家都可見。見[雲端變數](/advanced/cloud-variables)。

## 另請參閱

- [變數管理器](/editor/variable-manager)
- [雲端變數](/advanced/cloud-variables)
- [運算積木](/blocks/operators)，用於處理值
- [Bilup 額外積木](/blocks/bilup-extras)
