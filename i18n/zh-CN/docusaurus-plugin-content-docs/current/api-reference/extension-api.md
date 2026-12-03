---
title: 扩展 API
sidebar_position: 4
---

一个扩展给积木面板加上一类积木。本页是面向作者的运行时 API 参考：全局 `Scratch` 对象、
`BlockType` 和 `ArgumentType` 枚举，以及注册入口。分步教程请从
[构建扩展](/building-extensions/introduction)开始。

一个扩展是一个类，带一个描述其积木的 `getInfo()` 方法，以及每个积木对应一个方法。它通过
`Scratch.extensions.register` 注册自己。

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

## `Scratch` 对象

扩展总是把 `Scratch` 看作全局：在沙箱化的 worker 里，或在非沙箱扩展所在的页面里。它始终存在的
成员来自 `scratch-vm/src/extension-support/tw-extension-api-common.js`：

- `Scratch.ArgumentType`、`Scratch.BlockType`、`Scratch.BlockShape`、`Scratch.TargetType`：
  下面的枚举。
- `Scratch.Cast`：积木用来规范化输入的[类型转换助手](/api-reference/utilities)。用它们，而不是
  裸的 `Number(...)`/`String(...)`。
- `Scratch.external`：扩展资源的加载器。`importModule(url)` 动态导入一个 ES 模块，
  `fetch(url)` 返回经过校验的 `Response`，`dataURL(url)`、`blob(url)` 和
  `evalAndReturn(url, expression)` 拉取一个脚本并返回其中某个表达式的值。URL 必须是绝对地址，
  并以 `http:`、`https:`、`data:` 或 `blob:` 开头。

非沙箱扩展得到更多，在脚本运行时按扩展追加
（`tw-unsandboxed-extension-runner.js`）：

- `Scratch.extensions.register(extensionObject)`：注册你的扩展。在这个环境里
  `Scratch.extensions.unsandboxed` 为 `true`。
- `Scratch.vm`：活的 [`VirtualMachine`](/api-reference/vm-api)。
- `Scratch.renderer`：挂载的渲染器。
- `Scratch.translate`：用于本地化字符串的 `format-message` 助手；编辑器切换语言时它会重新读取
  VM 语言。
- 权限检查（各自返回 `Promise<boolean>`）：`Scratch.canFetch(url)`、
  `Scratch.canOpenWindow(url)`、`Scratch.canRedirect(url)`、`Scratch.canDownload(url, name)`、
  `Scratch.canEmbed(url)`、`Scratch.canRecordAudio()`、`Scratch.canRecordVideo()`、
  `Scratch.canReadClipboard()`、`Scratch.canNotify()`、`Scratch.canGeolocate()`。`data:` 和
  `blob:` URL 总是允许拉取；`javascript:` URL 总是被拒绝。
- 受保护的操作（先检查对应权限，再执行）：`Scratch.fetch(url, options)`、
  `Scratch.download(url, file)`、`Scratch.openWindow(url, features)`、`Scratch.redirect(url)`。

网络和窗口访问一律走这些助手。它们询问 VM 的安全管理器，用户因此能一直控制扩展可以触达什么。
见[沙箱与非沙箱](/building-extensions/unsandboxed)。

一个脚本可以注册多个扩展。加载器收集传给 `register` 的每个对象，在最后一个之后短暂等待，以免
异步注册丢失，30 秒后放弃。旧的 ScratchX 脚本可以调用
`ScratchExtensions.register(name, descriptor, extensionObject)`；那只是
`Scratch.extensions.register(extensionObject)` 的一层薄薄别名。

### 沙箱拿走了什么

在沙箱化的 worker（`extension-worker.js`）里，同样的名字存在，但答案固定：`Scratch.canFetch`
解决为 `true`，`Scratch.fetch` 直接调用 `fetch`，其他每个权限检查都解决为 `false`，
`Scratch.download`、`Scratch.openWindow` 和 `Scratch.redirect` 拒绝，而且没有 `Scratch.vm` 或
`Scratch.renderer`。如果你的扩展需要这些，就选非沙箱加载。见
[沙箱与非沙箱](/building-extensions/unsandboxed)。

## `getInfo()` 的字段

| 字段 | 含义 |
| --- | --- |
| `id` | 必填，字母和数字。它是每个积木 opcode 的前缀。 |
| `name` | 分类名；默认等于 `id`。 |
| `blocks` | 积木描述符。 |
| `menus` | 参数使用的具名下拉菜单。菜单要么是一个条目数组，要么是 `{items, acceptReporters}`，要么是 `{items: 'methodName'}` 以便在菜单打开时计算条目。 |
| `color1`/`color2`/`color3` | 分类颜色；省略的颜色使用默认扩展配色。 |
| `blockIconURI`/`menuIconURI` | 积木和分类的图标。 |
| `showStatusButton` | 添加连接/断开状态按钮（硬件扩展）。 |
| `docsURI` | 给分类添加一个「打开文档」按钮。 |
| `customFieldTypes` | 自定义字段类型，带 `output`、`outputShape` 和 `implementation`。 |

## BlockType

来自 `extension-support/block-type.js`：

| 值 | 含义 |
| --- | --- |
| `BlockType.COMMAND`（`'command'`） | 执行一个动作的堆叠积木。 |
| `BlockType.REPORTER`（`'reporter'`） | 返回数字或字符串。 |
| `BlockType.BOOLEAN`（`'Boolean'`） | 返回真/假的六边形报告积木。 |
| `BlockType.HAT`（`'hat'`） | 条件变为真时启动一段堆叠。 |
| `BlockType.EVENT`（`'event'`） | 没有实现的帽子积木；匹配的事件被触发时运行。 |
| `BlockType.CONDITIONAL`（`'conditional'`） | C 形积木；可能运行一个分支，然后继续。 |
| `BlockType.LOOP`（`'loop'`） | C 形积木；每次分支运行后重新求值。 |
| `BlockType.BUTTON`（`'button'`） | 一个面板按钮，不是可运行的积木。 |
| `BlockType.LABEL`（`'label'`） | 面板上的一段文本标签，不是积木。 |
| `BlockType.XML`（`'xml'`） | 任意 scratch-blocks XML。 |

## ArgumentType

来自 `extension-support/argument-type.js`。类型决定参数显示哪种输入编辑器：

| 值 | 显示的输入 |
| --- | --- |
| `ArgumentType.NUMBER`（`'number'`） | 数字字段。 |
| `ArgumentType.STRING`（`'string'`） | 文本字段。 |
| `ArgumentType.BOOLEAN`（`'Boolean'`） | 六边形布尔槽（没有默认值）。 |
| `ArgumentType.ANGLE`（`'angle'`） | 带角度选择器的数字字段。 |
| `ArgumentType.COLOR`（`'color'`） | 颜色选择器。 |
| `ArgumentType.MATRIX`（`'matrix'`） | 5x5 矩阵字段。 |
| `ArgumentType.NOTE`（`'note'`） | 钢琴音符选择器。 |
| `ArgumentType.IMAGE`（`'image'`） | 积木标签里的内联图像（不是真正的输入）。 |
| `ArgumentType.COSTUME`（`'costume'`） | 当前目标造型的下拉菜单。 |
| `ArgumentType.SOUND`（`'sound'`） | 当前目标声音的下拉菜单。 |

在 `getInfo` 里，每个参数条目接受 `type`、可选的 `defaultValue`，以及可选的 `menu`（扩展
`menus` 中定义的菜单名）。

## TargetType 与 BlockShape

来自 `extension-support/target-type.js`：`TargetType.SPRITE`（`'sprite'`）和
`TargetType.STAGE`（`'stage'`）。用于筛选字段，例如积木的 `filter` 数组。

来自 `extension-support/tw-block-shape.js`：`BlockShape.HEXAGONAL`、`BlockShape.ROUND` 和
`BlockShape.SQUARE`，即 scratch-blocks 使用的数值输出形状。自定义字段类型接受其中之一作为
`outputShape`。

## 积木方法

每个积木的 `opcode` 对应扩展实例上的一个方法，除非描述符用 `func` 指定了别的方法名。它收到
`(args, util)`：

- `args`：以参数名为键的对象，持有当前输入值（用 `Scratch.Cast` 转换）。
- `util`：积木工具集。`util.target` 是运行中的目标，`util.thread` 是线程，`util.runtime` 是
  运行时。控制流助手有 `util.yield()`、`util.yieldTick()`、用于 C 形积木的
  `util.startBranch(n, isLoop)`、`util.startProcedure(code)`、
  `util.startHats(opcode, fields, target)`、`util.stopThisScript()`、
  `util.stopOtherTargetThreads()` 和 `util.stopAll()`。循环状态存在 `util.stackFrame` 里，
  `util.ioQuery(device, func, args)` 读取一个 I/O 设备。见[线程](/api-reference/threads)和
  [自定义 C 形积木](/building-extensions/custom-c-blocks)。

报告积木返回它的值。命令积木不返回任何东西。返回 `Promise` 会让积木变为异步；线程在
`STATUS_PROMISE_WAIT` 中等待，直到它落定。见[异步性](/building-extensions/async)。

当积木的真实描述符取决于它的变形时，设置 `isDynamic: true`；方法随后会把那个描述符作为第三个
参数收到。见[进阶积木自定义](/building-extensions/advanced-block-customization)。

## 另见

- [构建扩展：hello world](/building-extensions/hello-world)
- [积木注册](/api-reference/block-registration)：`getInfo` 如何变成真实积木
- [实用工具](/api-reference/utilities)：`Cast` 及其伙伴
- [扩展用的 Scratch API](/building-extensions/apis/scratch-api)
