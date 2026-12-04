---
title: VM API
sidebar_position: 3
---

# VM API

虚拟机（VM）负责运行项目。[非沙箱扩展](/building-extensions/unsandboxed)通过 `Scratch.vm` 访问它，积木函数通过 `util.runtime` 访问它（运行时就是 `vm.runtime`）。

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('This extension needs the VM');
}
const vm = Scratch.vm;
const runtime = vm.runtime;
```

这些是内部对象，不是冻结的公开 API。要为缺失值做防护（角色会被删除、扩展会卸载），并优先监听事件而不是轮询。与 Bilup 相关的特定行为会在重要之处注明。

## 项目控制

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

Bilup 默认会编译项目（`compilerOptions.enabled` 为 `true`）。帧率和舞台尺寸不受 Scratch 的 30 FPS / 480x360 限制。

## 目标

“目标”指的是角色、克隆或舞台。

```js
runtime.targets;                          // array of all targets (stage + sprites + clones)
runtime.getTargetForStage();              // the stage target
runtime.getTargetById(id);                // by internal id
runtime.getSpriteTargetByName('Sprite1'); // the original (non-clone) sprite by name
vm.editingTarget;                         // the sprite currently open in the editor
```

目标的属性和方法：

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

### 克隆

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

## 变量和列表

变量和列表存在于目标上。用 `''` 作为变量的类型，用 `'list'` 表示列表。

```js
const stage = runtime.getTargetForStage();

const score = stage.lookupVariableByNameAndType('score', '');
if (score) score.value = 100;

const items = stage.lookupVariableByNameAndType('items', 'list');
if (items) items.value.push('new item');
```

全局变量和列表在舞台上；角色私有变量在角色上。要枚举，遍历 `target.variables` 并检查每一项的 `.type`。

## 启动脚本

```js
// Start every "when flag clicked" hat
runtime.startHats('event_whenflagclicked');

// Start hats matching a field
runtime.startHats('event_whenbroadcastreceived', { BROADCAST_OPTION: 'message1' });
```

`startHats` 返回已启动的 `Thread` 对象。在运行中的积木里，改用 `util.startHats`。见[事件和帽子](/building-extensions/hats)。

## 线程

```js
runtime.threads;              // running threads
runtime.stopForTarget(target); // stop a target's scripts

thread.target;   // the target running it
thread.topBlock; // id of the top block
thread.status;   // see below
```

线程状态值：

| 值 | 常量 | 含义 |
|:-:|:--|:--|
| 0 | `STATUS_RUNNING` | 运行中 |
| 1 | `STATUS_PROMISE_WAIT` | 等待 Promise |
| 2 | `STATUS_YIELD` | 本帧让出 |
| 3 | `STATUS_YIELD_TICK` | 让出到下一个 tick |
| 4 | `STATUS_DONE` | 已结束 |

在积木内部，`util`（积木工具）是你操作当前线程的把手，而不必深入 `runtime.threads`：

- `util.thread` 是运行该积木的 `Thread`。
- `util.yield()` 让当前线程在本帧让出（从异步积木返回 Promise 是等待的常用方式；`util.yield()` 是手动等价物）。
- `util.yieldTick()` 让出到下一个 tick。
- `util.startBranch(index, isLoop)` 运行 C 积木的分支（见[自定义 C 积木](/building-extensions/custom-c-blocks)）。

完整的线程模型、状态和顺序器，见[线程参考](/api-reference/threads)。

## 事件

用 `vm.on(...)` 或 `runtime.on(...)` 监听：

| 事件 | 触发时机 |
|:--|:--|
| `PROJECT_RUN_START` | 脚本开始运行 |
| `PROJECT_RUN_STOP` | 所有脚本已停止 |
| `PROJECT_LOADED` | 项目加载完成 |
| `PROJECT_CHANGED` | 项目被修改 |
| `targetWasCreated` | 创建了一个目标（通常是克隆）；参数为 `(newTarget, sourceTarget)` |
| `TARGETS_UPDATE` | 目标列表发生变化 |
| `BEFORE_EXECUTE` | 每帧脚本运行之前（对谓词帽子积木有用） |
| `MONITORS_UPDATE` | 监视器值发生变化 |

```js
runtime.on('targetWasCreated', (target) => console.log('created', target.getName()));
vm.on('PROJECT_RUN_START', () => console.log('running'));
```

上表列出的是扩展最常使用的事件。完整的运行时事件和生命周期，见[运行时参考](/api-reference/runtime)。

## 输入设备

```js
const mouse = runtime.ioDevices.mouse;
mouse.getClientX(); mouse.getClientY(); mouse.getIsDown();

const keyboard = runtime.ioDevices.keyboard;
keyboard.getKeyIsDown('space');

const clock = runtime.ioDevices.clock;
clock.projectTimer();       // seconds since timer reset
clock.resetProjectTimer();
```

## 舞台尺寸

```js
runtime.stageWidth;   // current logical width
runtime.stageHeight;  // current logical height
vm.setStageSize(640, 360);
```

## 扩展管理

```js
const em = vm.extensionManager;
em.isExtensionLoaded('pen');   // boolean
em.getExtensionURLs();         // loaded extension URLs
em.refreshBlocks('myextension'); // re-render the palette after changing block info
```

## 按项目存储

`runtime.extensionStorage` 是保存在项目文件内部的对象。以扩展 ID 为键存放小的可 JSON 序列化的设置：

```js
runtime.extensionStorage.myextension = { volume: 0.5 };
```

## 编译器内部

为直接生成 JavaScript（原生速度的积木），Bilup 通过 `vm.exports.compiler` 暴露了受支持的编译扩展 API。那是另一个话题；见[编译扩展](/building-extensions/compiled/overview)。

`vm.exports` 还携带几个供需要的扩展使用的内部类：`Sprite`、`RenderedTarget`、`Variable` 和 `JSZip`。它们就是虚拟机自己使用的那些，因此没有任何稳定性承诺。

## 另见

- [Scratch 对象 API](/building-extensions/apis/scratch-api)
- [渲染器 API](/building-extensions/apis/renderer-api)
- [编译扩展](/building-extensions/compiled/overview)
- [运行时参考](/api-reference/runtime)
- [线程参考](/api-reference/threads)
