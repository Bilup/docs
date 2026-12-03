---
title: 雜項 API
sidebar_position: 12
---

# 雜項 API

現在你已經會寫擴充功能了，這裡再列一些 `getInfo()` 裡和 `Scratch` 物件上可用的選項。除非特別說明，它們在**沙箱和非沙箱**擴充功能裡都能用，並且可以自由組合。

## 積木顏色

`color1`、`color2` 和 `color3` 分別設定積木顏色、輸入顏色和選單顏色。`color1` 應該最亮，`color3` 最暗。用十六進位色值（[下載](/example-extensions/color.js)）：

```js
getInfo() {
  return {
    id: 'colorexample',
    name: 'Color Example',
    color1: '#ff0000',
    color2: '#00ff00',
    color3: '#0000ff',
    blocks: [ /* ... */ ]
  };
}
```

其他積木配色模式（高對比、深色以及各種附加元件的預設）會根據這些值自動產生。

## docsURI

`docsURI` 會在擴充功能的積木清單頂端加一個按鈕，點了開啟一個文件頁面：

```js
getInfo() {
  return {
    id: 'hellodocs',
    name: 'Hello Docs!',
    docsURI: 'https://example.com/my-extension-docs',
    blocks: [ /* ... */ ]
  };
}
```

## disableMonitor

Bilup 會自動給任何沒有輸入的 `REPORTER` 積木（而且和 Scratch 不同，`BOOLEAN` 積木也算）旁邊提供一個監視器核取方塊。在積木上設 `disableMonitor: true` 就能隱藏這個核取方塊（[下載](/example-extensions/unmonitorable.js)）。注意這並不會移除別人用舊版擴充功能已經建立好的監視器。

## blockShape

報告積木的輪廓跟著它的 `blockType` 走：`REPORTER` 是圓形，`BOOLEAN` 是六邊形。把 `blockShape` 設成 `Scratch.BlockShape.SQUARE`、`ROUND` 或 `HEXAGONAL` 可以覆寫這個行為，比如當一個報告積木回傳的是文字而不是數字時：

```js
{
  opcode: 'getVersion',
  blockType: Scratch.BlockType.REPORTER,
  blockShape: Scratch.BlockShape.SQUARE,
  text: 'version'
}
```

## Scratch.Cast

Scratch 有自己的型別轉換和比較規則，怪癖不少。與其自己重新發明一套，不如用 `Scratch.Cast`（[下載](/example-extensions/cast.js)）：

```js
toNumber({INPUT})   { return Scratch.Cast.toNumber(INPUT); }
castToString({INPUT}) { return Scratch.Cast.toString(INPUT); }
toBoolean({INPUT})  { return Scratch.Cast.toBoolean(INPUT); }

compare({A, B}) {
  const c = Scratch.Cast.compare(A, B);
  // Use < 0, > 0, or === 0. Do NOT use === 1 or === -1.
  if (c === 0) return 'Equal';
  return c > 0 ? 'A is greater' : 'B is greater';
}
```

完整參考在[工具 API 頁面](/building-extensions/apis/utility-apis)。

## hideFromPalette

`hideFromPalette: true` 會把積木從積木區裡隱藏起來，但不刪掉它，所以專案裡既有的副本還能繼續運作。這是做[向後相容改動](/building-extensions/compatibility)的主要工具。載入 [hidden-1.js](/example-extensions/hidden-1.js) 並用它的積木存一個專案，然後載入 [hidden-2.js](/example-extensions/hidden-2.js)（同一個擴充功能，積木已隱藏）並重新開啟那個專案：既有的積木照樣能跑，但它從積木區裡消失了。

## filter

如果一個積木只在角色裡有意義，或者只在舞臺上有意義，就把 `filter` 設成一個包含 `Scratch.TargetType.SPRITE` 或 `Scratch.TargetType.STAGE` 的陣列（[下載](/example-extensions/filter.js)）：

```js
{
  opcode: 'sprites',
  blockType: Scratch.BlockType.COMMAND,
  text: 'available in ONLY sprites',
  filter: [Scratch.TargetType.SPRITE]
}
```

`filter` 只影響積木出現在哪個積木區裡。透過拖放或者背包，積木仍然可能跑到「錯誤」的目標裡，所以真正要緊的時候你的程式碼還是得檢查 `util.target.isStage`。`filter: []` 也能把積木從所有積木區裡隱藏掉，但把話說清楚，這種情況請用 `hideFromPalette`。

## 圖示

有三種掛圖片的方式：

- 擴充功能上的 `menuIconURI`：積木區裡顯示的圖片。它沒有時會退回 `blockIconURI`，再沒有就退回一個純色圓。
- 擴充功能上的 `blockIconURI`：每個積木的預設圖示。
- 積木上的 `blockIconURI`：為那個積木覆寫擴充功能的圖示。

每一個都必須是 [data: URL](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs)。優先使用 SVG；至少 64x64 的 PNG 或 JPG 也可以。保持正方形。見 [icons.js](/example-extensions/icons.js)。

## 內嵌圖片

給參數設定 `Scratch.ArgumentType.IMAGE` 型別並帶一個 `dataURI`，就能把圖片放進積木裡。設 `flipRTL: true` 可以在由右至左書寫的語言裡鏡像它。見 [inline-images.js](/example-extensions/inline-images.js)。

## 分隔線

要把積木區裡的積木分組隔開，就在 `blocks` 陣列裡放一個字串 `'---'`（[下載](/example-extensions/separators.js)）：

```js
blocks: [
  { opcode: 'block1', blockType: Scratch.BlockType.COMMAND, text: 'group 1' },
  '---',
  { opcode: 'block2', blockType: Scratch.BlockType.COMMAND, text: 'group 2' }
]
```

## 終端積木

`isTerminal: true` 讓別的積木不能再接到某個 `COMMAND` 積木下面（[下載](/example-extensions/terminal.js)）。它看起來像「停止全部」，但它並不停止指令；它只擋住底部連接埠。放在迴圈末端的終端積木不會自己把迴圈停掉。

## 下一步

下一步是[事件積木和帽子積木](/building-extensions/hats)（如果你跳著看了），或者 [API 參考頁面](/building-extensions/apis/scratch-api)，那裡有 `Scratch` 物件、VM、渲染器和音訊引擎的完整介面。
