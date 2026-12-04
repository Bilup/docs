---
title: 线程
sidebar_position: 6
---

一个项目是一组脚本，每个正在运行的脚本就是一个线程。运行时每帧把每个线程推进一点；正是这种
推进让积木运行。本页描述 `scratch-vm/src/engine/` 中的 `Thread` 和 `Sequencer` 模型。Bilup
也能把脚本编译成 JavaScript，这会改变线程运行的方式，但不改变周边的模型。

## 线程是什么

`Thread`（`engine/thread.js`）是一个运行中的脚本。它重要的字段：

- `topBlock`：脚本顶部（帽子或第一个）积木的 ID。
- `target`：运行这个脚本的角色或舞台。
- `blockContainer`：线程执行时所在的 `Blocks` 容器。通常是目标自己的积木，但从面板里点开的
  脚本从 `runtime.flyoutBlocks` 运行。编译器也会读它，所以容器为 null 会跳过编译。
- `stack`：从顶部积木到当前执行积木的积木 ID。进入 C 形积木（循环或 `if`）时压入这个栈；
  完成时弹出。
- `stackFrames`：每个栈层级一个 `_StackFrame`，持有该层级的执行状态（`warpMode`、`isLoop`、
  `justReported`、`reported`、`waitingReporter`、过程 `params`、正在执行的 `op`，以及积木方法
  可以跨 yield 使用的 scratch `executionContext`）。帧由空闲链表池化回收。
- `status`：线程的状态（见下）。
- `requestScriptGlowInFrame` / `blockGlowInFrame`：这一帧脚本是否应该发光，以及发光哪个积木 ID。
  运行时在发出发光事件时读取它们。
- `warpTimer`：线程进入 warp 模式时创建的 `Timer`；见 [Warp 模式](#warp-mode)。
- `isKilled`：线程在执行中途被停止时设置，以免恢复的积木越界。
- `inThreadList`：线程是否在 `runtime.threads` 中。线程在被回收之前会离开这个列表。
- `isCompiled`、`generator`、`procedures`、`triedToCompile`：线程被编译成 JavaScript 时设置。

每个线程有一个稳定的 ID，由它的目标和顶部积木构建，
`` `${target.id}&${topBlock}` ``（`Thread.getIdFromTargetAndBlock`）。`&` 从不出现在积木或目标
ID 里，所以作为分隔符是安全的。

线程是池化的。有可用线程时 `runtime.threadPool` 交回一个重置过的 `Thread`（`acquire`），完成的
线程被释放回去（`release`）而不是被垃圾回收；项目停止时线程池会被排空。

### 线程状态

`status` 是五个常量之一：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `Thread.STATUS_RUNNING` | 0 | 正常执行；一块一块地推进。 |
| `Thread.STATUS_PROMISE_WAIT` | 1 | 等待异步积木的 promise。 |
| `Thread.STATUS_YIELD` | 2 | 已让出；下一步恢复。 |
| `Thread.STATUS_YIELD_TICK` | 3 | 让出一个 tick；恢复时清除。 |
| `Thread.STATUS_DONE` | 4 | 已完成；没有剩余积木。 |

### 栈

`Thread` 暴露解释器和 C 形积木实现都会用到的栈助手：`pushStack(blockId)`、`popStack()`、
`peekStack()`、`peekStackFrame()`、`peekParentStackFrame()`、`goToNextBlock()`、
`reuseStackForNextBlock(blockId)`、`stopThisScript()`、`pushReportedValue(value)`，以及过程参数
助手 `initParams`、`pushParam`、`getParam`、`getAllparams`。`getBlocksForId(blockId)` 返回某个
积木所在的容器（线程自己的，或面板的），`isRecursiveCall(procedureCode)` 告诉 `stepToProcedure`
是否该让出。

## 调度器 {#the-sequencer}

`Sequencer`（`engine/sequencer.js`）运行这些线程。每帧运行时调用一次 `stepThreads()`，它：

1. 设置工作量预算：`WORK_TIME = 0.75 * runtime.currentStepTime`（帧间隔的 75%）。当
   `currentStepTime` 为 `0` 时它立即返回，什么都不执行。
2. 遍历 `runtime.threads`，对每个运行中或已让出的线程调用 `stepThread(thread)`。
   `STATUS_YIELD_TICK` 的线程只在第一轮被重置为 `STATUS_RUNNING`。
3. 在有活动线程、预算未用完、且要么 Turbo 模式开启要么没有积木请求重绘时持续循环。
4. 移除完成的线程，把它们释放回线程池，并返回它们。

经过的时间不是每一轮都检查。调度器测量一次迭代的开销，只在估算的迭代次数之后才重新看时钟，
上限是 `Sequencer.MAX_ITERATIONS_PER_TIME_CHECK`（512）。这让极高的帧率保持廉价。

`stepThread(thread)` 运行一个线程。如果线程已编译，它交给 `compilerExecute(thread)`；否则从当前
积木开始走解释器，处理报告积木、C 形分支、promise 和让出。当有积木请求重绘（或预算用尽）时，
调度器在当帧停下，下一帧从原处继续。

其他方法：`stepToBranch(thread, branchNum, isLoop)` 和 `stepToProcedure(thread, code)` 是
`util.startBranch` 和 `util.startProcedure` 调用的东西，`retireThread(thread)` 丢弃一个目标已经
消失的线程。

### Warp 模式 {#warp-mode}

Warp 模式（「运行时不刷新屏幕」，也是自制积木 warp 的基础）让一段代码跑到完成，不向重绘让出。
处于 warp 的线程用它自己的 `warpTimer` 对着 `Sequencer.WARP_TIME`（500 ms）计时，而不是用共享的
`WORK_TIME` 预算，这样失控的 warp 循环不会永远冻住页面。在 warp 模式下，被让出的积木会立即
重新执行，直到那个计时器到期。warp 之外的递归过程调用总是让出。

## 启动线程

线程由运行时创建，多数代码不会直接创建。点绿旗会调用 `vm.greenFlag()`，它启动每个绿旗帽子
积木。触发一个帽子积木（广播、按键、扩展的 `EVENT` 积木）走
`runtime.startHats(opcode, optMatchFields, optTarget)`，它会找到每个匹配的脚本，遵守帽子的
`restartExistingThreads` 元数据，并返回新线程。在编辑器里点一个脚本会调用
`runtime.toggleScript`，启动一个一次性的「点击堆叠」线程；点击堆叠线程和监视器线程会被排除在
`runtime.threadMap` 之外，好让帽子积木能与它们共存。随着线程启动、停止和发光，运行时会发出
`*_GLOW_*`、`PROJECT_RUN_START` 和 `PROJECT_RUN_STOP` [事件](/api-reference/events)。如果你想
自己启动线程或观察已有的线程，见[运行时 API](/api-reference/runtime)。

## 编译线程 {#compiled-threads}

Bilup 的编译器把脚本变成一个 JavaScript 生成器函数。线程编译后，`isCompiled` 变为真，推进的是
它的 `generator`，而不是解释器走积木。上面的线程模型（状态、warp、启动和停止）不变；只是逐个
积木的执行更快。编译器默认开启，可以在[项目设置](/advanced/disable-compiler)里关掉。

## 另见

- [运行时 API](/api-reference/runtime)：启动线程、目标和 IO 设备
- [积木注册](/api-reference/block-registration)
- [VM API](/api-reference/vm-api)
- [内部原理：架构](/internals/architecture)
- [编译扩展](/building-extensions/compiled/overview)
- [Warp 计时器](/advanced/warp-timer)和[移除限制](/advanced/remove-limits)
