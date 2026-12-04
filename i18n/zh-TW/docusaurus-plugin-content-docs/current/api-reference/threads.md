---
title: 執行緒
sidebar_position: 6
---

一個專案是一組腳本，每個正在執行的腳本就是一個執行緒。執行環境每個影格把每個執行緒推進一點；
正是這種推進讓積木執行。本頁描述 `scratch-vm/src/engine/` 中的 `Thread` 和 `Sequencer` 模型。
Bilup 也能把腳本編譯成 JavaScript，這會改變執行緒執行的方式，但不改變周邊的模型。

## 執行緒是什麼

`Thread`（`engine/thread.js`）是一個執行中的腳本。它重要的欄位：

- `topBlock`：腳本頂部（帽子或第一個）積木的 ID。
- `target`：執行這個腳本的角色或舞臺。
- `blockContainer`：執行緒執行時所在的 `Blocks` 容器。通常是目標自己的積木，但從面板裡點開的
  腳本從 `runtime.flyoutBlocks` 執行。編譯器也會讀它，所以容器為 null 會跳過編譯。
- `stack`：從頂部積木到目前執行積木的積木 ID。進入 C 形積木（迴圈或 `if`）時壓入這個堆疊；
  完成時彈出。
- `stackFrames`：每個堆疊層級一個 `_StackFrame`，持有該層級的執行狀態（`warpMode`、`isLoop`、
  `justReported`、`reported`、`waitingReporter`、程序 `params`、正在執行的 `op`，以及積木方法
  可以跨 yield 使用的 scratch `executionContext`）。影格由空閒鏈結串列池化回收。
- `status`：執行緒的狀態（見下）。
- `requestScriptGlowInFrame` / `blockGlowInFrame`：這個影格腳本是否應該發光，以及發光哪個積木
  ID。執行環境在發出發光事件時讀取它們。
- `warpTimer`：執行緒進入 warp 模式時建立的 `Timer`；見 [Warp 模式](#warp-mode)。
- `isKilled`：執行緒在執行中途被停止時設定，以免恢復的積木越界。
- `inThreadList`：執行緒是否在 `runtime.threads` 中。執行緒在被回收之前會離開這個清單。
- `isCompiled`、`generator`、`procedures`、`triedToCompile`：執行緒被編譯成 JavaScript 時設定。

每個執行緒有一個穩定的 ID，由它的目標和頂部積木建置，
`` `${target.id}&${topBlock}` ``（`Thread.getIdFromTargetAndBlock`）。`&` 從不出現在積木或目標
ID 裡，所以作為分隔符是安全的。

執行緒是池化的。有可用執行緒時 `runtime.threadPool` 交回一個重置過的 `Thread`（`acquire`），
完成的執行緒被釋放回去（`release`）而不是被垃圾回收；專案停止時執行緒池會被排空。

### 執行緒狀態

`status` 是五個常量之一：

| 常量 | 值 | 含義 |
| --- | --- | --- |
| `Thread.STATUS_RUNNING` | 0 | 正常執行；一塊一塊地推進。 |
| `Thread.STATUS_PROMISE_WAIT` | 1 | 等待非同步積木的 promise。 |
| `Thread.STATUS_YIELD` | 2 | 已讓出；下一步恢復。 |
| `Thread.STATUS_YIELD_TICK` | 3 | 讓出一個 tick；恢復時清除。 |
| `Thread.STATUS_DONE` | 4 | 已完成；沒有剩餘積木。 |

### 堆疊

`Thread` 暴露直譯器和 C 形積木實作都會用到的堆疊助手：`pushStack(blockId)`、`popStack()`、
`peekStack()`、`peekStackFrame()`、`peekParentStackFrame()`、`goToNextBlock()`、
`reuseStackForNextBlock(blockId)`、`stopThisScript()`、`pushReportedValue(value)`，以及程序參數
助手 `initParams`、`pushParam`、`getParam`、`getAllparams`。`getBlocksForId(blockId)` 傳回某個
積木所在的容器（執行緒自己的，或面板的），`isRecursiveCall(procedureCode)` 告訴
`stepToProcedure` 是否該讓出。

## 排程器 {#the-sequencer}

`Sequencer`（`engine/sequencer.js`）執行這些執行緒。每個影格執行環境呼叫一次 `stepThreads()`，
它：

1. 設定工作量預算：`WORK_TIME = 0.75 * runtime.currentStepTime`（影格間隔的 75%）。當
   `currentStepTime` 為 `0` 時它立即傳回，什麼都不執行。
2. 走訪 `runtime.threads`，對每個執行中或已讓出的執行緒呼叫 `stepThread(thread)`。
   `STATUS_YIELD_TICK` 的執行緒只在第一輪被重置為 `STATUS_RUNNING`。
3. 在有活動執行緒、預算未用完、且要么 Turbo 模式開啟要么沒有積木請求重繪時持續迴圈。
4. 移除完成的執行緒，把它們釋放回執行緒池，並傳回它們。

經過的時間不是每一輪都檢查。排程器測量一次迭代的開銷，只在估算的迭代次數之後才重新看時鐘，
上限是 `Sequencer.MAX_ITERATIONS_PER_TIME_CHECK`（512）。這讓極高的影格率保持廉價。

`stepThread(thread)` 執行一個執行緒。如果執行緒已編譯，它交給 `compilerExecute(thread)`；否則
從目前積木開始走直譯器，處理報告積木、C 形分支、promise 和讓出。當有積木請求重繪（或預算
用盡）時，排程器在目前影格停下，下一個影格從原處繼續。

其他方法：`stepToBranch(thread, branchNum, isLoop)` 和 `stepToProcedure(thread, code)` 是
`util.startBranch` 和 `util.startProcedure` 呼叫的東西，`retireThread(thread)` 丟棄一個目標已經
消失的執行緒。

### Warp 模式 {#warp-mode}

Warp 模式（「執行時不重新整理畫面」，也是自訂積木 warp 的基礎）讓一段程式碼跑到完成，不向重繪
讓出。處於 warp 的執行緒用它自己的 `warpTimer` 對著 `Sequencer.WARP_TIME`（500 ms）計時，而不是
用共享的 `WORK_TIME` 預算，這樣失控的 warp 迴圈不會永遠凍住頁面。在 warp 模式下，被讓出的積木
會立即重新執行，直到那個計時器到期。warp 之外的遞迴程序呼叫總是讓出。

## 啟動執行緒

執行緒由執行環境建立，多數程式碼不會直接建立。點綠旗會呼叫 `vm.greenFlag()`，它啟動每個綠旗
帽子積木。觸發一個帽子積木（廣播、按鍵、擴充功能的 `EVENT` 積木）走
`runtime.startHats(opcode, optMatchFields, optTarget)`，它會找到每個匹配的腳本，遵守帽子的
`restartExistingThreads` 元資料，並傳回新執行緒。在編輯器裡點一個腳本會呼叫
`runtime.toggleScript`，啟動一個一次性的「點擊堆疊」執行緒；點擊堆疊執行緒和監視器執行緒會被
排除在 `runtime.threadMap` 之外，好讓帽子積木能與它們共存。隨著執行緒啟動、停止和發光，執行
環境會發出 `*_GLOW_*`、`PROJECT_RUN_START` 和 `PROJECT_RUN_STOP` [事件](/api-reference/events)。
如果你想自己啟動執行緒或觀察已有的執行緒，見[執行環境 API](/api-reference/runtime)。

## 編譯執行緒 {#compiled-threads}

Bilup 的編譯器把腳本變成一個 JavaScript 產生器函式。執行緒編譯後，`isCompiled` 變為真，推進的
是它的 `generator`，而不是直譯器走積木。上面的執行緒模型（狀態、warp、啟動和停止）不變；只是
逐個積木的執行更快。編譯器預設開啟，可以在[專案設定](/advanced/disable-compiler)裡關掉。

## 另見

- [執行環境 API](/api-reference/runtime)：啟動執行緒、目標和 IO 裝置
- [積木註冊](/api-reference/block-registration)
- [VM API](/api-reference/vm-api)
- [內部原理：架構](/internals/architecture)
- [編譯擴充功能](/building-extensions/compiled/overview)
- [Warp 計時器](/advanced/warp-timer)和[移除限制](/advanced/remove-limits)
