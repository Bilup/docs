---
title: 补丁
sidebar_position: 3
---

# 补丁

**补丁**把原始 JavaScript 放进积木里。项目编译时，积木中的代码被拼接进编译后的脚本，并在那里运行。这个扩展以 id `patching` 捆绑在编辑器中。

从**添加扩展**加载它并选择**补丁**。

:::warning
补丁被标记为与 Scratch 不兼容。使用它的项目无法上传到 Scratch 网站。
:::

## 积木

三个积木形状相同，只在如何处理结果上不同。

### js `[code]` — 报告积木

```scratch
(js [1 * 3])
```

把代码当作表达式求值并报告值。默认是 `1 * 3`，报告 `3`。

### js `[code]` — 布尔积木

```scratch
<js [1 === 1]>
```

把代码当作表达式求值，并把结果当作真/假值。默认是 `1 === 1`。

### js `[code]` — 命令积木

```scratch
js [console.log("hello")]
```

把代码当作语句运行，用于产生副作用。默认会把 `hello` 输出到浏览器控制台。

报告积木和布尔积木形式里只写一个表达式。命令形式接受语句，所以用分号分隔的多条语句在这里可以用。

## 它需要编译器

这些积木只在编译输出中工作。每个积木都附带一个总是抛出 `Patching blocks require the compiler` 的函数，而编译器会用你的代码替换这个积木。关闭编译器时就没有东西来替换它，积木会在运行时失败。

编译器默认开启。如果某个项目的补丁积木突然抛出这条消息，检查设置里是不是把编译关掉了；见[禁用编译器](/advanced/disable-compiler)和 [JavaScript 与编译器](/advanced/javascript)。

## 安全

:::warning
补丁以与页面其余部分相同的权限运行你放进积木里的任何 JavaScript。
:::

- 代码可以读取和更改项目能碰的任何东西，包括 VM、项目数据和网络请求。
- 语法错误或抛出的异常会破坏它被插入的那条编译线程，而不只是那一个积木。
- 你打开含有补丁积木的项目时会额外弹出警告：*“This project contains JavaScript patching blocks.”* 对话框会说明这段代码对 Bilup 有完全访问权限，可能窃取你的登录会话或接管你的账号。只有在你亲自编写或检查过这个项目时才继续。

把补丁积木当作粘贴到浏览器控制台里的代码。如果你不会把某个字符串粘贴到那里，就不要把它放进积木。

## 安全用法

补丁适合快速实验和小型单行代码：记录一个值、读取一个全局变量，或者在调试时调用浏览器 API。它不适合用来搭建项目逻辑，因为代码对积木编辑器不可见、无法翻译，也不受任何检查。

如果你需要结构化、能参与编译项目的 JavaScript，带有积木定义和正规输入，请改用[编译扩展](/building-extensions/compiled/overview)。[旧式补丁方式](/building-extensions/compiled/patching)页面介绍了编译器支持的 JavaScript 通常怎么写。

## 另请参阅

- [JavaScript 与编译器](/advanced/javascript)
- [禁用编译器](/advanced/disable-compiler)
- [Bilup 积木](/extensions/bilup-blocks)
- [自定义扩展](/extensions/custom-extension)
