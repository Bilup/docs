---
title: 扩展结构
sidebar_position: 2
---

# 扩展结构

编译扩展就是一个普通扩展加上一次 `Scratch.vm.exports.compiler.register` 调用。本页讲这次调用的形态。[下一页](/building-extensions/compiled/first-extension)会构建一个完整示例。

## 骨架

```js
(function(Scratch) {
  'use strict';
  if (!Scratch.extensions.unsandboxed) {
    throw new Error('This extension must run unsandboxed');
  }

  const { vm, BlockType, ArgumentType } = Scratch;
  const { compiler } = vm.exports;
  const T = compiler.types; // ANY, NUMBER, NUMBER_OR_NAN, STRING, BOOLEAN, COMMAND

  // 1. Tell the compiler how to generate JavaScript for each block.
  compiler.register('mathutils', {
    square: {
      type: T.NUMBER,
      compile: ({ input }) => `(${input.number('NUMBER')} ** 2)`
    }
  });

  // 2. Register the extension normally, with a fallback func per block.
  class MathUtils {
    getInfo() {
      return {
        id: 'mathutils',
        name: 'Math Utils',
        blocks: [
          {
            opcode: 'square',
            blockType: BlockType.REPORTER,
            text: 'square of [NUMBER]',
            arguments: { NUMBER: { type: ArgumentType.NUMBER, defaultValue: 5 } }
          }
        ]
      };
    }
    // Interpreter fallback: runs when the block is not compiled.
    square(args) {
      return Scratch.Cast.toNumber(args.NUMBER) ** 2;
    }
  }
  Scratch.extensions.register(new MathUtils());
})(Scratch);
```

这里发生了两次独立的注册。`compiler.register` 教会编译器；`Scratch.extensions.register` 把积木加入积木区并提供解释器回退。积木的 `opcode`（`square`）和扩展 `id`（`mathutils`）把它们串起来：在内部，编译器条目的键是 `mathutils_square`，正好就是该积木的完整 opcode。

## compiler.register(extensionId, blocks)

- `extensionId`：你的扩展 `id`，与你在 `getInfo` 中传入的字符串相同。
- `blocks`：一个对象，把每个积木的 `opcode` 映射到描述符。

每个描述符包含：

| 字段 | 说明 |
|:--|:--|
| `type` | `compiler.types` 之一。它是积木产生的值的类型（堆叠积木则是 `COMMAND`）。 |
| `compile` | 一个为该积木返回**JavaScript 源码字符串**的函数。 |

`compiler.types`：

| 类型 | 用于 |
|:--|:--|
| `NUMBER` | 总是产生数字的报告积木。 |
| `NUMBER_OR_NAN` | 产生可能为 `NaN` 的数字的报告积木。 |
| `STRING` | 产生字符串的报告积木。 |
| `BOOLEAN` | 布尔报告积木。 |
| `ANY` | 类型事先未知的报告积木。 |
| `COMMAND` | 执行一个动作且不返回任何值的堆叠积木。 |

选择具体的类型能帮助编译器跳过下游多余的转换，所以优先选你的积木真正能保证的最窄类型。

## 编译上下文

`compile` 接收一个对象：

```js
compile: ({ input, field, mutation, runtime, target, stage }) => `...`
```

| 属性 | 提供什么 |
|:--|:--|
| `input(name)` | 输入 `name` 的 JavaScript 源码，转换为 "any"。 |
| `input.number(name)` | 转换为数字的输入源码。 |
| `input.string(name)` | 转换为字符串的输入源码。 |
| `input.boolean(name)` | 转换为布尔的输入源码。 |
| `input.numberOrNaN(name)` | 转换为可能为 `NaN` 的数字的输入源码。 |
| `input.raw(name)` | 不做转换的输入源码。对于字面量，这就是裸值。 |
| `field(name)` | 字段 `name` 的值，已经过 JSON 编码（可以安全地作为字符串字面量放进源码）。 |
| `mutation` | 积木的 mutation 对象（用于可变参数积木）。 |
| `runtime`、`target`、`stage` | 字符串形式的变量名，在生成的代码中分别指向运行时、当前目标和舞台。用它们访问引擎状态。 |

关键的思维模型：`compile` 在编译时运行并返回**文本**。`input.*` 辅助函数返回文本（一个 JavaScript 表达式），你通过字符串插值拼出更大的表达式。你返回的内容会被拼接进编译后的脚本，在运行时执行。

## 真实的内置示例

Bilup 自己的工具运算符就是这样注册的，代码在 `scratch-vm/src/compiler/mists-utils.js`。其中几个 `compile` 函数原样如下：

```js
// number result
power:   c('number', ({ input: i }) => `Math.pow(${i.number('A')}, ${i.number('B')})`),
clamp:   c('number', ({ input: i }) => `Math.min(Math.max(${i.number('A')}, ${i.number('B')}), ${i.number('C')})`),

// boolean result
notequals: c('boolean', ({ input: i }) => `(${i.string('A')} !== ${i.string('B')})`),
starts:    c('boolean', ({ input: i }) => `(${i.string('A')}).startsWith(${i.string('B')})`),

// string result
replaceall: c('string', ({ input: i }) => `(${i.string('A')}).replaceAll(${i.string('C')}, ${i.string('B')})`),

// reaching runtime state
stagewidth: c('number', ({ runtime }) => `${runtime}.stageWidth`),

// no inputs
pi: c('number', () => 'Math.PI'),
```

那里的 `c` 就是 `const c = (type, compile) => Object.freeze({type, compile});`。你自己调用 `compiler.register` 时，直接传入相同的 `{type, compile}` 形状。

`compile` 必须返回字符串。当运算符优先级可能咬你时，用括号包住表达式：输入可能展开成类似 `a + b` 的东西，而 `${i.number('A')} ** 2` 如果输入外面没有括号，就会解析错误。

## 回退函数

积木仍然需要类里的普通方法（上面的 `square(args)`）。只要没有使用编译器它就会运行：编辑器设置里开启 **Disable Compiler** 时，在没有 Bilup 编译器的运行时里，以及编译器不得不回退到解释器的任何代码路径中。让回退行为与编译版本完全一致，这样结果永远不会不同。

## 下一步

从头到尾[构建第一个编译扩展](/building-extensions/compiled/first-extension)。
