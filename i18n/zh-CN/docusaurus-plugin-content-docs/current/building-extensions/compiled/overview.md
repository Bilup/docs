---
title: 编译扩展概览
sidebar_position: 1
---

# 编译扩展

Bilup 不逐个积木地解释项目。它把项目**编译**：积木被转换成 JavaScript，由浏览器以原生速度运行。普通扩展积木是编译后的代码所调用的函数，对大多数情况来说足够快，但仍然是一次解释器风格的调用。

编译扩展更进一步。它告诉编译器如何把你的积木*内联*转换成 JavaScript，因此完全不会调用你的函数。对于数学积木，这就是“调用扩展并返回 `Math.pow(a, b)`”与直接把 `Math.pow(a, b)` 嵌入脚本的区别。

## 何时值得

只有当积木很小且运行很多次时，编译它才有帮助：数学、字符串处理和其他紧密循环操作。对于以实际工作为主的积木（网络请求、绘制、等待）它毫无作用，而且会增加复杂度。

在以下情况使用编译积木：

- 操作开销很低，但每帧被调用数千次，并且在性能分析中能看到解释器开销。
- 你能把积木表示为一个简短的 JavaScript 表达式。

当积木要做任何实质性的事情时、当你在做原型时，或者当额外复杂度不划算时，还是用[普通扩展](/building-extensions/introduction)。

## 要求

- 编译扩展必须以[非沙箱](/building-extensions/unsandboxed)方式运行；它们使用 `Scratch.vm.exports`，而它只存在于主页面中。
- 它们依赖 Bilup 的编译器，因此在 Bilup 和[打包器](/packager/overview)中运行，但在原版 Scratch 中不行。
- 你总是要提供一个普通方法作为回退，这样当编译器关闭时（**Disable Compiler** 设置）或在不带 Bilup 编译器的任何环境中，积木仍然可用。

## 两种做法

Bilup 在 `Scratch.vm.exports` 上暴露两个编译器入口点：

- **`vm.exports.compiler.register(...)`** 是受支持的稳定方式。你为每个积木注册一个返回 JavaScript 源码字符串的小 `compile` 函数。本节其余部分讲的就是它。
- **`vm.exports.i_will_not_ask_for_help_when_these_break()`** 为*旧的* TurboWarp 风格（修补编译器的内部生成器）返回一个兼容垫片。它存在是为了让较旧的编译扩展继续工作。这个名字是一个字面警告：它不受支持，按约定没有文档，并且可能在任何一个版本中失效。只用它来让遗留扩展继续运行；新的扩展用 `compiler.register` 编写。见[修补编译器](/building-extensions/compiled/patching)。

## 开始使用

先读[普通扩展开发](/building-extensions/introduction)；编译积木仍然是一个普通积木，只是额外挂上了编译器条目。然后继续看[扩展结构](/building-extensions/compiled/structure)。
