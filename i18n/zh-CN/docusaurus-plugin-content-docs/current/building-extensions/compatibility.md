---
title: 保持兼容性
sidebar_position: 8
---

# 保持兼容性

一旦有人用你的扩展做了项目，用错方式改动它实际上就是在**损坏那些项目**：积木消失、参数错位、值出问题。下面这些规则讲的就是怎么避免这种事。

根本原因在于项目是怎么保存的。保存的项目通过内部标识符引用你的积木（扩展 ID、积木 opcode 和参数名），而不是通过它们的标签。改掉其中任何一个标识符，保存的项目就再也找不到那个积木了。

## 绝对不能改的东西

### 扩展 ID

```js
getInfo() {
  return {
    id: 'fetch', // must never change
    // ...
  };
}
```

### 积木的 opcode 和类型

不要重命名 opcode，也不要把它挪作他用。不要改积木的 `blockType`，只有两个安全的例外：`REPORTER` 改 `BOOLEAN`，以及 `HAT` 改 `EVENT`。其他任何改动（比如 `HAT` 改 `BOOLEAN`）都会弄坏项目。要替换一个积木，就新加一个，把旧的隐藏掉（见下文）。

### 删除积木

永远不要删掉项目可能在用的积木。用 `hideFromPalette: true` 把它藏起来。已有的副本继续能跑；它只是不再出现在积木区里。

### 参数的标识符和类型

参数的键（`text: 'block [INPUT]'` 里的 `INPUT`）以及它的 `type` 都不能改或删除。

### 给已有的积木加参数

不要给已经存在的积木加参数。改成新增一个积木，并把旧积木改成调用新积木来实现：

```js
blocks: [
  {
    blockType: Scratch.BlockType.REPORTER,
    opcode: 'oldBlock',
    text: 'old [INPUT1]',
    arguments: { INPUT1: { /* ... */ } },
    hideFromPalette: true
  },
  {
    blockType: Scratch.BlockType.REPORTER,
    opcode: 'newBlock',
    text: 'new [INPUT1] [INPUT2]',
    arguments: { INPUT1: { /* ... */ }, INPUT2: { /* ... */ } }
  }
]
```

```js
oldBlock(args) {
  return this.newBlock({ ...args, INPUT2: 'Default value' });
}
newBlock(args) {
  // ...
}
```

### `isTerminal`

如果一个 `COMMAND` 积木本来没有 `isTerminal: true`，就不要加。已有的项目在它下面接过积木，加上去就会坏掉。改成新增一个积木。

### 菜单上的 `acceptReporters`

永远不要在字段（`acceptReporters: false`）和输入（`acceptReporters: true`）之间切换菜单。这会损坏项目。新建一个菜单和一个积木。

### 行为

修修小 bug 通常没问题。显著改变积木的行为则可能弄坏依赖旧行为的项目。唯一可靠的保障是充分的测试。

## 可以安全改动的东西

扩展元数据：`name`、`docsURI`、`color1`/`color2`/`color3`、`menuIconURI`、`blockIconURI`。

每个积木和参数：

- `text`，只要它仍然包含同样的参数（重新排列顺序没关系）
- `func`，如果你想重命名方法又不动 `opcode`。让 `opcode` 保持不变，把 `func` 指向新的方法名。
- `disableMonitor`（打开它会隐藏复选框，但已有的监视器会保留）
- `blockShape`（报告积木的轮廓）和 `branchIconURI`（循环积木上的图标）
- `hideFromPalette`
- `filter`（加上它会把积木从积木区隐藏，但已有的副本会保留）
- `defaultValue`
- 图片输入上的 `dataURI` 和 `flipRTL`

菜单里的条目 `text` 可以随意改，但改条目的 `value` 有风险。增加菜单条目永远是安全的；删掉它们是危险的。

## 确实必须破坏兼容性的时候

有时确实没有兼容的路可走。这种情况下，**用新 ID 做一个全新的扩展**，把旧的留着不动。如果 `fetch` 需要重新设计，就发布 `fetch2`，同时让 `fetch` 继续能用。

## 下一步

下一步是 C 形积木：[自定义循环和条件积木](/building-extensions/custom-c-blocks)。
