---
title: 外掛 API
sidebar_position: 7
---

外掛修改編輯器和播放器。每個外掛是 `scratch-gui/src/addons/addons/` 下的一個資料夾，帶一個產生
的資訊清單，通常還有一個使用者腳本和一個使用者樣式。使用者腳本執行時收到一個 API 物件。本頁是
這個物件的參考，定義在 `scratch-gui/src/addons/api.js` 中。外掛是什麼、怎麼開啟，見
[外掛](/editor/addons)；圍繞它們的框架見[內部原理：外掛系統](/internals/addons-system)。

## 外掛從哪裡來

- `scratch-gui/src/addons/addons/` 存放外掛，目前 98 個資料夾。每個都有一份產生的
  `_manifest_entry.js` 和 `_runtime_entry.js`，與外掛自己的 `userscript.js`、`userstyle.css` 和
  影像放在一起。
- 資訊清單和執行條目由 `src/addons/pull.js` 產生到 `src/addons/generated/addon-manifests.js` 和
  `addon-entries.js`。編輯器匯入的就是這些產生檔案，所以沒有列在裡面的資料夾不會執行。
- 一個資訊清單宣告 `name`、`description`、`tags`、`settings`、`userscripts`、`userstyles`、
  `enabledByDefault`、`editorOnly`，以及可選的 `customCssVariables`。使用者腳本和使用者樣式條目
  各自可以帶一個 `if` 條件。
- 你在執行期自己匯入的外掛是自訂外掛（`src/addons/custom-plugins.js`）。它們使用同樣的資訊清單
  結構，收到同樣的 API 物件。

## 使用者腳本進入點

使用者腳本匯出一個函式，它收到 API 物件。外掛被啟用時，執行器呼叫它一次：

```js
export default async function ({addon, console, global, msg, safeMsg}) {
    const vm = addon.tab.traps.vm;
    // ... modify the editor ...
}
```

| 成員 | 是什麼 |
| --- | --- |
| `addon` | 外掛 API，分為 `addon.tab`、`addon.settings` 和 `addon.self`（見下文）。 |
| `console` | 瀏覽器主控台。 |
| `global` | 全域物件。 |
| `msg(key, vars)` | 來自外掛翻譯的一則訊息，用 `intl-messageformat` 格式化。`key` 按 `<addonId>/<key>` 尋找；加上 `/` 前綴可使用絕對鍵。沒有翻譯時傳回鍵本身。 |
| `safeMsg(key, vars)` | 同樣的尋找，結果做 HTML 轉義，用於放進標記的字串。 |

## addon.tab

`addon.tab` 是伸進頁面的主要表面。它是一個事件目標。

### traps

`tab.traps` 是通往編輯器內部的逃生口：

- `traps.vm`：活的 [`VirtualMachine`](/api-reference/vm-api)。
- `traps.getBlockly()`：在 scratch-blocks 實例載入完成後以它解決。
- `traps.getWorkspace()`：目前的 Blockly 工作區（在它存在之前是 `undefined`）。
- `traps.getPaper()`：在造型分頁開啟造型編輯器後，以 paper.js 作用域解決。找不到目前工具時
  拒絕。
- `traps.getInternalKey(element)`：DOM 元素上的 React 內部實例鍵，用於從你找到的節點讀取元件
  狀態。

### redux

`tab.redux` 是編輯器的 Redux store 封裝：`tab.redux.state` 是目前狀態，
`tab.redux.initialize()` 確保 store 存在，`tab.redux.addEventListener('statechanged', handler)`
中 `handler` 收到事件的 `detail.action` 就是被分派的 action。

### DOM 助手

- `tab.waitForElement(selector, options)`：以第一個之前沒見過的匹配元素解決。選項有
  `markAsSeen`、`condition()`（一個普通謂詞）、`reduxCondition(state)` 和 `reduxEvents`（一個
  action 型別清單，在重新檢查之前先等它們）。
- `tab.appendToSharedSpace({space, element, order, scope})`：把元素插入編輯器一個已知區域，並相對
  其他外掛排序。傳回是否找到該區域。區域有 `stageHeader`、`fullscreenStageHeader`、
  `afterGreenFlag`、`afterStopButton`、`afterSoundTab`、`assetContextMenuAfterExport`、
  `assetContextMenuAfterDelete`、`monitor` 和 `paintEditorZoomControls`；後三個使用 `scope`。
- `tab.displayNoneWhileDisabled(el, options)`：外掛被停用時隱藏 `el`，啟用時把 `options.display`
  設為它的樣式。
- `tab.scratchClass(...names, {others})`：把雜湊過的編輯器類別名（例如 `'green-flag'`）解析成真實
  的執行期類別名，讓你的選擇器能匹配。`others` 追加普通類別名。`tab.scratchClassReady()` 立即
  解決，為對稱性而存在。
- `tab.recolorable()`：一個 `<img>`，其 SVG 會把自己重新著色為目前主題強調色。

### 選單與對話框

- `tab.createBlockContextMenu(callback, {workspace, blocks, flyout, comments})`：把條目加到積木、
  工作區、面板或註解的右鍵選單。`callback(items, block)` 傳回新的條目清單。
- `tab.createEditorContextMenu(callback, options)`：把條目加到編輯器自己的右鍵選單。
- `tab.createModal(title, {isOpen})`、`tab.confirm(...)`、`tab.prompt(...)`：編輯器風格的
  對話框。
- `tab.scratchMessage(id)`：按訊息 id 尋找編輯器的一條本地化字串。

### 剪貼簿

- `tab.copyImage(dataURL)`：把一個 PNG data URL 複製到剪貼簿。傳回 `Promise`，瀏覽器不支援
  寫入剪貼簿時拒絕。

### 模式與語言

- `tab.editorMode`：`'editor'`、`'projectpage'`、`'fullscreen'` 或 `'embed'`。
- `tab.direction`：目前語言的 `'ltr'` 或 `'rtl'`。

### 自訂積木

- `tab.addBlock(procedureCode, {args, displayName, callback})`：新增一個腳本可以呼叫的積木。
  `procedureCode` 使用 `%s`/`%n`/`%b` 佔位符，`args` 給它們命名，`displayName` 改變標籤，
  `callback(args, thread)` 執行這個積木。內裡它呼叫 `vm.addAddonBlock`，所以積木住在
  **外掛**分類（`a-b`）裡，並且能存進專案。
- `tab.getCustomBlock(procedureCode)`：這樣新增的積木的描述元，或 `null`。

## addon.settings

`addon.settings` 讀取外掛自己的設定，如資訊清單中所宣告。它是一個事件目標。

- `settings.get(id)`：某個設定的目前值。寫入設定是設定 UI 的活；這個物件上沒有 setter。
- 監聽 `change` 事件，在使用者改動設定時作出反應：

```js
addon.settings.addEventListener('change', () => {
    const speed = addon.settings.get('speed');
    // ... apply the new value ...
});
```

## addon.self

`addon.self` 是外掛自己的狀態。它是一個事件目標。

- `self.id`：外掛的 ID。
- `self.disabled`：外掛目前是否被停用。
- `self.getResource(path)`：把打包資源路徑（如 `'/icon.svg'`）變成 URL。對外掛沒有打包的資源
  拋出例外。
- 使用者在編輯器開啟時切換外掛，會觸發 `disabled` 和 `reenabled` 事件，這樣外掛不用重新載入就能
  清理或重新套用它的修改：

```js
addon.self.addEventListener('disabled', () => { /* undo changes */ });
addon.self.addEventListener('reenabled', () => { /* redo changes */ });
```

停用還會套用執行器的 `addons-display-none-<id>` 類別，所以你用 `tab.displayNoneWhileDisabled`
註冊過的東西都會消失。

## 使用者樣式

外掛可以附帶 CSS。資訊清單中的使用者樣式在外掛啟用且其 `if` 條件成立時套用；外掛被停用時樣式表
關閉。

設定以自訂屬性形式出現在 `document.documentElement` 上。外掛 ID 和設定 ID 都會轉成駝峰，
所以外掛 `my-addon` 配設定 `my-speed` 得到 `--myAddon-mySpeed`。資訊清單的 `customCssVariables`
新增衍生屬性，每當設定變化時重新計算。支援的 `type` 值有 `alphaBlend`、`alphaThreshold`、
`brighten`、`makeHsv`、`map`、`multiply`、`recolorFilter`、`settingValue`、`ternary` 和
`textColor`。

## 另見

- [外掛](/editor/addons)：面向使用者的功能
- [內部原理：外掛系統](/internals/addons-system)：資訊清單、設定儲存和視窗系統
- [VM API](/api-reference/vm-api)
- [GUI API](/api-reference/gui-api)
