---
title: Scratch 对象 API
sidebar_position: 1
---

# Scratch 对象 API

全局 `Scratch` 对象是扩展与 Bilup 对话的方式。它携带注册函数、类型常量、转换辅助函数，以及（对非沙箱扩展而言）对虚拟机和权限 API 的直接访问。

沙箱扩展得到的是一个受限的 `Scratch`；虚拟机、渲染器和积木工具只提供给非沙箱扩展。

## 注册与结构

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

- `Scratch.extensions.register(instance)`：注册你的扩展。只调用一次。
- `Scratch.extensions.unsandboxed`：以非沙箱方式运行时为 `true`。在使用任何仅限非沙箱的 API 之前先检查它。

## 类型常量

### Scratch.BlockType

| 常量 | 值 | 含义 |
|:--|:--|:--|
| `COMMAND` | `command` | 堆叠积木，没有返回值 |
| `REPORTER` | `reporter` | 返回字符串或数字的圆形积木 |
| `BOOLEAN` | `Boolean` | 返回 true/false 的六边形积木 |
| `HAT` | `hat` | 有条件地启动一段堆叠（见[事件和帽子](/building-extensions/hats)） |
| `EVENT` | `event` | 在事件发生时启动一段堆叠；没有函数 |
| `CONDITIONAL` | `conditional` | `if`/`else` 风格的 C 积木（见[自定义 C 积木](/building-extensions/custom-c-blocks)） |
| `LOOP` | `loop` | `repeat`/`forever` 风格的 C 积木 |
| `BUTTON` | `button` | 积木区里的按钮，不是真正的积木 |
| `LABEL` | `label` | 积木区里的文本标签，不是真正的积木 |
| `XML` | `xml` | 原始 Blockly XML |

### Scratch.ArgumentType

`STRING`、`NUMBER`、`BOOLEAN`、`COLOR`、`ANGLE`、`MATRIX`、`NOTE`、`COSTUME`、`SOUND`、`IMAGE`。每个类型接受什么，见[处理输入](/building-extensions/inputs)。

### Scratch.TargetType

`SPRITE`（`'sprite'`）和 `STAGE`（`'stage'`），与积木的 `filter` 一起使用。

### Scratch.BlockShape

`ROUND`、`SQUARE` 和 `HEXAGONAL`。把它与积木的 `blockShape` 一起使用，可以覆盖 `blockType` 通常赋予它的外形。见[杂项 API](/building-extensions/assorted-apis#blockshape)。

## Scratch.Cast

Scratch 语义的转换。完整细节见[工具 API 页面](/building-extensions/apis/utility-apis)。

```js
Scratch.Cast.toNumber('3.14');   // 3.14
Scratch.Cast.toString(42);       // '42'
Scratch.Cast.toBoolean('false'); // false
Scratch.Cast.compare('10', '9'); // > 0
```

## Scratch.vm（仅限非沙箱）

虚拟机实例。完整接口见 [VM API 页面](/building-extensions/apis/vm-api)。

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

## Scratch.renderer（仅限非沙箱）

WebGL 渲染器。见[渲染器 API 页面](/building-extensions/apis/renderer-api)。

```js
const renderer = Scratch.renderer;
renderer.draw();
const canvas = renderer.canvas;
```

## 积木工具（仅限非沙箱）

非沙箱积木函数会收到第二个参数 `util`，它只在积木运行期间有效（见[非沙箱扩展](/building-extensions/unsandboxed)）。

```js
myBlock(args, util) {
  const target = util.target;   // the sprite running the block
  const runtime = util.runtime; // the runtime
  const thread = util.thread;   // the running thread
  const frame = util.stackFrame; // scratch space for this block invocation
}
```

常见用法：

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

## 权限 API（仅限非沙箱）

非沙箱扩展在访问网络或外部世界之前必须先请求。原因和做法见[非沙箱扩展](/building-extensions/unsandboxed)。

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

在沙箱扩展中这些名字仍然存在，所以共享的代码路径不会崩溃，但设备检查全部返回 `false`，`Scratch.fetch` 只是对 `fetch` 的透传，而 `Scratch.openWindow`、`Scratch.redirect` 和 `Scratch.download` 会以错误拒绝。

## 翻译

`Scratch.translate` 把字符串标记为待翻译。沙箱和非沙箱扩展都能使用它，签名相同。传入一个带有 `default` 和 `id`（可选 `description`）的对象，再加上插值：

```js
const message = Scratch.translate({
  id: 'myextension.hello',
  default: 'Hello {name}!',
  description: 'Greeting'
}, { name: args.NAME });
```

扩展库中的扩展把翻译的键设为 `<extensionID>@<translationsID>`，`Scratch.translate` 会查找 `@` 之后的部分。

## 直接编辑 Blockly

深入的编辑器定制可以访问全局 `window.Blockly`，编辑器自带的附加组件就是这么做的。`window.Blockly.getMainWorkspace()` 返回工作区。细节见 [GUI API](/api-reference/gui-api)。

## 另见

- [VM API](/building-extensions/apis/vm-api)
- [渲染器 API](/building-extensions/apis/renderer-api)
- [音频 API](/building-extensions/apis/audio-api)
- [工具 API](/building-extensions/apis/utility-apis)
