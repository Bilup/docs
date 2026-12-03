---
title: 遗留的修补方式
sidebar_position: 3
---

# 遗留的修补方式

在 Bilup 加入 [`compiler.register` API](/building-extensions/compiled/structure) 之前，编译扩展是通过**修补编译器的内部代码生成器**来实现的。本页解释这种更旧的做法，以便你识别并维护现有扩展。新工作请用 `compiler.register`；它更短、受支持，而且不会因编译器重写而失效。

:::warning
这里的一切都会经过 Bilup 明确标记为不受支持的 API。这个访问器的名字字面上就是 `i_will_not_ask_for_help_when_these_break`。编译器的内部已经重写过一次（这就是兼容垫片存在的原因），而且它们还可能再变。不要在这上面构建新扩展。
:::

## 兼容垫片

旧的 TurboWarp 编译扩展修补两个生成器类：`ScriptTreeGenerator`（把积木变成中间树）和 `JSGenerator`（把该树变成 JavaScript）。Bilup 当前的编译器结构不同，所以它提供一个兼容垫片来模拟旧类：

```js
const compilerAPI = vm.exports.i_will_not_ask_for_help_when_these_break();
const { JSGenerator, ScriptTreeGenerator } = compilerAPI;
```

调用它会把 Bilup 切换到遗留兼容模式。返回的对象在行为上足够像旧生成器，让现有扩展继续工作。

那些扩展使用的模式是一个“patch”辅助函数，它在保留原方法的同时包装它：

```js
const PATCHES_ID = 'myextension_patches';
const patch = (obj, functions) => {
  if (obj[PATCHES_ID]) return;
  obj[PATCHES_ID] = {};
  for (const name in functions) {
    const original = obj[name];
    obj[PATCHES_ID][name] = original;
    obj[name] = function (...args) {
      const callOriginal = (...a) => (original ? original.call(this, ...a) : undefined);
      return functions[name].call(this, callOriginal, ...args);
    };
  }
};
```

然后它们修补两个生成器上的 `descendStackedBlock` 和 `descendInput`，以识别自己的积木 opcode，在树阶段产生中间节点，并在 JavaScript 阶段生成源码。JavaScript 阶段使用从生成器导出中取出的 `TypedInput` 等辅助工具和类型常量（`TYPE_NUMBER` 等），并写入 `this.source`。

要让这样的扩展继续活着，你不需要学这些细节；你只需要知道 (a) 它依赖这个垫片，(b) 现代等价写法要小得多。

## 同一个积木的两种写法

遗留风格中的一个“square”报告积木需要在每个阶段各打一个补丁，以匹配它的 opcode 并生成 `(${n} * ${n})`。现代等价写法则就是全部内容：

```js
vm.exports.compiler.register('mathutils', {
  square: {
    type: vm.exports.compiler.types.NUMBER,
    compile: ({ input }) => `(${input.number('NUMBER')} ** 2)`
  }
});
```

如果你在维护一个遗留扩展且有条件，把它移植到 `compiler.register` 就能完全去掉对不受支持垫片的依赖。

## 更新的内部访问器

Bilup 还暴露了 `vm.exports.these_broke_before_and_will_break_again()`，它返回*当前*的编译器内部（真正的 `IRGenerator`、`ScriptTreeGenerator`，`IntermediateInput`/`IntermediateStackBlock` 类，以及 `StackOpcode` / `InputOpcode` / `InputType` 枚举）。它带有同样的“不受支持、会坏”警告。它的存在是为了那些确实需要深入新编译器的扩展；几乎没有扩展需要，因为 `compiler.register` 覆盖了正常情况。

## 下一步

跳过遗留路径，[用受支持的方式构建第一个编译扩展](/building-extensions/compiled/first-extension)。
