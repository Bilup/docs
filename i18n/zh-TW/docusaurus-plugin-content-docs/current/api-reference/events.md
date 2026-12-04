---
title: 事件
sidebar_position: 8
---

`VirtualMachine` 繼承 Node 的 `EventEmitter`。編輯器和播放器監聽這些事件來保持 UI 同步，你也可以：

```js
vm.on('PROJECT_CHANGED', () => {
    console.log('the project was edited');
});
```

VM 以同樣的名字再發出執行環境的大多數事件，所以你通常監聽 `vm`。少數只在 `vm.runtime` 上發出；
下面會標出。這份清單摘自 `scratch-vm/src/virtual-machine.js` 和 `scratch-vm/src/engine/runtime.js`。

## 播放與執行

| 事件 | 觸發時機 |
| --- | --- |
| `PROJECT_START` | 綠旗被按下。 |
| `PROJECT_RUN_START` | 執行緒本影格開始執行（之前閒置，現在活動）。 |
| `PROJECT_RUN_STOP` | 所有執行緒都停止了（之前活動，現在閒置）。 |
| `PROJECT_CHANGED` | 專案以影響序列化的方式被編輯。 |
| `PROJECT_LOADED` | 專案載入完成。在 `vm.runtime` 上發出。 |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo 模式被切換。 |
| `RUNTIME_STARTED` / `RUNTIME_STOPPED` | 影格迴圈啟動或停止（`runtime.start()` / `runtime.quit()`）。 |
| `RUNTIME_DISPOSED` | 執行環境被銷毀。在 `vm.runtime` 上發出。 |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | 排程器每一小步的前後。在 `vm.runtime` 上發出，每個影格一次。 |

## 載入進度

| 事件 | 載荷 |
| --- | --- |
| `LOAD_PROGRESS` | `{stage, loaded, total}`，其中 `stage` 是 `unzipping`、`parsing`、`checking`、`building`、`installing` 之一。只由 VM 發出。 |
| `ASSET_PROGRESS` | 專案素材下載時的 `(finished, total, detail)`。 |
| `PLATFORM_MISMATCH` | 載入的專案由不同執行環境儲存時的 `(platform, resolve)`。監聽者必須呼叫 `resolve()`；素材處理會等它們。在 `vm.runtime` 上發出。 |

## 目標、積木與工作區

| 事件 | 載荷 |
| --- | --- |
| `targetsUpdate` | `{targetList, editingTarget}`。`targetList` 是非分身目標的 JSON，惰性計算；`editingTarget` 是選取目標的 ID（或 `null`）。 |
| `workspaceUpdate` | 編輯目標的 `{xml, headerXml, blocks}`。`xml` 是一個按需建置完整 XML 的 getter；`blocks` 持有原始模型的 `{blocks, scripts, comments}`。 |
| `MONITORS_UPDATE` | 目前的監視器（舞臺觀察器）狀態。 |
| `BLOCK_DRAG_UPDATE` / `BLOCK_DRAG_END` | 有積木正在 GUI 上方拖曳 / 一次拖曳結束。 |
| `VISUAL_REPORT` | 要顯示在被點擊報告積木旁的氣泡 `{id, value}`。 |
| `SCRIPT_GLOW_ON` / `SCRIPT_GLOW_OFF` | 一個腳本開始或停止發光。 |
| `BLOCK_GLOW_ON` / `BLOCK_GLOW_OFF` | 單個積木開始或停止發光。 |
| `TARGETS_UPDATE` | 目標清單需要重新整理。在 `vm.runtime` 上發出；VM 把它變成 `targetsUpdate`。 |
| `SPRITE_INFO_CHANGED` | `postSpriteInfo` 之後的 `(target, changedProps)`，帶發生變化的 `x`、`y`、`direction`、`size`、`visible`、`rotationStyle` 子集。在 `vm.runtime` 上發出。 |
| `BLOCKS_NEED_UPDATE` / `TOOLBOX_EXTENSIONS_NEED_UPDATE` | 積木或擴充功能分類必須重建。在 `vm.runtime` 上發出。 |
| `PROJECT_STOP_ALL`、`STOP_FOR_TARGET` | 停止按鈕被按下 / 一個目標被停止。在 `vm.runtime` 上發出。 |
| `targetWasCreated` / `targetWasRemoved` | `(newTarget, sourceTarget)` / `(target)`。在 `vm.runtime` 上發出。 |

## 擴充功能

| 事件 | 觸發時機 |
| --- | --- |
| `EXTENSION_ADDED` | 擴充功能的積木分類被註冊。載荷是分類資訊。 |
| `EXTENSION_REMOVED` | 擴充功能被移除（`{id}`）。 |
| `EXTENSIONS_REORDERED` | 擴充功能順序變了（`{ids}`）。 |
| `EXTENSION_FIELD_ADDED` | 擴充功能註冊了一個自訂欄位型別（`{name, implementation}`）。 |
| `BLOCKSINFO_UPDATE` | 擴充功能的積木被重新整理（例如語言變化之後）。 |
| `PERIPHERAL_LIST_UPDATE`、`USER_PICKED_PERIPHERAL`、`PERIPHERAL_CONNECTED`、`PERIPHERAL_DISCONNECTED`、`PERIPHERAL_REQUEST_ERROR`、`PERIPHERAL_CONNECTION_LOST_ERROR`、`PERIPHERAL_SCAN_TIMEOUT` | 周邊裝置掃描和連線生命週期。 |

`TOOLBOX_EXTENSIONS_NEED_UPDATE` 是重排或新分類到達面板的方式：VM 透過呼叫
`extensionManager.refreshBlocks()` 來回應它。

## 已改變的設定

這些在對應的 setter 執行之後發出，好讓 UI 更新：

| 事件 | 載荷 |
| --- | --- |
| `RUNTIME_OPTIONS_CHANGED` | 目前的執行環境選項。 |
| `COMPILER_OPTIONS_CHANGED` | 目前的編譯器選項。 |
| `FRAMERATE_CHANGED` | 新的影格率。 |
| `INTERPOLATION_CHANGED` | 插值是否開啟。 |
| `STAGE_SIZE_CHANGED` | `(width, height)`。 |
| `COMPILE_ERROR` | 腳本編譯失敗時的 `(target, error)`。 |
| `HAS_CLOUD_DATA_UPDATE` | 專案是否使用雲端變數。 |
| `MIC_LISTENING` | 麥克風是否活動。 |
| `LOCALE_CHANGED` | `vm.setLocale` 之後的新語言。只由 VM 發出。 |

## 向宿主詢問的積木

有些積木需要宿主的 UI 回應。這些在 `vm.runtime` 上發出，並使用自己的名字而不是 `Runtime` 常量：

- `SAY`：角色說出或思考時的 `(target, type, text)`；`type` 是 `'say'` 或 `'think'`。外觀積木套件
  把這個名字暴露為 `Scratch3Looks.SAY_OR_THINK`，為相容性它仍是字串 `'SAY'`。
- `QUESTION`：一個 `ask and wait` 積木正在等待輸入，帶問題文字（問題被清除時是 `null`）。宿主
  收集答案並在執行環境上發出 `ANSWER`，腳本就是因此被解除阻塞。

## 另見

- [VM API](/api-reference/vm-api)
- [執行環境 API](/api-reference/runtime)
- [執行緒](/api-reference/threads)
- [積木註冊](/api-reference/block-registration)
