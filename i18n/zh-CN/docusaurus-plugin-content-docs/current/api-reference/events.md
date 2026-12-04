---
title: 事件
sidebar_position: 8
---

`VirtualMachine` 继承 Node 的 `EventEmitter`。编辑器和播放器监听这些事件来保持 UI 同步，你也可以：

```js
vm.on('PROJECT_CHANGED', () => {
    console.log('the project was edited');
});
```

VM 以同样的名字再发出运行时的大多数事件，所以你通常监听 `vm`。少数只在 `vm.runtime` 上发出；
下面会标出。这份列表摘自 `scratch-vm/src/virtual-machine.js` 和 `scratch-vm/src/engine/runtime.js`。

## 播放与运行

| 事件 | 触发时机 |
| --- | --- |
| `PROJECT_START` | 绿旗被按下。 |
| `PROJECT_RUN_START` | 线程本帧开始运行（之前空闲，现在活动）。 |
| `PROJECT_RUN_STOP` | 所有线程都停止了（之前活动，现在空闲）。 |
| `PROJECT_CHANGED` | 项目以影响序列化的方式被编辑。 |
| `PROJECT_LOADED` | 项目加载完成。在 `vm.runtime` 上发出。 |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo 模式被切换。 |
| `RUNTIME_STARTED` / `RUNTIME_STOPPED` | 帧循环启动或停止（`runtime.start()` / `runtime.quit()`）。 |
| `RUNTIME_DISPOSED` | 运行时被销毁。在 `vm.runtime` 上发出。 |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | 调度器每一小步的前后。在 `vm.runtime` 上发出，每帧一次。 |

## 加载进度

| 事件 | 载荷 |
| --- | --- |
| `LOAD_PROGRESS` | `{stage, loaded, total}`，其中 `stage` 是 `unzipping`、`parsing`、`checking`、`building`、`installing` 之一。只由 VM 发出。 |
| `ASSET_PROGRESS` | 项目素材下载时的 `(finished, total, detail)`。 |
| `PLATFORM_MISMATCH` | 加载的项目由不同运行时保存时的 `(platform, resolve)`。监听者必须调用 `resolve()`；素材处理会等它们。在 `vm.runtime` 上发出。 |

## 目标、积木与工作区

| 事件 | 载荷 |
| --- | --- |
| `targetsUpdate` | `{targetList, editingTarget}`。`targetList` 是非克隆目标的 JSON，惰性计算；`editingTarget` 是选中目标的 ID（或 `null`）。 |
| `workspaceUpdate` | 编辑目标的 `{xml, headerXml, blocks}`。`xml` 是一个按需构建完整 XML 的 getter；`blocks` 持有原始模型的 `{blocks, scripts, comments}`。 |
| `MONITORS_UPDATE` | 当前的监视器（舞台观察器）状态。 |
| `BLOCK_DRAG_UPDATE` / `BLOCK_DRAG_END` | 有积木正在 GUI 上方拖动 / 一次拖动结束。 |
| `VISUAL_REPORT` | 要显示在被点击报告积木旁的气泡 `{id, value}`。 |
| `SCRIPT_GLOW_ON` / `SCRIPT_GLOW_OFF` | 一个脚本开始或停止发光。 |
| `BLOCK_GLOW_ON` / `BLOCK_GLOW_OFF` | 单个积木开始或停止发光。 |
| `TARGETS_UPDATE` | 目标列表需要刷新。在 `vm.runtime` 上发出；VM 把它变成 `targetsUpdate`。 |
| `SPRITE_INFO_CHANGED` | `postSpriteInfo` 之后的 `(target, changedProps)`，带发生变化的 `x`、`y`、`direction`、`size`、`visible`、`rotationStyle` 子集。在 `vm.runtime` 上发出。 |
| `BLOCKS_NEED_UPDATE` / `TOOLBOX_EXTENSIONS_NEED_UPDATE` | 积木或扩展分类必须重建。在 `vm.runtime` 上发出。 |
| `PROJECT_STOP_ALL`、`STOP_FOR_TARGET` | 停止按钮被按下 / 一个目标被停止。在 `vm.runtime` 上发出。 |
| `targetWasCreated` / `targetWasRemoved` | `(newTarget, sourceTarget)` / `(target)`。在 `vm.runtime` 上发出。 |

## 扩展

| 事件 | 触发时机 |
| --- | --- |
| `EXTENSION_ADDED` | 扩展的积木分类被注册。载荷是分类信息。 |
| `EXTENSION_REMOVED` | 扩展被移除（`{id}`）。 |
| `EXTENSIONS_REORDERED` | 扩展顺序变了（`{ids}`）。 |
| `EXTENSION_FIELD_ADDED` | 扩展注册了一个自定义字段类型（`{name, implementation}`）。 |
| `BLOCKSINFO_UPDATE` | 扩展的积木被刷新（例如语言变化之后）。 |
| `PERIPHERAL_LIST_UPDATE`、`USER_PICKED_PERIPHERAL`、`PERIPHERAL_CONNECTED`、`PERIPHERAL_DISCONNECTED`、`PERIPHERAL_REQUEST_ERROR`、`PERIPHERAL_CONNECTION_LOST_ERROR`、`PERIPHERAL_SCAN_TIMEOUT` | 外设扫描和连接生命周期。 |

`TOOLBOX_EXTENSIONS_NEED_UPDATE` 是重排或新分类到达面板的方式：VM 通过调用
`extensionManager.refreshBlocks()` 来回应它。

## 已改变的设置

这些在对应的 setter 运行之后发出，好让 UI 更新：

| 事件 | 载荷 |
| --- | --- |
| `RUNTIME_OPTIONS_CHANGED` | 当前的运行时选项。 |
| `COMPILER_OPTIONS_CHANGED` | 当前的编译器选项。 |
| `FRAMERATE_CHANGED` | 新的帧率。 |
| `INTERPOLATION_CHANGED` | 插值是否开启。 |
| `STAGE_SIZE_CHANGED` | `(width, height)`。 |
| `COMPILE_ERROR` | 脚本编译失败时的 `(target, error)`。 |
| `HAS_CLOUD_DATA_UPDATE` | 项目是否使用云变量。 |
| `MIC_LISTENING` | 麦克风是否活动。 |
| `LOCALE_CHANGED` | `vm.setLocale` 之后的新语言。只由 VM 发出。 |

## 向宿主询问的积木

有些积木需要宿主的 UI 回应。这些在 `vm.runtime` 上发出，并使用自己的名字而不是 `Runtime` 常量：

- `SAY`：角色说出或思考时的 `(target, type, text)`；`type` 是 `'say'` 或 `'think'`。外观积木包把
  这个名字暴露为 `Scratch3Looks.SAY_OR_THINK`，为兼容性它仍是字符串 `'SAY'`。
- `QUESTION`：一个 `ask and wait` 积木正在等待输入，带问题文本（问题被清除时是 `null`）。宿主
  收集答案并在运行时上发出 `ANSWER`，脚本就是因此被解除阻塞。

## 另见

- [VM API](/api-reference/vm-api)
- [运行时 API](/api-reference/runtime)
- [线程](/api-reference/threads)
- [积木注册](/api-reference/block-registration)
