---
title: 擴充功能 API
sidebar_position: 4
---

一個擴充功能給積木面板加上一類積木。本頁是面向作者的執行環境 API 參考：全域 `Scratch` 物件、
`BlockType` 和 `ArgumentType` 列舉，以及註冊進入點。逐步教學請從
[建置擴充功能](/building-extensions/introduction)開始。

一個擴充功能是一個類別，帶一個描述其積木的 `getInfo()` 方法，以及每個積木對應一個方法。它透過
`Scratch.extensions.register` 註冊自己。

```js
class MyExtension {
    getInfo () {
        return {
            id: 'myextension',
            name: 'My Extension',
            color1: '#ff4c4c',
            blocks: [
                {
                    opcode: 'addTwo',
                    blockType: Scratch.BlockType.REPORTER,
                    text: 'add [A] and [B]',
                    arguments: {
                        A: {type: Scratch.ArgumentType.NUMBER, defaultValue: 1},
                        B: {type: Scratch.ArgumentType.NUMBER, defaultValue: 2}
                    }
                }
            ]
        };
    }
    addTwo (args) {
        return Scratch.Cast.toNumber(args.A) + Scratch.Cast.toNumber(args.B);
    }
}
Scratch.extensions.register(new MyExtension());
```

## `Scratch` 物件

擴充功能總是將 `Scratch` 視為全域：在沙箱化的 worker 裡，或在非沙箱擴充功能所在的頁面裡。它
始終存在的成員來自 `scratch-vm/src/extension-support/tw-extension-api-common.js`：

- `Scratch.ArgumentType`、`Scratch.BlockType`、`Scratch.BlockShape`、`Scratch.TargetType`：
  下面的列舉。
- `Scratch.Cast`：積木用來正規化輸入的[型別轉換助手](/api-reference/utilities)。用它們，而不是
  裸的 `Number(...)`/`String(...)`。
- `Scratch.external`：擴充功能資源的載入器。`importModule(url)` 動態匯入一個 ES 模組，
  `fetch(url)` 傳回經過驗證的 `Response`，`dataURL(url)`、`blob(url)` 和
  `evalAndReturn(url, expression)` 取得一個腳本並傳回其中某個運算式的值。URL 必須是絕對位址，
  並以 `http:`、`https:`、`data:` 或 `blob:` 開頭。

非沙箱擴充功能得到更多，在腳本執行時按擴充功能追加
（`tw-unsandboxed-extension-runner.js`）：

- `Scratch.extensions.register(extensionObject)`：註冊你的擴充功能。在這個環境裡
  `Scratch.extensions.unsandboxed` 為 `true`。
- `Scratch.vm`：活的 [`VirtualMachine`](/api-reference/vm-api)。
- `Scratch.renderer`：掛載的渲染器。
- `Scratch.translate`：用於本地化字串的 `format-message` 助手；編輯器切換語言時它會重新讀取
  VM 語言。
- 權限檢查（各自傳回 `Promise<boolean>`）：`Scratch.canFetch(url)`、
  `Scratch.canOpenWindow(url)`、`Scratch.canRedirect(url)`、`Scratch.canDownload(url, name)`、
  `Scratch.canEmbed(url)`、`Scratch.canRecordAudio()`、`Scratch.canRecordVideo()`、
  `Scratch.canReadClipboard()`、`Scratch.canNotify()`、`Scratch.canGeolocate()`。`data:` 和
  `blob:` URL 總是允許取得；`javascript:` URL 總是被拒絕。
- 受保護的操作（先檢查對應權限，再執行）：`Scratch.fetch(url, options)`、
  `Scratch.download(url, file)`、`Scratch.openWindow(url, features)`、`Scratch.redirect(url)`。

網路和視窗存取一律走這些助手。它們詢問 VM 的安全管理器，使用者因此能一直控制擴充功能可以觸及
什麼。見[沙箱與非沙箱](/building-extensions/unsandboxed)。

一個腳本可以註冊多個擴充功能。載入器收集傳給 `register` 的每個物件，在最後一個之後短暫等待，
以免非同步註冊遺失，30 秒後放棄。舊的 ScratchX 腳本可以呼叫
`ScratchExtensions.register(name, descriptor, extensionObject)`；那只是
`Scratch.extensions.register(extensionObject)` 的一層薄薄別名。

### 沙箱拿走了什麼

在沙箱化的 worker（`extension-worker.js`）裡，同樣的名字存在，但答案固定：`Scratch.canFetch`
解決為 `true`，`Scratch.fetch` 直接呼叫 `fetch`，其他每個權限檢查都解決為 `false`，
`Scratch.download`、`Scratch.openWindow` 和 `Scratch.redirect` 拒絕，而且沒有 `Scratch.vm` 或
`Scratch.renderer`。如果你的擴充功能需要這些，就選非沙箱載入。見
[沙箱與非沙箱](/building-extensions/unsandboxed)。

## `getInfo()` 的欄位

| 欄位 | 含義 |
| --- | --- |
| `id` | 必填，字母和數字。它是每個積木 opcode 的前綴。 |
| `name` | 分類名；預設等於 `id`。 |
| `blocks` | 積木描述元。 |
| `menus` | 參數使用的具名下拉選單。選單要么是一個條目陣列，要么是 `{items, acceptReporters}`，要么是 `{items: 'methodName'}` 以便在選單開啟時計算條目。 |
| `color1`/`color2`/`color3` | 分類顏色；省略的顏色使用預設擴充功能配色。 |
| `blockIconURI`/`menuIconURI` | 積木和分類的圖示。 |
| `showStatusButton` | 新增連接/斷開狀態按鈕（硬體擴充功能）。 |
| `docsURI` | 給分類新增一個「開啟文件」按鈕。 |
| `customFieldTypes` | 自訂欄位型別，帶 `output`、`outputShape` 和 `implementation`。 |

## BlockType

來自 `extension-support/block-type.js`：

| 值 | 含義 |
| --- | --- |
| `BlockType.COMMAND`（`'command'`） | 執行一個動作的堆疊積木。 |
| `BlockType.REPORTER`（`'reporter'`） | 傳回數字或字串。 |
| `BlockType.BOOLEAN`（`'Boolean'`） | 傳回真/假的六邊形報告積木。 |
| `BlockType.HAT`（`'hat'`） | 條件變為真時啟動一段堆疊。 |
| `BlockType.EVENT`（`'event'`） | 沒有實作的帽子積木；匹配的事件被觸發時執行。 |
| `BlockType.CONDITIONAL`（`'conditional'`） | C 形積木；可能執行一個分支，然後繼續。 |
| `BlockType.LOOP`（`'loop'`） | C 形積木；每次分支執行後重新求值。 |
| `BlockType.BUTTON`（`'button'`） | 一個面板按鈕，不是可執行的積木。 |
| `BlockType.LABEL`（`'label'`） | 面板上的一段文字標籤，不是積木。 |
| `BlockType.XML`（`'xml'`） | 任意 scratch-blocks XML。 |

## ArgumentType

來自 `extension-support/argument-type.js`。型別決定參數顯示哪種輸入編輯器：

| 值 | 顯示的輸入 |
| --- | --- |
| `ArgumentType.NUMBER`（`'number'`） | 數字欄位。 |
| `ArgumentType.STRING`（`'string'`） | 文字欄位。 |
| `ArgumentType.BOOLEAN`（`'Boolean'`） | 六邊形布林槽（沒有預設值）。 |
| `ArgumentType.ANGLE`（`'angle'`） | 帶角度選擇器的數字欄位。 |
| `ArgumentType.COLOR`（`'color'`） | 顏色選擇器。 |
| `ArgumentType.MATRIX`（`'matrix'`） | 5x5 矩陣欄位。 |
| `ArgumentType.NOTE`（`'note'`） | 鋼琴音符選擇器。 |
| `ArgumentType.IMAGE`（`'image'`） | 積木標籤裡的內嵌影像（不是真正的輸入）。 |
| `ArgumentType.COSTUME`（`'costume'`） | 目前目標造型的下拉選單。 |
| `ArgumentType.SOUND`（`'sound'`） | 目前目標音效的下拉選單。 |

在 `getInfo` 裡，每個參數條目接受 `type`、可選的 `defaultValue`，以及可選的 `menu`（擴充功能
`menus` 中定義的選單名）。

## TargetType 與 BlockShape

來自 `extension-support/target-type.js`：`TargetType.SPRITE`（`'sprite'`）和
`TargetType.STAGE`（`'stage'`）。用於篩選欄位，例如積木的 `filter` 陣列。

來自 `extension-support/tw-block-shape.js`：`BlockShape.HEXAGONAL`、`BlockShape.ROUND` 和
`BlockShape.SQUARE`，即 scratch-blocks 使用的數值輸出形狀。自訂欄位型別接受其中之一作為
`outputShape`。

## 積木方法

每個積木的 `opcode` 對應擴充功能實例上的一個方法，除非描述元用 `func` 指定了別的方法名。它收到
`(args, util)`：

- `args`：以參數名為鍵的物件，持有目前輸入值（用 `Scratch.Cast` 轉換）。
- `util`：積木工具集。`util.target` 是執行中的目標，`util.thread` 是執行緒，`util.runtime` 是
  執行環境。控制流助手有 `util.yield()`、`util.yieldTick()`、用於 C 形積木的
  `util.startBranch(n, isLoop)`、`util.startProcedure(code)`、
  `util.startHats(opcode, fields, target)`、`util.stopThisScript()`、
  `util.stopOtherTargetThreads()` 和 `util.stopAll()`。迴圈狀態存在 `util.stackFrame` 裡，
  `util.ioQuery(device, func, args)` 讀取一個 I/O 裝置。見[執行緒](/api-reference/threads)和
  [自訂 C 形積木](/building-extensions/custom-c-blocks)。

報告積木傳回它的值。命令積木不傳回任何東西。傳回 `Promise` 會讓積木變為非同步；執行緒在
`STATUS_PROMISE_WAIT` 中等待，直到它落定。見[非同步性](/building-extensions/async)。

當積木的真實描述元取決於它的變形時，設定 `isDynamic: true`；方法隨後會把那個描述元作為第三個
參數收到。見[進階積木自訂](/building-extensions/advanced-block-customization)。

## 另見

- [建置擴充功能：hello world](/building-extensions/hello-world)
- [積木註冊](/api-reference/block-registration)：`getInfo` 如何變成真實積木
- [實用工具](/api-reference/utilities)：`Cast` 及其夥伴
- [擴充功能用的 Scratch API](/building-extensions/apis/scratch-api)
