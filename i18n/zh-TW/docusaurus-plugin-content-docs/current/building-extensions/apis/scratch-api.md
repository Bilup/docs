---
title: Scratch 物件 API
sidebar_position: 1
---

# Scratch 物件 API

全域 `Scratch` 物件是擴充功能與 Bilup 對話的方式。它攜帶註冊函式、型別常數、轉換輔助函式，以及（對非沙箱擴充功能而言）對執行環境和許可權 API 的直接存取。

沙箱擴充功能得到的是一個受限的 `Scratch`；執行環境、渲染器和積木工具只提供給非沙箱擴充功能。

## 註冊與結構

```js
(function(Scratch) {
  'use strict';
  class MyExtension {
    getInfo() {
      return {
        id: 'myextension',
        name: 'My Extension',
        blocks: [
          {
            opcode: 'myBlock',
            blockType: Scratch.BlockType.REPORTER,
            text: 'convert [VALUE] to number',
            arguments: { VALUE: { type: Scratch.ArgumentType.STRING, defaultValue: '42' } }
          }
        ]
      };
    }
    myBlock(args) {
      return Scratch.Cast.toNumber(args.VALUE);
    }
  }
  Scratch.extensions.register(new MyExtension());
})(Scratch);
```

- `Scratch.extensions.register(instance)`：註冊你的擴充功能。只呼叫一次。
- `Scratch.extensions.unsandboxed`：以非沙箱方式執行時為 `true`。在使用任何僅限非沙箱的 API 之前先檢查它。

## 型別常數

### Scratch.BlockType

| 常數 | 值 | 含義 |
|:--|:--|:--|
| `COMMAND` | `command` | 堆疊積木，沒有傳回值 |
| `REPORTER` | `reporter` | 傳回字串或數字的圓形積木 |
| `BOOLEAN` | `Boolean` | 傳回 true/false 的六邊形積木 |
| `HAT` | `hat` | 有條件地啟動一段堆疊（見[事件和帽子](/building-extensions/hats)） |
| `EVENT` | `event` | 在事件發生時啟動一段堆疊；沒有函式 |
| `CONDITIONAL` | `conditional` | `if`/`else` 風格的 C 積木（見[自訂 C 積木](/building-extensions/custom-c-blocks)） |
| `LOOP` | `loop` | `repeat`/`forever` 風格的 C 積木 |
| `BUTTON` | `button` | 積木區裡的按鈕，不是真正的積木 |
| `LABEL` | `label` | 積木區裡的文字標籤，不是真正的積木 |
| `XML` | `xml` | 原始 Blockly XML |

### Scratch.ArgumentType

`STRING`、`NUMBER`、`BOOLEAN`、`COLOR`、`ANGLE`、`MATRIX`、`NOTE`、`COSTUME`、`SOUND`、`IMAGE`。每個型別接受什麼，見[處理輸入](/building-extensions/inputs)。

### Scratch.TargetType

`SPRITE`（`'sprite'`）和 `STAGE`（`'stage'`），與積木的 `filter` 一起使用。

### Scratch.BlockShape

`ROUND`、`SQUARE` 和 `HEXAGONAL`。把它與積木的 `blockShape` 一起使用，可以覆寫 `blockType` 通常賦予它的外形。見[雜項 API](/building-extensions/assorted-apis#blockshape)。

## Scratch.Cast

Scratch 語義的轉換。完整細節見[工具 API 頁面](/building-extensions/apis/utility-apis)。

```js
Scratch.Cast.toNumber('3.14');   // 3.14
Scratch.Cast.toString(42);       // '42'
Scratch.Cast.toBoolean('false'); // false
Scratch.Cast.compare('10', '9'); // > 0
```

## Scratch.vm（僅限非沙箱）

執行環境實例。完整介面見 [VM API 頁面](/building-extensions/apis/vm-api)。

```js
const vm = Scratch.vm;
const runtime = vm.runtime;

vm.greenFlag();
vm.stopAll();
vm.setTurboMode(true);

runtime.targets;               // all sprites and the stage
runtime.getTargetForStage();   // the stage
vm.editingTarget;              // sprite selected in the editor

runtime.on('PROJECT_RUN_START', () => { /* ... */ });
```

## Scratch.renderer（僅限非沙箱）

WebGL 渲染器。見[渲染器 API 頁面](/building-extensions/apis/renderer-api)。

```js
const renderer = Scratch.renderer;
renderer.draw();
const canvas = renderer.canvas;
```

## 積木工具（僅限非沙箱）

非沙箱積木函式會收到第二個參數 `util`，它只在積木執行期間有效（見[非沙箱擴充功能](/building-extensions/unsandboxed)）。

```js
myBlock(args, util) {
  const target = util.target;   // the sprite running the block
  const runtime = util.runtime; // the runtime
  const thread = util.thread;   // the running thread
  const frame = util.stackFrame; // scratch space for this block invocation
}
```

常見用法：

```js
// Target properties
util.target.x; util.target.y; util.target.direction; util.target.size;
util.target.setXY(100, 50);
util.target.setDirection(90);

// Variables and lists (type '' for a variable, 'list' for a list)
const v = util.target.lookupVariableByNameAndType('score', '');
if (v) v.value = 100;

// Start hat/event scripts (see the Events and hats page)
util.startHats('event_whenbroadcastreceived', { BROADCAST_OPTION: 'go' });

// C-block branches (see the Custom C blocks page)
util.startBranch(1, true);
```

## 許可權 API（僅限非沙箱）

非沙箱擴充功能在存取網路或外部世界之前必須先請求。原因和做法見[非沙箱擴充功能](/building-extensions/unsandboxed)。

```js
// Network
if (await Scratch.canFetch(url)) { /* WebSocket, Image, etc. */ }
const res = await Scratch.fetch(url);

// Windows / navigation
if (await Scratch.canOpenWindow(url)) { /* ... */ }
await Scratch.openWindow(url);
if (await Scratch.canRedirect(url)) { /* ... */ }
await Scratch.redirect(url);

// Files
if (await Scratch.canDownload(url, 'data.csv')) { /* ... */ }
await Scratch.download(url, 'data.csv');

// Devices
await Scratch.canRecordAudio();
await Scratch.canRecordVideo();
await Scratch.canReadClipboard();
await Scratch.canNotify();
await Scratch.canGeolocate();
await Scratch.canEmbed(url);
```

在沙箱擴充功能中這些名稱仍然存在，所以共用的程式碼路徑不會崩潰，但裝置檢查全部傳回 `false`，`Scratch.fetch` 只是對 `fetch` 的透傳，而 `Scratch.openWindow`、`Scratch.redirect` 和 `Scratch.download` 會以錯誤拒絕。

## 翻譯

`Scratch.translate` 把字串標記為待翻譯。沙箱和非沙箱擴充功能都能使用它，簽名相同。傳入一個帶有 `default` 和 `id`（可選 `description`）的物件，再加上插值：

```js
const message = Scratch.translate({
  id: 'myextension.hello',
  default: 'Hello {name}!',
  description: 'Greeting'
}, { name: args.NAME });
```

擴充功能庫中的擴充功能把翻譯的鍵設為 `<extensionID>@<translationsID>`，`Scratch.translate` 會查找 `@` 之後的部分。

## 直接編輯 Blockly

深入的編輯器自訂可以存取全域 `window.Blockly`，編輯器自帶的附加元件就是這麼做的。`window.Blockly.getMainWorkspace()` 傳回工作區。細節見 [GUI API](/api-reference/gui-api)。

## 另見

- [VM API](/building-extensions/apis/vm-api)
- [渲染器 API](/building-extensions/apis/renderer-api)
- [音效 API](/building-extensions/apis/audio-api)
- [工具 API](/building-extensions/apis/utility-apis)
