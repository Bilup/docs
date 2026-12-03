---
title: 你的第一个编译扩展
sidebar_position: 4
---

# 你的第一个编译扩展

我们来构建一个小巧的“Math Utils”扩展，用两个编译报告积木 `square` 和 `power`，基于受支持的 [`compiler.register` API](/building-extensions/compiled/structure)。

## 样板代码

编译扩展必须以非沙箱方式运行，所以先做检查，并取出你需要的部分：

```js
(function(Scratch) {
  'use strict';
  if (!Scratch.extensions.unsandboxed) {
    throw new Error('Math Utils must run unsandboxed');
  }

  const { vm, BlockType, ArgumentType } = Scratch;
  const { compiler } = vm.exports;
  const T = compiler.types;
```

## 注册编译实现

每个条目是 `type` 加上一个返回 JavaScript 源码的 `compile` 函数。两个报告积木都产生数字，所以它们的类型是 `T.NUMBER`：

```js
  compiler.register('mathutils', {
    square: {
      type: T.NUMBER,
      compile: ({ input }) => `(${input.number('NUMBER')} ** 2)`
    },
    power: {
      type: T.NUMBER,
      compile: ({ input }) => `Math.pow(${input.number('BASE')}, ${input.number('EXPONENT')})`
    }
  });
```

`input.number('NUMBER')` 会展开为一个 JavaScript 表达式，它会求值 `NUMBER` 输入并转换成数字。`square` 外面的括号很重要：`NUMBER` 可能展开成类似 `a + b` 的东西，而 `a + b ** 2` 会先算 `**` 再算 `+`。

## 注册带回退的积木

现在是普通扩展。`opcode` 必须与你注册的键一致，并且每个积木都有一个普通方法，在未编译运行时产生相同的结果：

```js
  class MathUtils {
    getInfo() {
      return {
        id: 'mathutils',
        name: 'Math Utils',
        color1: '#4C97FF',
        blocks: [
          {
            opcode: 'square',
            blockType: BlockType.REPORTER,
            text: 'square of [NUMBER]',
            arguments: {
              NUMBER: { type: ArgumentType.NUMBER, defaultValue: 5 }
            }
          },
          {
            opcode: 'power',
            blockType: BlockType.REPORTER,
            text: '[BASE] to the power of [EXPONENT]',
            arguments: {
              BASE: { type: ArgumentType.NUMBER, defaultValue: 2 },
              EXPONENT: { type: ArgumentType.NUMBER, defaultValue: 3 }
            }
          }
        ]
      };
    }

    square(args) {
      return Scratch.Cast.toNumber(args.NUMBER) ** 2;
    }
    power(args) {
      return Math.pow(Scratch.Cast.toNumber(args.BASE), Scratch.Cast.toNumber(args.EXPONENT));
    }
  }

  Scratch.extensions.register(new MathUtils());
})(Scratch);
```

这就是完整的扩展。

## 测试它

1. 在编辑器里以非沙箱方式加载它（从 `http://localhost:8000/` 加载，或使用“run without sandbox”选项；见[非沙箱扩展](/building-extensions/unsandboxed)）。
2. 使用 `square of (5)`，确认它报告 `25`。
3. 喂给它不同类型的输入：字面量、变量，以及像 `square of ((3 + 2))` 这样的嵌套报告积木。它们都应该正常工作，因为 `input.number` 会编译输入所产生的任何表达式。
4. 检查回退：把 `square of` 报告积木放到舞台上作为监视器（点击它的勾选框），确认值为 `25`。监视器走的是同一个编译器，所以这只证明编译路径可用。要实际执行 `square(args)`，打开编辑器设置，启用 **Disable Compiler**，然后再次运行积木。两个结果必须一致；之后把编译器重新打开。

让回退版本和编译版本保持同步。如果它们可能不一致，项目的行为就会随编译器是否开启而不同，那是一个很难查的 bug。

## 下一步

[进阶编译技巧](/building-extensions/compiled/advanced)：命令积木、可变参数输入、原始输入，以及访问运行时状态。
