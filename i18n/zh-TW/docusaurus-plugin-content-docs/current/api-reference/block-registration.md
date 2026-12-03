---
title: 積木註冊
sidebar_position: 5
---

積木以兩種方式進入面板：內建分類在執行環境啟動時作為內部積木套件註冊，擴充功能則透過同一條
管線註冊它們的積木 —— 這條管線把一個 `getInfo()` 描述元變成真實的 scratch-blocks。本頁描述這
在 `scratch-vm/src/engine/runtime.js` 中如何發生。

## 內建積木套件

核心分類（動作、外觀、音效、事件、控制、偵測、運算、變數和自訂積木）是
`scratch-vm/src/blocks/scratch3_*.js` 中的普通類別。建構時，執行環境呼叫
`_registerBlockPackages()`，它實例化每個套件，並從中收集四樣東西：

- `getPrimitives()`：opcode 到實作函式的對映。它們存進 `runtime._primitives`，以 opcode 為鍵
  （例如 `motion_movesteps`），直譯器呼叫的就是它們。
- `getHats()`：帽子積木的元資料，存進 `runtime._hats`。一個帽子條目有 `edgeActivated` 和
  `restartExistingThreads`；邊沿觸發的 opcode 還會快取在 `runtime._edgeActivatedHats` 中。
- `getMonitored()`：哪些報告積木可以顯示為舞臺監視器，合併進 `runtime.monitorBlockInfo`。
- 套件物件本身，傳給 `compilerRegisterExtension(name, object)`，它把套件以 `ext_<name>` 掛到
  執行環境上，使編譯後的程式碼能觸及它。

一個 opcode 是分類名和積木名用底線連接，比如 `looks_sayforsecs`。面板裡積木的形狀、標籤和輸入
來自 `scratch-blocks` 套件中的 scratch-blocks 定義；VM 側只提供 opcode 及其行為。

## 擴充功能積木

擴充功能不編輯那些檔案。它們在 `getInfo()` 裡描述自己的積木，並用
`Scratch.extensions.register` 註冊（見[擴充功能 API](/api-reference/extension-api)）。擴充功能
管理器隨後：

1. 在 `_prepareExtensionInfo` 中驗證描述元：`id` 必須是字母和數字，`name` 預設取 `id`，每個
   積木都得到預設值（`blockType: command`、`terminal: false`、`blockAllThreads: false`、
   `arguments: {}`、`text` 預設取 opcode）。簡寫選單（`items` 是裸陣列）會被正規化，`items` 是
   字串的選單會綁定到擴充功能物件上的一個方法，以便在選單開啟時計算。裸 `'---'` 條目保留為
   分隔符。
2. 呼叫執行環境的 `_registerExtensionPrimitives(extensionInfo)`，它用擴充功能的 `id`、`name`、
   狀態按鈕、圖示 URI 和顏色（`color1`/`color2`/`color3`，回落到預設擴充功能顏色）建置分類
   描述元，然後推到 `runtime._blockInfo` 上。
3. 用 `_fillExtensionCategory` 填充分類：先是選單和自訂欄位型別，然後當擴充功能宣告了
   `docsURI` 時是一個文件按鈕，然後每個積木都經過 `_convertForScratchBlocks`（它會分派到 label、
   button、XML 和分隔符轉換器，否則用 `_convertBlockForScratchBlocks` 建置 scratch-blocks 的
   JSON 和 XML）。
4. 註冊結果：每個轉換後積木的 `func` 以 `<extensionId>_<opcode>` 為鍵放進 `runtime._primitives`，
   帽子積木帶著來自 `isEdgeActivated` 的 `edgeActivated` 和來自 `shouldRestartExistingThreads` 的
   `restartExistingThreads` 放進 `runtime._hats`，`conditional`/`loop` 積木放進
   `runtime._flowing`。
5. 為每個自訂欄位型別發出 `EXTENSION_FIELD_ADDED`，並用完成的分類發出 `EXTENSION_ADDED`，
   好讓 GUI 把它加到面板。

重新載入擴充功能的積木會呼叫 `_refreshExtensionPrimitives`，它重建分類並發出
`BLOCKSINFO_UPDATE`。重新排序會呼叫 `_setExtensionOrder` 並發出 `EXTENSIONS_REORDERED`。移除
一個會呼叫 `_unregisterExtensionPrimitives`，它丟掉分類並刪除所有以該擴充功能前綴開頭的
`_primitives`、`_hats` 和 `_flowing` 條目，然後發出 `EXTENSION_REMOVED`。見
[事件](/api-reference/events)。

## 一個積木描述元

`getInfo()` 的 `blocks` 陣列中每個條目長這樣：

```js
{
    opcode: 'doThing',
    blockType: Scratch.BlockType.COMMAND,
    text: 'do thing with [INPUT]',
    arguments: {
        INPUT: {
            type: Scratch.ArgumentType.STRING,
            defaultValue: 'hello'
        }
    }
}
```

執行環境用擴充功能 ID 給 opcode 加命名空間，所以擴充功能 `myext` 上的 `doThing` 變成 opcode
`myext_doThing`，積木執行時呼叫擴充功能實例的 `doThing` 方法。`text` 中的佔位符（如 `[INPUT]`）
與 `arguments` 中的鍵相匹配。

執行環境可選的積木欄位：

| 欄位 | 作用 |
| --- | --- |
| `func` | 方法名，當它與 `opcode` 不同時使用。 |
| `isDynamic` | 每次執行時讀取 `args.mutation.blockInfo` 取得真實描述元。 |
| `blockIconURI` | 單積木圖示，回落到分類的圖示。 |
| `color1`/`color2`/`color3` | 單積木顏色。 |
| `isEdgeActivated`、`shouldRestartExistingThreads` | 帽子積木行為。 |
| `hideFromPalette`、`filter` | 把積木排除出面板，或限制它只用於 `TargetType.SPRITE` / `TargetType.STAGE`（`getBlocksXML` 會同時套用兩者）。 |
| `terminal`、`blockAllThreads` | 隨積木資訊一起透傳。 |

按鈕、標籤和 XML 積木在 `blocks` 裡用同樣的方式描述，型別分別是 `BlockType.BUTTON`、
`BlockType.LABEL` 和 `BlockType.XML`；`'---'` 畫一條分隔線。

## 編譯積木

直譯器路徑直接使用積木方法。對於想讓積木透過 Bilup 的 JavaScript 編譯器執行的擴充功能，
`vm.exports.compiler.register(extensionId, blocks)` 按 opcode 註冊一個描述元，帶 `type` 和一個
`compile` 函式。可接受的型別是 `vm.exports.compiler.types`：`any`、`number`、`numberOrNaN`、
`string`、`boolean`、`command`。註冊會使編譯器快取失效。見
[編譯擴充功能](/building-extensions/compiled/overview)。

## 另見

- [擴充功能 API](/api-reference/extension-api)
- [執行緒](/api-reference/threads)：註冊的積木如何執行
- [事件](/api-reference/events)
- [建置自訂 C 形積木](/building-extensions/custom-c-blocks)
