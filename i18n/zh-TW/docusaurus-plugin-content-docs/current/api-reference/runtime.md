---
title: 執行環境 API
sidebar_position: 5.5
---

`Runtime`（`scratch-vm/src/engine/runtime.js`）是真正執行專案的引擎。
[`VirtualMachine`](/api-reference/vm-api) 持有一個它，並作為 `vm.runtime` 暴露；擴充功能拿到的
則是 `Scratch.vm.runtime`。它持有每個目標、推進[執行緒](/api-reference/threads)、把輸入路由過
IO 裝置，並發出編輯器監聽的[事件](/api-reference/events)。

`Runtime` 繼承 Node 的 `EventEmitter`（`events` 模組），所以 `runtime.on(name, handler)` 和
`runtime.emit(...)` 直接可用。VM 以同樣的名字再發出大多數執行環境事件，所以 UI 程式碼通常監聽
`vm`；想要原始事件流的擴充功能和內部程式碼監聽 `runtime`。

本頁涵蓋擴充功能或 `window.vm` 主控台可以安全觸及的執行環境表面。任何以 `_` 開頭的內容都是內部
的，不在這裡。

## 目標

「目標」是一個角色或舞臺（一個 `RenderedTarget`）。執行環境按執行順序保存它們。

- `runtime.targets`：所有目標的陣列，包括分身，按圖層/執行順序。
- `runtime.executableTargets`：同樣的目標，按腳本執行的順序。
- `runtime.getTargetForStage()`：舞臺目標，沒有則 `undefined`。
- `runtime.getSpriteTargetByName(name)`：第一個叫這個名字的原始（非分身）角色。
- `runtime.getTargetById(id)`：按 ID 取目標，透過快取。
- `runtime.getTargetByDrawableId(drawableID)`：擁有某個渲染器可繪製對象的目標。
- `runtime.getEditingTarget()`：編輯器中目前選取的目標，或 `undefined`。
- `runtime.setEditingTarget(target)`：VM 從 `setEditingTarget` 呼叫的東西，讓目標級的擴充功能
  工作在重建工作區之前開始。
- `runtime.addTarget(target)` / `runtime.disposeTarget(target)` / `runtime.stopForTarget(target)`：
  底層目標管理。

```js
// In the editor console:
window.vm.runtime.getTargetForStage();
window.vm.runtime.getSpriteTargetByName('Sprite1');
```

## 分身

- `runtime.clonesAvailable()`：是否還能建立另一個分身（計數達到 `runtimeOptions.maxClones` 時
  為 `false`，預設 300）。
- `runtime.changeCloneCounter(delta)`：調整即時分身計數。分身和刪除此分身積木會呼叫它；你很少
  需要直接用它。

分身是 `runtime.targets` 裡的普通目標；`stopAll()` 會銷毀每個非原始的目標。

## IO 裝置

`runtime.ioDevices` 把虛擬輸入裝置分組。積木讀取它們；宿主透過
[`vm.postIOData(device, data)`](/api-reference/vm-api) 餵給它們。

| 裝置 | 來源 | 值得注意的讀取 |
| --- | --- | --- |
| `keyboard` | `io/keyboard.js` | `getKeyIsDown(key)`、`getLastKeyPressed()`、`hasUsedKey(key)` |
| `mouse` | `io/mouse.js` | `getScratchX()`、`getScratchY()`、`getIsDown()`、`getButtonIsDown(button)` |
| `mouseWheel` | `io/mouseWheel.js` | 把滾輪移動變成上/下方向鍵帽子積木 |
| `clock` | `io/clock.js` | `projectTimer()`、`resetProjectTimer()`、`pause()`、`resume()` |
| `cloud` | `io/cloud.js` | 雲端變數請求 |
| `userData` | `io/userData.js` | `getUsername()` |
| `video` | `io/video.js` | 視訊偵測擴充功能使用的攝影機影格 |

## 專案計時器

Scratch 的 `timer` 積木讀取 `runtime.ioDevices.clock`：

- `runtime.ioDevices.clock.projectTimer()`：自上回重置以來的秒數。
- `runtime.ioDevices.clock.resetProjectTimer()`：重置為零。`greenFlag()` 會自動做這件事。

## 綠旗與停止

- `runtime.greenFlag()`：停止一切，重置專案計時器，告訴每個目標旗幟被按下，並觸發
  `event_whenflagclicked` 帽子積木。在停止之後發出 `PROJECT_START`。這就是 `vm.greenFlag()`
  呼叫的東西。
- `runtime.stopAll()`：發出 `PROJECT_STOP_ALL`，銷毀所有分身，停止活動執行緒，清空執行緒清單和
  執行緒對映表，並把執行緒釋放回池。這就是停止按鈕和 `vm.stopAll()` 做的事。

## 啟動執行緒（帽子積木）

- `runtime.startHats(requestedHatOpcode, optMatchFields, optTarget)`：為每個頂部積木是帶
  `requestedHatOpcode` 的帽子的腳本啟動一個執行緒。`optMatchFields` 按欄位值篩選（比較之前值會
  就地轉成大寫，所以廣播和按鍵只觸發正確的腳本）；`optTarget` 把它限制在一個目標上。傳回新
  執行緒的陣列，當 opcode 不是已知帽子時傳回 `undefined`。它遵守帽子的
  `restartExistingThreads` 元資料：`true` 會重啟匹配的執行中執行緒，`false` 會在已有執行緒執行
  時跳過啟動。新啟動的執行緒在正常排程之前先走一步，好讓邊沿觸發的帽在同一個影格裡看到它的
  邊沿。帶 `HAT`/`EVENT` 積木的擴充功能就是這樣讓自己的帽子積木觸發的。見
  [積木註冊](/api-reference/block-registration)。
- `runtime.allScriptsDo(fn, optTarget)` / `runtime.allScriptsByOpcodeDo(opcode, fn, optTarget)`：
  走訪每個頂層腳本（可選地按頂部積木 opcode 篩選）。`startHats` 建立在第二個之上。
- `runtime.toggleScript(topBlockId, opts)`：從頂部積木啟動一個腳本，或如果它已在執行則停止 ——
  就像在編輯器裡點它一樣。`opts.target` 選目標，`opts.stackClick` 標記這是一次點擊而不是帽子。
- `runtime.addMonitorScript(topBlockId, optTarget)`：排隊一個更新監視器的腳本。

這個引擎裡沒有 `startHatsWithParams` 方法；改用 `startHats` 的 `optMatchFields` 傳欄位匹配器。

## 事件

`Runtime` 發出大量事件；擴充功能與宿主最常用的是這些：

| 事件 | 觸發時機 |
| --- | --- |
| `PROJECT_START` | 綠旗被按下。 |
| `PROJECT_STOP_ALL` | 停止按鈕被按下（或 `stopAll()` 執行）。 |
| `PROJECT_RUN_START` | 執行緒在這一 tick 從閒置變為活動。 |
| `PROJECT_RUN_STOP` | 這一 tick 最後一個非監視器執行緒結束。 |
| `PROJECT_LOADED` | 專案載入完成。 |
| `PROJECT_CHANGED` | 專案以影響序列化的方式被編輯。 |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo 模式切換。 |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | 排程器每一步的前後。 |

`PROJECT_RUN_START` / `PROJECT_RUN_STOP` 是依據非監視器執行緒計數邊沿觸發的，所以它們在每次
閒置/活動轉換時觸發一次，而不是每個執行緒一次。完整清單見[事件](/api-reference/events)。

## 監視器

監視器是舞臺上顯示的值觀察器。執行環境持有它們的狀態，編輯器根據 `MONITORS_UPDATE` 事件渲染。

- `runtime.requestAddMonitor(monitorRecord)`：新增一個監視器（如果 ID 已存在則就地更新）。
- `runtime.requestUpdateMonitor(delta)`：按 ID 修補已有監視器；傳回它是否存在。
- `runtime.requestRemoveMonitor(id)`：移除一個。
- `runtime.requestShowMonitor(id)` / `runtime.requestHideMonitor(id)`：設定可見性；各自傳回監視器
  是否存在。
- `runtime.getMonitorState()`：目前的監視器狀態對映表。

## 視覺報告

- `runtime.visualReport(target, blockId, value)`：在被點擊的報告積木旁顯示一個值氣泡。只有當
  `target` 是編輯目標時才報告；發出 `VISUAL_REPORT`，帶 `{id, value}`，其中值被轉成字串。
  在工作區點報告積木時會替你呼叫。兩參數形式 `(blockId, value)` 仍為舊編譯器 API 接受。

## 重繪

- `runtime.requestRedraw()`：標記螢幕必須重繪，排程器本影格才會繼續做更多工作。改變了可見內容的
  積木會呼叫它；一旦請求重繪，排程器就停止本影格的推進（除非 Turbo 模式開啟）。見
  [執行緒：排程器](/api-reference/threads#the-sequencer)。

## Turbo 與編譯器開關

這些由引擎讀取，透過 VM 的 setter 設定（它們也會發出變化事件）：

- `runtime.turboMode`：迴圈不向重繪讓出時為 `true`。透過
  [`vm.setTurboMode`](/api-reference/vm-api) 設定。
- `runtime.runtimeOptions`：`{maxClones, miscLimits, fencing, caseSensitiveLists,
  unsafeOptimisations}`。透過 `vm.setRuntimeOptions` 設定；`fencing` 也會作為
  `offscreenTouching` 推給渲染器。
- `runtime.compilerOptions`：`{enabled, warpTimer}`。透過 `vm.setCompilerOptions` 設定。
  `enabled` 是 [JavaScript 編譯器](/api-reference/threads#compiled-threads) 的開關；`warpTimer`
  讓 warp 迴圈在編輯器之外也遵守 warp 逾時。
- `runtime.extendableOperators`：運算積木的輸入是否接受報告積木。透過
  `vm.setExtendableOperators` 設定。
- `runtime.setFramerate(fps)`：目標影格率。`0` 表示「跟隨螢幕重新整理率」；負值會被鉗制到 1。
- `runtime.setCompatibilityMode(on)`：為相容性保留；開時它只呼叫 `setFramerate(30)`，關時呼叫
  `setFramerate(60)`。
- `runtime.setInEditor(on)`：在這個引擎裡是空操作，保留是因為 GUI 和打包器會呼叫它。
- `runtime.convertToPackagedRuntime()`：切換到打包模式。它必須在 `attachStorage` 之前執行，
  之後呼叫會拋出例外。

## 影格迴圈、效能分析與外掛積木

- `runtime.start()` / `runtime.quit()`：啟動和停止影格迴圈，發出 `RUNTIME_STARTED` 和
  `RUNTIME_STOPPED`。`runtime.stop()` 是 `quit()` 的已棄用別名。
- `runtime.enableProfiling(onFrame)` / `runtime.disableProfiling()`：為 Performance Profiler 收集
  步進耗時。
- `runtime.handleExtensionButtonPress(buttonData)`：分派來自擴充功能分類的按鈕點擊，在
  `runtime.extensionButtons` 中尋找。
- `runtime.addonBlocks`：外掛註冊的積木，從 `procedureCode` 到描述元。
  `runtime.addAddonBlock(options)` 和 `runtime.getAddonBlock(procedureCode)` 是存取器；外掛透過
  [外掛 API](/api-reference/addon-api) 使用它們。

## 另見

- [執行緒](/api-reference/threads)：這些方法驅動的執行緒和排程器模型
- [VM API](/api-reference/vm-api)：支撐上面這些開關的公開 setter
- [事件](/api-reference/events)：完整事件清單
- [內部原理：架構](/internals/architecture)
- [建置擴充功能](/building-extensions/introduction)
