---
title: Bilup 積木
sidebar_position: 2
---

# Bilup 積木

**Bilup 積木**（內部 id `tw`）是一個小擴充功能，提供兩個原版 Scratch 沒有的偵測積木。它與編輯器捆綁，所以載入瞬間完成，也能離線工作。

從**新增擴充功能**載入它並選擇 **Bilup 積木**。分類標題顯示擴充功能名 **Bilup**。

:::warning
Bilup 積木被標記為與 Scratch 不相容。使用它的專案無法上傳到 Scratch 網站，而且這些積木在 Scratch 中並不存在。
:::

## 積木

### last key pressed

```scratch
(last key pressed)
```

一個回報積木，返回最近按下的鍵，形式是鍵名：`space`、`a`、`up arrow` 等等。它回報鍵本身而不是布林值，所以你可以做選單、文本輸入或可重新繫結的控制，而不必一個個檢查每個鍵。

如果你現在需要知道某個鍵是否被按住，請改用標準偵測積木 `key [ ] pressed?`。*last key pressed* 關心的是事件，不是目前狀態。

### `[button]` mouse button down?

```scratch
<[0] mouse button down?>
```

一個布林積木，回報某個滑鼠按鈕是否被按住。下拉選單提供三個選項：

| 下拉項 | 值 | 通常是 |
| --- | --- | --- |
| (0) primary | `0` | 左鍵 |
| (1) middle | `1` | 滾輪按下 |
| (2) secondary | `2` | 右鍵 |

這個輸入除了下拉選單還接受回報積木，所以按鈕編號可以在專案執行時計算。標準 `mouse down?` 積木區分不了右鍵和中鍵，這個積木可以。

## 安全使用

- 兩個積木讀取的鍵盤和滑鼠狀態與內建偵測積木相同。沒有任何資料透過網路傳送，也不會彈出許可權提示。
- 因為這些積木隨擴充功能 ID `tw` 一起儲存，使用它們的專案在編輯器、桌面應用和封裝後的專案中都能繼續工作。
- 如果你不小心新增了這個擴充功能，用**工具 → 管理擴充功能**移除它。用過它的積木會停止工作，直到你再次新增；移除步驟見[自訂擴充功能](/extensions/custom-extension#removing-an-extension)。
- 在把這些積木換成 Scratch 相容的替代品之前，先備份專案，因為替換會改動指令碼。

## 什麼時候用它

*last key pressed* 適合名字輸入和「按任意鍵」畫面。滑鼠按鈕積木適合右鍵選單、右鍵操作和中鍵平移。如果專案必須在 scratch.mit.edu 上執行，兩個都別用。

## 另請參閱

- [偵測積木](/blocks/sensing)
- [擴充功能概覽](/extensions/overview)
- [補丁](/extensions/patching)
