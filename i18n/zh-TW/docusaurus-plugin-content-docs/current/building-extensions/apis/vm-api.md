---
title: VM API
sidebar_position: 3
---

# VM API

VM（虛擬機器）負責執行專案。[非沙箱擴充功能](/building-extensions/unsandboxed)透過 `Scratch.vm` 存取它，積木函式透過 `util.runtime` 存取它（執行環境就是 `vm.runtime`）。

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('This extension needs the VM');
}
const vm = Scratch.vm;
const runtime = vm.runtime;
```

這些是內部物件，不是凍結的公開 API。要為缺失值做防護（角色會被刪除、擴充功能會卸載），並優先監聽事件而不是輪詢。與 Bilup 相關的特定行為會在重要之處註明。

## 專案控制

```js
vm.greenFlag();          // press the green flag
vm.stopAll();            // stop all scripts
vm.setTurboMode(true);   // turbo mode on/off
vm.setFramerate(60);     // target frames per second
vm.setInterpolation(true);
vm.setCompilerOptions({ enabled: true, warpTimer: false });
vm.setRuntimeOptions({ maxClones: 300, miscLimits: true, fencing: true });
vm.setStageSize(width, height);
```

Bilup 預設會編譯專案（`compilerOptions.enabled` 為 `true`）。幀率和舞臺尺寸不受 Scratch 的 30 FPS / 480x360 限制。

## 目標

「目標」指的是角色、分身或舞臺。

```js
runtime.targets;                          // array of all targets (stage + sprites + clones)
runtime.getTargetForStage();              // the stage target
runtime.getTargetById(id);                // by internal id
runtime.getSpriteTargetByName('Sprite1'); // the original (non-clone) sprite by name
vm.editingTarget;                         // the sprite currently open in the editor
```

目標的屬性和方法：

```js
const t = runtime.getSpriteTargetByName('Sprite1');
t.x; t.y; t.direction; t.size; t.visible;
t.getName();
t.isStage; t.isOriginal;
t.currentCostume;                         // index
t.sprite.costumes[t.currentCostume].name;

t.setXY(100, 50);
t.setDirection(90);
t.setSize(150);
```

### 分身

```js
const original = runtime.getSpriteTargetByName('Sprite1');
const clone = original.makeClone();
if (clone) {
  runtime.addTarget(clone);
  clone.setXY(100, 50);
}

// remove a clone (never the original)
if (!clone.isOriginal) runtime.disposeTarget(clone);
```

## 變數和清單

變數和清單位於目標上。用 `''` 作為變數的型別，用 `'list'` 表示清單。

```js
const stage = runtime.getTargetForStage();

const score = stage.lookupVariableByNameAndType('score', '');
if (score) score.value = 100;

const items = stage.lookupVariableByNameAndType('items', 'list');
if (items) items.value.push('new item');
```

全域變數和清單在舞臺上；角色私有變數在角色上。要列舉，走訪 `target.variables` 並檢查每一項的 `.type`。

## 啟動腳本

```js
// Start every "when flag clicked" hat
runtime.startHats('event_whenflagclicked');

// Start hats matching a field
runtime.startHats('event_whenbroadcastreceived', { BROADCAST_OPTION: 'message1' });
```

`startHats` 傳回已啟動的 `Thread` 物件。在執行中的積木裡，改用 `util.startHats`。見[事件和帽子](/building-extensions/hats)。

## 執行緒

```js
runtime.threads;              // running threads
runtime.stopForTarget(target); // stop a target's scripts

thread.target;   // the target running it
thread.topBlock; // id of the top block
thread.status;   // see below
```

執行緒狀態值：

| 值 | 常數 | 含義 |
|:-:|:--|:--|
| 0 | `STATUS_RUNNING` | 執行中 |
| 1 | `STATUS_PROMISE_WAIT` | 等待 Promise |
| 2 | `STATUS_YIELD` | 本幀讓出 |
| 3 | `STATUS_YIELD_TICK` | 讓出到下一個 tick |
| 4 | `STATUS_DONE` | 已結束 |

在積木內部，`util`（積木工具）是你操作目前執行緒的把手，而不必深入 `runtime.threads`：

- `util.thread` 是執行該積木的 `Thread`。
- `util.yield()` 讓目前執行緒在本幀讓出（從非同步積木傳回 Promise 是等待的常用方式；`util.yield()` 是手動等價物）。
- `util.yieldTick()` 讓出到下一個 tick。
- `util.startBranch(index, isLoop)` 執行 C 積木的分支（見[自訂 C 積木](/building-extensions/custom-c-blocks)）。

完整的執行緒模型、狀態和順序器，見[執行緒參考](/api-reference/threads)。

## 事件

用 `vm.on(...)` 或 `runtime.on(...)` 監聽：

| 事件 | 觸發時機 |
|:--|:--|
| `PROJECT_RUN_START` | 腳本開始執行 |
| `PROJECT_RUN_STOP` | 所有腳本已停止 |
| `PROJECT_LOADED` | 專案載入完成 |
| `PROJECT_CHANGED` | 專案被修改 |
| `targetWasCreated` | 建立了一個目標（通常是分身）；參數為 `(newTarget, sourceTarget)` |
| `TARGETS_UPDATE` | 目標清單發生變化 |
| `BEFORE_EXECUTE` | 每一幀腳本執行之前（對謂詞帽子積木有用） |
| `MONITORS_UPDATE` | 監視器值發生變化 |

```js
runtime.on('targetWasCreated', (target) => console.log('created', target.getName()));
vm.on('PROJECT_RUN_START', () => console.log('running'));
```

上表列出的是擴充功能最常使用的事件。完整的執行環境事件和生命週期，見[執行環境參考](/api-reference/runtime)。

## 輸入裝置

```js
const mouse = runtime.ioDevices.mouse;
mouse.getClientX(); mouse.getClientY(); mouse.getIsDown();

const keyboard = runtime.ioDevices.keyboard;
keyboard.getKeyIsDown('space');

const clock = runtime.ioDevices.clock;
clock.projectTimer();       // seconds since timer reset
clock.resetProjectTimer();
```

## 舞臺尺寸

```js
runtime.stageWidth;   // current logical width
runtime.stageHeight;  // current logical height
vm.setStageSize(640, 360);
```

## 擴充功能管理

```js
const em = vm.extensionManager;
em.isExtensionLoaded('pen');   // boolean
em.getExtensionURLs();         // loaded extension URLs
em.refreshBlocks('myextension'); // re-render the palette after changing block info
```

## 依專案儲存

`runtime.extensionStorage` 是儲存在專案檔案內部的物件。以擴充功能 ID 為鍵存放小的可 JSON 序列化設定：

```js
runtime.extensionStorage.myextension = { volume: 0.5 };
```

## 編譯器內部

為了直接產生 JavaScript（原生速度的積木），Bilup 透過 `vm.exports.compiler` 提供了受支援的編譯擴充功能 API。那是另一個主題；見[編譯擴充功能](/building-extensions/compiled/overview)。

`vm.exports` 還攜帶幾個供需要的擴充功能使用的內部類別：`Sprite`、`RenderedTarget`、`Variable` 和 `JSZip`。它們就是 VM 自己使用的那些，因此沒有任何穩定性承諾。

## 另見

- [Scratch 物件 API](/building-extensions/apis/scratch-api)
- [渲染器 API](/building-extensions/apis/renderer-api)
- [編譯擴充功能](/building-extensions/compiled/overview)
- [執行環境參考](/api-reference/runtime)
- [執行緒參考](/api-reference/threads)
