---
title: 維持相容性
sidebar_position: 8
---

# 維持相容性

一旦有人用你的擴充功能做了專案，用錯方式改動它實際上就是在**損壞那些專案**：積木消失、參數錯位、值出問題。下面這些規則講的就是怎麼避免這種事。

根本原因在於專案是怎麼儲存的。儲存的專案透過內部識別碼參照你的積木（擴充功能 ID、積木 opcode 和參數名稱），而不是透過它們的標籤。改掉其中任何一個識別碼，儲存的專案就再也找不到那個積木了。

## 絕對不能改的東西

### 擴充功能 ID

```js
getInfo() {
  return {
    id: 'fetch', // must never change
    // ...
  };
}
```

### 積木的 opcode 和型別

不要重新命名 opcode，也不要把它挪作他用。不要改積木的 `blockType`，只有兩個安全的例外：`REPORTER` 改 `BOOLEAN`，以及 `HAT` 改 `EVENT`。其他任何改動（比如 `HAT` 改 `BOOLEAN`）都會弄壞專案。要替換一個積木，就新加一個，把舊的隱藏起來（見下文）。

### 刪除積木

永遠不要刪掉專案可能在用的積木。用 `hideFromPalette: true` 把它藏起來。既有的副本繼續能跑；它只是不再出現在積木區裡。

### 參數的識別碼和型別

參數的鍵（`text: 'block [INPUT]'` 裡的 `INPUT`）以及它的 `type` 都不能改或刪除。

### 給既有的積木加參數

不要給已經存在的積木加參數。改成新增一個積木，並把舊積木改成呼叫新積木來實作：

```js
blocks: [
  {
    blockType: Scratch.BlockType.REPORTER,
    opcode: 'oldBlock',
    text: 'old [INPUT1]',
    arguments: { INPUT1: { /* ... */ } },
    hideFromPalette: true
  },
  {
    blockType: Scratch.BlockType.REPORTER,
    opcode: 'newBlock',
    text: 'new [INPUT1] [INPUT2]',
    arguments: { INPUT1: { /* ... */ }, INPUT2: { /* ... */ } }
  }
]
```

```js
oldBlock(args) {
  return this.newBlock({ ...args, INPUT2: 'Default value' });
}
newBlock(args) {
  // ...
}
```

### `isTerminal`

如果一個 `COMMAND` 積木本來沒有 `isTerminal: true`，就不要加。既有的專案在它下面接過積木，加上去就會壞掉。改成新增一個積木。

### 選單上的 `acceptReporters`

永遠不要在欄位（`acceptReporters: false`）和輸入（`acceptReporters: true`）之間切換選單。這會損壞專案。新建一個選單和一個積木。

### 行為

修修小 bug 通常沒問題。顯著改變積木的行為則可能弄壞依賴舊行為的專案。唯一可靠的保障是充分的測試。

## 可以安全改動的東西

擴充功能中介資料：`name`、`docsURI`、`color1`/`color2`/`color3`、`menuIconURI`、`blockIconURI`。

每個積木和參數：

- `text`，只要它仍然包含同樣的參數（重新排列順序沒關係）
- `func`，如果你想重新命名方法又不動 `opcode`。讓 `opcode` 保持不變，把 `func` 指向新的方法名稱。
- `disableMonitor`（開啟它會隱藏核取方塊，但既有的監視器會保留）
- `blockShape`（報告積木的輪廓）和 `branchIconURI`（迴圈積木上的圖示）
- `hideFromPalette`
- `filter`（加上它會把積木從積木區隱藏，但既有的副本會保留）
- `defaultValue`
- 圖片輸入上的 `dataURI` 和 `flipRTL`

選單裡的項目 `text` 可以隨意改，但改項目的 `value` 有風險。增加選單項目永遠是安全的；刪掉它們是危險的。

## 確實必須破壞相容性的時候

有時確實沒有相容的路可走。這種情況下，**用新 ID 做一個全新的擴充功能**，把舊的留著不動。如果 `fetch` 需要重新設計，就發佈 `fetch2`，同時讓 `fetch` 繼續能用。

## 下一步

下一步是 C 形積木：[自訂迴圈和條件積木](/building-extensions/custom-c-blocks)。
