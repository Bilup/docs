---
title: 杂项 API
sidebar_position: 12
---

# 杂项 API

现在你已经会写扩展了，这里再列一些 `getInfo()` 里和 `Scratch` 对象上可用的选项。除非特别说明，它们在**沙箱和非沙箱**扩展里都能用，并且可以自由组合。

## 积木颜色

`color1`、`color2` 和 `color3` 分别设置积木颜色、输入颜色和菜单颜色。`color1` 应该最亮，`color3` 最暗。用十六进制色值（[下载](/example-extensions/color.js)）：

```js
getInfo() {
  return {
    id: 'colorexample',
    name: 'Color Example',
    color1: '#ff0000',
    color2: '#00ff00',
    color3: '#0000ff',
    blocks: [ /* ... */ ]
  };
}
```

其他积木配色模式（高对比度、深色以及各种附加组件的预设）会根据这些值自动生成。

## docsURI

`docsURI` 会在扩展的积木列表顶部加一个按钮，点了打开一个文档页面：

```js
getInfo() {
  return {
    id: 'hellodocs',
    name: 'Hello Docs!',
    docsURI: 'https://example.com/my-extension-docs',
    blocks: [ /* ... */ ]
  };
}
```

## disableMonitor

Bilup 会自动给任何没有输入的 `REPORTER` 积木（而且和 Scratch 不同，`BOOLEAN` 积木也算）旁边提供一个监视器复选框。在积木上设 `disableMonitor: true` 就能隐藏这个复选框（[下载](/example-extensions/unmonitorable.js)）。注意这并不会移除别人用旧版本扩展已经创建好的监视器。

## blockShape

报告积木的轮廓跟着它的 `blockType` 走：`REPORTER` 是圆形，`BOOLEAN` 是六边形。把 `blockShape` 设成 `Scratch.BlockShape.SQUARE`、`ROUND` 或 `HEXAGONAL` 可以覆盖这个行为，比如当一个报告积木返回的是文本而不是数字时：

```js
{
  opcode: 'getVersion',
  blockType: Scratch.BlockType.REPORTER,
  blockShape: Scratch.BlockShape.SQUARE,
  text: 'version'
}
```

## Scratch.Cast

Scratch 有自己的类型转换和比较规则，怪癖不少。与其自己重新发明一套，不如用 `Scratch.Cast`（[下载](/example-extensions/cast.js)）：

```js
toNumber({INPUT})   { return Scratch.Cast.toNumber(INPUT); }
castToString({INPUT}) { return Scratch.Cast.toString(INPUT); }
toBoolean({INPUT})  { return Scratch.Cast.toBoolean(INPUT); }

compare({A, B}) {
  const c = Scratch.Cast.compare(A, B);
  // Use < 0, > 0, or === 0. Do NOT use === 1 or === -1.
  if (c === 0) return 'Equal';
  return c > 0 ? 'A is greater' : 'B is greater';
}
```

完整参考在[工具 API 页面](/building-extensions/apis/utility-apis)。

## hideFromPalette

`hideFromPalette: true` 会把积木从积木区里隐藏起来，但不删掉它，所以项目里已有的副本还能继续工作。这是做[向后兼容改动](/building-extensions/compatibility)的主要工具。加载 [hidden-1.js](/example-extensions/hidden-1.js) 并用它的积木保存一个项目，然后加载 [hidden-2.js](/example-extensions/hidden-2.js)（同一个扩展，积木已隐藏）并重新打开那个项目：已有的积木照样能跑，但它从积木区里消失了。

## filter

如果一个积木只在角色里有意义，或者只在舞台上有意义，就把 `filter` 设成一个包含 `Scratch.TargetType.SPRITE` 或 `Scratch.TargetType.STAGE` 的数组（[下载](/example-extensions/filter.js)）：

```js
{
  opcode: 'sprites',
  blockType: Scratch.BlockType.COMMAND,
  text: 'available in ONLY sprites',
  filter: [Scratch.TargetType.SPRITE]
}
```

`filter` 只影响积木出现在哪个积木区里。通过拖放或者背包，积木仍然可能跑到“错误”的目标里，所以真正要紧的时候你的代码还是得检查 `util.target.isStage`。`filter: []` 也能把积木从所有积木区里隐藏掉，但把话说清楚，这种情况请用 `hideFromPalette`。

## 图标

有三种挂图片的方式：

- 扩展上的 `menuIconURI`：积木区里显示的图片。它没有时会回退到 `blockIconURI`，再没有就回退到一个纯色圆。
- 扩展上的 `blockIconURI`：每个积木的默认图标。
- 积木上的 `blockIconURI`：为那个积木覆盖扩展的图标。

每一个都必须是 [data: URL](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs)。优先用 SVG；至少 64x64 的 PNG 或 JPG 也可以。保持正方形。见 [icons.js](/example-extensions/icons.js)。

## 内嵌图片

给参数设置 `Scratch.ArgumentType.IMAGE` 类型并带一个 `dataURI`，就能把图片放进积木里。设 `flipRTL: true` 可以在从右到左书写的语言里镜像它。见 [inline-images.js](/example-extensions/inline-images.js)。

## 分隔线

要把积木区里的积木分组隔开，就在 `blocks` 数组里放一个字符串 `'---'`（[下载](/example-extensions/separators.js)）：

```js
blocks: [
  { opcode: 'block1', blockType: Scratch.BlockType.COMMAND, text: 'group 1' },
  '---',
  { opcode: 'block2', blockType: Scratch.BlockType.COMMAND, text: 'group 2' }
]
```

## 终端积木

`isTerminal: true` 让别的积木不能再接到某个 `COMMAND` 积木下面（[下载](/example-extensions/terminal.js)）。它看起来像“停止全部”，但它并不停止脚本；它只挡住底部连接口。放在循环末尾的终端积木不会自己把循环停掉。

## 下一步

下一步是[事件积木和帽子积木](/building-extensions/hats)（如果你跳着看了），或者[API 参考页面](/building-extensions/apis/scratch-api)，那里有 `Scratch` 对象、VM、渲染器和音频引擎的完整接口。
