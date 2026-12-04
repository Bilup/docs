---
title: 积木注册
sidebar_position: 5
---

积木以两种方式进入面板：内置分类在运行时启动时作为内部积木包注册，扩展则通过同一条管线注册
它们的积木 —— 这条管线把一个 `getInfo()` 描述符变成真实的 scratch-blocks。本页描述这在
`scratch-vm/src/engine/runtime.js` 中如何发生。

## 内置积木包

核心分类（运动、外观、声音、事件、控制、侦测、运算、变量和自制积木）是
`scratch-vm/src/blocks/scratch3_*.js` 中的普通类。构造时，运行时调用
`_registerBlockPackages()`，它实例化每个包，并从中收集四样东西：

- `getPrimitives()`：opcode 到实现函数的映射。它们存进 `runtime._primitives`，以 opcode 为键
  （例如 `motion_movesteps`），解释器调用的就是它们。
- `getHats()`：帽子积木的元数据，存进 `runtime._hats`。一个帽子条目有 `edgeActivated` 和
  `restartExistingThreads`；边沿激活的 opcode 还会缓存在 `runtime._edgeActivatedHats` 中。
- `getMonitored()`：哪些报告积木可以显示为舞台监视器，合并进 `runtime.monitorBlockInfo`。
- 包对象本身，传给 `compilerRegisterExtension(name, object)`，它把包以 `ext_<name>` 挂到运行时
  上，使编译后的代码能触达它。

一个 opcode 是分类名和积木名用下划线连接，比如 `looks_sayforsecs`。面板里积木的形状、标签和
输入来自 `scratch-blocks` 包中的 scratch-blocks 定义；VM 侧只提供 opcode 及其行为。

## 扩展积木

扩展不编辑那些文件。它们在 `getInfo()` 里描述自己的积木，并用 `Scratch.extensions.register`
注册（见[扩展 API](/api-reference/extension-api)）。扩展管理器随后：

1. 在 `_prepareExtensionInfo` 中校验描述符：`id` 必须是字母和数字，`name` 默认取 `id`，每个
   积木都得到默认值（`blockType: command`、`terminal: false`、`blockAllThreads: false`、
   `arguments: {}`、`text` 默认取 opcode）。简写菜单（`items` 是裸数组）会被规范化，`items` 是
   字符串的菜单会绑定到扩展对象上的一个方法，以便在菜单打开时计算。裸 `'---'` 条目保留为分隔符。
2. 调用运行时的 `_registerExtensionPrimitives(extensionInfo)`，它用扩展的 `id`、`name`、状态
   按钮、图标 URI 和颜色（`color1`/`color2`/`color3`，回落到默认扩展颜色）构建分类描述符，然后
   推到 `runtime._blockInfo` 上。
3. 用 `_fillExtensionCategory` 填充分类：先是菜单和自定义字段类型，然后当扩展声明了 `docsURI`
   时是一个文档按钮，然后每个积木都经过 `_convertForScratchBlocks`（它会分派到 label、button、
   XML 和分隔符转换器，否则用 `_convertBlockForScratchBlocks` 构建 scratch-blocks 的 JSON 和
   XML）。
4. 注册结果：每个转换后积木的 `func` 以 `<extensionId>_<opcode>` 为键放进
   `runtime._primitives`，帽子积木带着来自 `isEdgeActivated` 的 `edgeActivated` 和来自
   `shouldRestartExistingThreads` 的 `restartExistingThreads` 放进 `runtime._hats`，
   `conditional`/`loop` 积木放进 `runtime._flowing`。
5. 为每个自定义字段类型发出 `EXTENSION_FIELD_ADDED`，并用完成的分类发出 `EXTENSION_ADDED`，
   好让 GUI 把它加到面板。

重新加载扩展的积木会调用 `_refreshExtensionPrimitives`，它重建分类并发出 `BLOCKSINFO_UPDATE`。
重新排序会调用 `_setExtensionOrder` 并发出 `EXTENSIONS_REORDERED`。移除一个会调用
`_unregisterExtensionPrimitives`，它丢掉分类并删除所有以该扩展前缀开头的 `_primitives`、
`_hats` 和 `_flowing` 条目，然后发出 `EXTENSION_REMOVED`。见[事件](/api-reference/events)。

## 一个积木描述符

`getInfo()` 的 `blocks` 数组中每个条目长这样：

```js
{
    opcode: 'doThing',
    blockType: Scratch.BlockType.COMMAND,
    text: 'do thing with [INPUT]',
    arguments: {
        INPUT: {
            type: Scratch.ArgumentType.STRING,
            defaultValue: 'hello'
        }
    }
}
```

运行时用扩展 ID 给 opcode 加命名空间，所以扩展 `myext` 上的 `doThing` 变成 opcode
`myext_doThing`，积木运行时调用扩展实例的 `doThing` 方法。`text` 中的占位符（如 `[INPUT]`）与
`arguments` 中的键相匹配。

运行时可选的积木字段：

| 字段 | 作用 |
| --- | --- |
| `func` | 方法名，当它与 `opcode` 不同时使用。 |
| `isDynamic` | 每次运行时读取 `args.mutation.blockInfo` 获取真实描述符。 |
| `blockIconURI` | 单积木图标，回落到分类的图标。 |
| `color1`/`color2`/`color3` | 单积木颜色。 |
| `isEdgeActivated`、`shouldRestartExistingThreads` | 帽子积木行为。 |
| `hideFromPalette`、`filter` | 把积木排除出面板，或限制它只用于 `TargetType.SPRITE` / `TargetType.STAGE`（`getBlocksXML` 会同时应用两者）。 |
| `terminal`、`blockAllThreads` | 随积木信息一起透传。 |

按钮、标签和 XML 积木在 `blocks` 里用同样的方式描述，类型分别是 `BlockType.BUTTON`、
`BlockType.LABEL` 和 `BlockType.XML`；`'---'` 画一条分隔线。

## 编译积木

解释器路径直接使用积木方法。对于想让积木通过 Bilup 的 JavaScript 编译器运行的扩展，
`vm.exports.compiler.register(extensionId, blocks)` 按 opcode 注册一个描述符，带 `type` 和一个
`compile` 函数。可接受的类型是 `vm.exports.compiler.types`：`any`、`number`、`numberOrNaN`、
`string`、`boolean`、`command`。注册会使编译器缓存失效。见
[编译扩展](/building-extensions/compiled/overview)。

## 另见

- [扩展 API](/api-reference/extension-api)
- [线程](/api-reference/threads)：注册的积木如何执行
- [事件](/api-reference/events)
- [构建自定义 C 形积木](/building-extensions/custom-c-blocks)
