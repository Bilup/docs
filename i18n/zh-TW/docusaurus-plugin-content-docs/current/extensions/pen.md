---
title: 畫筆
sidebar_position: 6
---

# 畫筆

**畫筆**擴充功能在舞臺上方的一個獨立圖層上繪製。角色可以留下軌跡、蓋印自己的造型、畫三角形或列印文本。它與編輯器捆綁，可離線工作，並且使用與 Scratch 畫筆擴充功能相同的 ID 和積木文字——另外還有幾個只有 Bilup 才有的積木。

從**新增擴充功能**載入它並選擇**畫筆**。

:::note
選中舞臺時，畫筆分類會顯示 *Stage selected: less pen blocks* 標籤，並隱藏需要可移動角色的積木。選中一個角色就能看到完整的一組。
:::

## 繪製積木

| 積木 | 作用 |
| --- | --- |
| `erase all` | 清除整個畫筆圖層，包括圖章和列印的文本 |
| `stamp` | 在角色目前位置和大小繪製它目前的造型 |
| `pen down` / `pen up` | 角色移動時開始或停止留下軌跡 |
| `set pen color to [COLOR]` | 用取色器把畫筆設為某個 RGB 顏色 |
| `change pen [COLOR_PARAM] by [VALUE]` | 調整顏色、飽和度、亮度或透明度 |
| `set pen [COLOR_PARAM] to [VALUE]` | 設定這四個分量之一 |
| `change pen size by [SIZE]` / `set pen size to [SIZE]` | 設定線條粗細 |

顏色引數選單提供 **color**（色相）、**saturation**、**brightness** 和 **transparency**，並接受回報積木。透明度從 0（不透明）到 100（不可見）。

## Bilup 專有積木

這些積木在 Bilup 的建置裡，不屬於 Scratch。使用它們的專案在 scratch.mit.edu 上不會顯示同樣的積木，所以別把它們放進必須在 Scratch 中開啟的專案。

### draw triangle between `[x0] [y0]`, `[x1] [y1]` and `[x2] [y2]`

用目前畫筆顏色和粗細，在三個舞臺座標之間於畫筆圖層上畫一個三角形。座標是舞臺座標，所以 `0 0` 是中心。

### 列印文本

七個積木設定字型，*print* 用它繪製：

| 積木 | 預設值 |
| --- | --- |
| `set print font to [FONT]` | `Arial`（自由文本，不是下拉選單） |
| `set print font size to [SIZE]` | 16 |
| `set print font color to [COLOR]` | 取色器 |
| `set print font stroke color to [COLOR]` | 取色器 |
| `set print font stroke width to [WIDTH]` | 0 |
| `set print font weight to [WEIGHT]` | normal、bold，或 100–900 |
| `set print font italic [OPTION]` | off 或 on |
| `print [TEXT] at x: [X] y: [Y]` | 0, 0 處的 `Hello!` |

文本會被點陣化到畫筆圖層上，所以之後無法選取或編輯，*erase all* 會連同其他所有東西一起清除它。

## 舊式積木

較早的 `set pen shade to`、`change pen shade by`、`set pen color to [number]` 和 `change pen color by [number]` 積木仍然可以執行，所以在 Scratch 3 之前做的專案仍能工作。它們從積木區中隱藏。在新專案裡請使用那四個顏色引數積木。

## 安全使用

- 畫筆圖層與角色分開。畫在上面的東西都不是角色，所以無法點選、偵測或移動；只有 *erase all* 能清除它。
- 每個畫筆操作都是本地離線的。不會請求任何許可權。
- 預設情況下，畫筆粗細被截斷到 1–1200。**High Quality Pen** 和 **Remove Miscellaneous Limits** 都會解除這個限制，給出更銳利、更粗的線條；見[高質量畫筆](/advanced/high-quality-pen)和[移除限制](/advanced/remove-limits)。
- 每幀都繪製很費效能。只在有變化時清除並重畫，避免讓 *stamp* 在大造型下進入緊湊迴圈。

## 另請參閱

- [高質量畫筆](/advanced/high-quality-pen)
- [外觀積木](/blocks/looks)
- [擴充功能概覽](/extensions/overview)
