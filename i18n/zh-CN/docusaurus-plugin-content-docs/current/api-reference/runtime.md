---
title: 运行时 API
sidebar_position: 5.5
---

`Runtime`（`scratch-vm/src/engine/runtime.js`）是真正运行项目的引擎。
[`VirtualMachine`](/api-reference/vm-api) 持有一个它，并作为 `vm.runtime` 暴露；扩展拿到的则是
`Scratch.vm.runtime`。它持有每个目标、推进[线程](/api-reference/threads)、把输入路由过 IO 设备，
并发出编辑器监听的[事件](/api-reference/events)。

`Runtime` 继承 Node 的 `EventEmitter`（`events` 模块），所以 `runtime.on(name, handler)` 和
`runtime.emit(...)` 直接可用。VM 以同样的名字再发出大多数运行时事件，所以 UI 代码通常监听 `vm`；
想要原始事件流的扩展和内部代码监听 `runtime`。

本页涵盖扩展或 `window.vm` 控制台可以安全触及的运行时表面。任何以 `_` 开头的内容都是内部的，
不在这里。

## 目标

「目标」是一个角色或舞台（一个 `RenderedTarget`）。运行时按执行顺序保存它们。

- `runtime.targets`：所有目标的数组，包括克隆，按图层/执行顺序。
- `runtime.executableTargets`：同样的目标，按脚本执行的顺序。
- `runtime.getTargetForStage()`：舞台目标，没有则 `undefined`。
- `runtime.getSpriteTargetByName(name)`：第一个叫这个名字的原始（非克隆）角色。
- `runtime.getTargetById(id)`：按 ID 取目标，通过缓存。
- `runtime.getTargetByDrawableId(drawableID)`：拥有某个渲染器可绘制对象的目标。
- `runtime.getEditingTarget()`：编辑器中当前选中的目标，或 `undefined`。
- `runtime.setEditingTarget(target)`：VM 从 `setEditingTarget` 调用的东西，让目标级的扩展工作在
  工作区重建之前开始。
- `runtime.addTarget(target)` / `runtime.disposeTarget(target)` / `runtime.stopForTarget(target)`：
  底层目标管理。

```js
// In the editor console:
window.vm.runtime.getTargetForStage();
window.vm.runtime.getSpriteTargetByName('Sprite1');
```

## 克隆

- `runtime.clonesAvailable()`：是否还能创建另一个克隆（计数达到 `runtimeOptions.maxClones` 时
  为 `false`，默认 300）。
- `runtime.changeCloneCounter(delta)`：调整实时克隆计数。克隆和删除此克隆积木会调用它；你很少
  需要直接用它。

克隆是 `runtime.targets` 里的普通目标；`stopAll()` 会销毁每个非原始的目标。

## IO 设备

`runtime.ioDevices` 把虚拟输入设备分组。积木读取它们；宿主通过
[`vm.postIOData(device, data)`](/api-reference/vm-api) 喂给它们。

| 设备 | 来源 | 值得注意的读取 |
| --- | --- | --- |
| `keyboard` | `io/keyboard.js` | `getKeyIsDown(key)`、`getLastKeyPressed()`、`hasUsedKey(key)` |
| `mouse` | `io/mouse.js` | `getScratchX()`、`getScratchY()`、`getIsDown()`、`getButtonIsDown(button)` |
| `mouseWheel` | `io/mouseWheel.js` | 把滚轮移动变成上/下方向键帽子积木 |
| `clock` | `io/clock.js` | `projectTimer()`、`resetProjectTimer()`、`pause()`、`resume()` |
| `cloud` | `io/cloud.js` | 云变量请求 |
| `userData` | `io/userData.js` | `getUsername()` |
| `video` | `io/video.js` | 视频侦测扩展使用的摄像头帧 |

## 项目计时器

Scratch 的 `timer` 积木读取 `runtime.ioDevices.clock`：

- `runtime.ioDevices.clock.projectTimer()`：自上回重置以来的秒数。
- `runtime.ioDevices.clock.resetProjectTimer()`：重置为零。`greenFlag()` 会自动做这件事。

## 绿旗与停止

- `runtime.greenFlag()`：停止一切，重置项目计时器，告诉每个目标旗帜被按下，并触发
  `event_whenflagclicked` 帽子积木。在停止之后发出 `PROJECT_START`。这就是 `vm.greenFlag()`
  调用的东西。
- `runtime.stopAll()`：发出 `PROJECT_STOP_ALL`，销毁所有克隆，停止活动线程，清空线程列表和线程
  映射表，并把线程释放回池。这就是停止按钮和 `vm.stopAll()` 做的事。

## 启动线程（帽子积木）

- `runtime.startHats(requestedHatOpcode, optMatchFields, optTarget)`：为每个顶部积木是带
  `requestedHatOpcode` 的帽子的脚本启动一个线程。`optMatchFields` 按字段值筛选（比较之前值会
  就地转成大写，所以广播和按键只触发正确的脚本）；`optTarget` 把它限制在一个目标上。返回新线程
  的数组，当 opcode 不是已知帽子时返回 `undefined`。它遵守帽子的 `restartExistingThreads`
  元数据：`true` 会重启匹配的运行中线程，`false` 会在已有线程运行时跳过启动。新启动的线程在正常
  调度之前先走一步，好让边沿激活的帽在同一帧里看到它的边沿。带 `HAT`/`EVENT` 积木的扩展就是
  这样让自己的帽子积木触发的。见[积木注册](/api-reference/block-registration)。
- `runtime.allScriptsDo(fn, optTarget)` / `runtime.allScriptsByOpcodeDo(opcode, fn, optTarget)`：
  遍历每个顶层脚本（可选地按顶部积木 opcode 筛选）。`startHats` 建立在第二个之上。
- `runtime.toggleScript(topBlockId, opts)`：从顶部积木启动一个脚本，或如果它已在运行则停止 ——
  就像在编辑器里点它一样。`opts.target` 选目标，`opts.stackClick` 标记这是一次点击而不是帽子。
- `runtime.addMonitorScript(topBlockId, optTarget)`：排队一个更新监视器的脚本。

这个引擎里没有 `startHatsWithParams` 方法；改用 `startHats` 的 `optMatchFields` 传字段匹配器。

## 事件

`Runtime` 发出大量事件；扩展和宿主最常用的是这些：

| 事件 | 触发时机 |
| --- | --- |
| `PROJECT_START` | 绿旗被按下。 |
| `PROJECT_STOP_ALL` | 停止按钮被按下（或 `stopAll()` 运行）。 |
| `PROJECT_RUN_START` | 线程在这一 tick 从空闲变为活动。 |
| `PROJECT_RUN_STOP` | 这一 tick 最后一个非监视器线程结束。 |
| `PROJECT_LOADED` | 项目加载完成。 |
| `PROJECT_CHANGED` | 项目以影响序列化的方式被编辑。 |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo 模式切换。 |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | 调度器每一步的前后。 |

`PROJECT_RUN_START` / `PROJECT_RUN_STOP` 是依据非监视器线程计数边沿触发的，所以它们在每次
空闲/活动转换时触发一次，而不是每个线程一次。完整列表见[事件](/api-reference/events)。

## 监视器

监视器是舞台上显示的值观察器。运行时持有它们的状态，编辑器根据 `MONITORS_UPDATE` 事件渲染。

- `runtime.requestAddMonitor(monitorRecord)`：添加一个监视器（如果 ID 已存在则就地更新）。
- `runtime.requestUpdateMonitor(delta)`：按 ID 修补已有监视器；返回它是否存在。
- `runtime.requestRemoveMonitor(id)`：移除一个。
- `runtime.requestShowMonitor(id)` / `runtime.requestHideMonitor(id)`：设置可见性；各自返回监视器
  是否存在。
- `runtime.getMonitorState()`：当前的监视器状态映射表。

## 可视报告

- `runtime.visualReport(target, blockId, value)`：在被点击的报告积木旁显示一个值气泡。只有当
  `target` 是编辑目标时才报告；发出 `VISUAL_REPORT`，带 `{id, value}`，其中值被转成字符串。
  在工作区点报告积木时会替你调用。两参数形式 `(blockId, value)` 仍为旧编译器 API 接受。

## 重绘

- `runtime.requestRedraw()`：标记屏幕必须重绘，调度器本帧才会继续做更多工作。改变了可见内容的
  积木会调用它；一旦请求重绘，调度器就停止本帧的推进（除非 Turbo 模式开启）。见
  [线程：调度器](/api-reference/threads#the-sequencer)。

## Turbo 与编译器开关

这些由引擎读取，通过 VM 的 setter 设置（它们也会发出变化事件）：

- `runtime.turboMode`：循环不向重绘让出时为 `true`。通过
  [`vm.setTurboMode`](/api-reference/vm-api) 设置。
- `runtime.runtimeOptions`：`{maxClones, miscLimits, fencing, caseSensitiveLists,
  unsafeOptimisations}`。通过 `vm.setRuntimeOptions` 设置；`fencing` 也会作为
  `offscreenTouching` 推给渲染器。
- `runtime.compilerOptions`：`{enabled, warpTimer}`。通过 `vm.setCompilerOptions` 设置。
  `enabled` 是 [JavaScript 编译器](/api-reference/threads#compiled-threads) 的开关；`warpTimer`
  让 warp 循环在编辑器之外也遵守 warp 超时。
- `runtime.extendableOperators`：运算积木的输入是否接受报告积木。通过
  `vm.setExtendableOperators` 设置。
- `runtime.setFramerate(fps)`：目标帧率。`0` 表示「跟随屏幕刷新率」；负值会被钳制到 1。
- `runtime.setCompatibilityMode(on)`：为兼容性保留；开时它只调用 `setFramerate(30)`，关时调用
  `setFramerate(60)`。
- `runtime.setInEditor(on)`：在这个引擎里是空操作，保留是因为 GUI 和打包器会调用它。
- `runtime.convertToPackagedRuntime()`：切换到打包模式。它必须在 `attachStorage` 之前运行，
  之后调用会抛出异常。

## 帧循环、性能分析与插件积木

- `runtime.start()` / `runtime.quit()`：启动和停止帧循环，发出 `RUNTIME_STARTED` 和
  `RUNTIME_STOPPED`。`runtime.stop()` 是 `quit()` 的已弃用别名。
- `runtime.enableProfiling(onFrame)` / `runtime.disableProfiling()`：为 Performance Profiler 收集
  步进耗时。
- `runtime.handleExtensionButtonPress(buttonData)`：分派来自扩展分类的按钮点击，在
  `runtime.extensionButtons` 中查找。
- `runtime.addonBlocks`：插件注册的积木，从 `procedureCode` 到描述符。
  `runtime.addAddonBlock(options)` 和 `runtime.getAddonBlock(procedureCode)` 是访问器；插件通过
  [插件 API](/api-reference/addon-api) 使用它们。

## 另见

- [线程](/api-reference/threads)：这些方法驱动的线程和调度器模型
- [VM API](/api-reference/vm-api)：支撑上面这些开关的公开 setter
- [事件](/api-reference/events)：完整事件列表
- [内部原理：架构](/internals/architecture)
- [构建扩展](/building-extensions/introduction)
