---
title: 进阶编译技巧
sidebar_position: 5
---

# 进阶编译技巧

本页讲 [`compiler.register` API](/building-extensions/compiled/structure) 中超出普通报告积木的部分：命令积木、字段、可变参数输入、原始输入，以及访问运行时状态。这里的一切都对照 Bilup 自己内置运算符的编译方式验证过。

牢记这个思维模型：`compile` **只在编译时运行一次**，并返回**一段 JavaScript 字符串**。它自己不能做运行时的工作；它决定生成的代码会做哪些运行时工作。任何必须对运行中的项目做出反应的东西，都必须放在你返回的字符串里。

## 命令积木

给描述符设置 `type: COMMAND`。你返回的字符串会被当作语句使用（编译器会补上 `;`），所以返回一个带副作用的表达式：

```js
compiler.register('myext', {
  logmessage: {
    type: T.COMMAND,
    compile: ({ input }) => `console.log(${input.string('MESSAGE')})`
  }
});
```

要运行多条语句，把它们包进一个立即调用的函数：

```js
compile: ({ input, target }) =>
  `(() => { const n = ${input.number('N')}; ${target}.setXY(n, n); })()`
```

## 访问运行时、目标和舞台

上下文提供的是在生成作用域中指向引擎对象的变量名。把它们插值进你的源码：

```js
compiler.register('myext', {
  stagewidth: {
    type: T.NUMBER,
    compile: ({ runtime }) => `${runtime}.stageWidth`
  },
  myx: {
    type: T.NUMBER,
    compile: ({ target }) => `${target}.x`
  }
});
```

`runtime` 是运行时，`target` 是运行该积木的目标，`stage` 是舞台。例如，内置的舞台宽度积木会编译成一个返回 `runtime.stageWidth` 的模板。

## 字段

`field(name)` 返回已经 JSON 编码过的字段值，所以可以安全地作为字符串字面量拼接：

```js
compile: ({ field }) => `someTable[${field('CHOICE')}]`
// if the CHOICE field is "red", this becomes: someTable["red"]
```

## 输入转换

选择与你的 JavaScript 期望相匹配的转换。选对了可以避免输出中多余的转换。

| 辅助函数 | 生成 |
|:--|:--|
| `input('A')` | 输入，转换为 "any"。 |
| `input.number('A')` | 转换为数字。 |
| `input.numberOrNaN('A')` | 转换为可能为 `NaN` 的数字。 |
| `input.string('A')` | 转换为字符串。 |
| `input.boolean('A')` | 转换为布尔。 |
| `input.raw('A')` | 不做转换。对于运算符下拉菜单，这就是裸的运算符文本。 |

`input.raw` 就是让把运算符作为字段接收的积木构建表达式的方式。内置的比较积木正是这么做的：

```js
compare: {
  type: T.BOOLEAN,
  compile: ({ input: i }) => `(${i.number('A')} ${i.raw('C')} ${i.number('B')})`
}
// with C = "<", this becomes: (a < b)
```

只在你能控制的值或固定菜单上使用 `raw`。把任意用户字符串作为原始源码拼接会有注入风险。

## 可变参数输入

接受可变数量输入的积木（比如对多个值求 `min`/`max`）从 `mutation` 读取数量。Bilup 就是这样编译自己的可变参数 `operator_min` 和 `operator_max` 的，只是改了标识符：

```js
const variadic = (name, input, mutation) => {
  // Guard against a corrupted or malicious project with a huge itemcount.
  const count = Math.min(Math.max(2, parseInt(mutation.itemcount, 10) || 2), 20);
  return `Math.${name}(${Array.from({length: count}, (_, index) => input.number(`NUM${index + 1}`)).join(',')})`;
};

compiler.register('myext', {
  min: { type: T.NUMBER, compile: ({ input, mutation }) => variadic('min', input, mutation) },
  max: { type: T.NUMBER, compile: ({ input, mutation }) => variadic('max', input, mutation) }
});
```

这里的输入命名为 `NUM1`、`NUM2` 等等，与内置运算符积木一致；你自己的积木声明什么名字就用什么名字。上限很重要：项目可能带着一个被破坏或手工改成一百万的 `itemcount`，如果没有 `Math.min(..., 20)`，你就会生成一个带一百万参数的调用。

## 选择结果类型

`type` 是积木产生的值，编译器用它来跳过消费你输出的积木中的转换。要诚实：

- 只有当结果总是真实数字时才用 `NUMBER`。如果它可能是 `NaN`（比如一次可能失败的解析），就用 `NUMBER_OR_NAN`，否则编译器可能假定它是有效数字，并跳过调用方需要的 `NaN` 防护。
- 当你无法承诺类型时用 `ANY`，例如 `JSON.parse` 的结果。

```js
jsonparse: { type: T.ANY, compile: ({ input: i }) => `JSON.parse(${i.string('A')})` }
```

## 优先级与括号

输入会展开成完整表达式，而不只是字面量，所以对任何运算符优先级可能改变含义的地方都加括号。最好同时包住输入和整个结果：

```js
// risky: input might be `a + b`
compile: ({ input: i }) => `${i.number('X')} ** 2`
// safe
compile: ({ input: i }) => `((${i.number('X')}) ** 2)`
```

## 保持回退同步

每个编译积木仍然需要它的解释器方法（见[你的第一个编译扩展](/building-extensions/compiled/first-extension)）。只要不使用编译器它就会运行，所以它必须计算出相同的结果。当你改变编译逻辑时，也要改变回退。

## 不要做的事

编译器是刻意做窄的，这正是要点。它没有受支持的 API 来做多趟编译、把共享辅助函数提升进输出、挂钩编译器的生命周期，或在编译时持有跨积木的状态。如果你发现自己想要这些，那这个积木大概太大了，不值得编译；改成写成普通的[非沙箱积木](/building-extensions/unsandboxed)。

## 另见

- [编译扩展概览](/building-extensions/compiled/overview)
- [遗留的修补方式](/building-extensions/compiled/patching)
