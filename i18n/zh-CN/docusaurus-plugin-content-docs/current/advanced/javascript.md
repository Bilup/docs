---
title: JavaScript 与编译器
sidebar_position: 2
---

# JavaScript 与编译器

JavaScript 在 Bilup 里出现在三个地方：**编译器**，它自动把积木变成 JavaScript；**Patching 扩展**，它运行你在项目里写的代码片段；以及**扩展**，它们添加用 JavaScript 写的积木。本页讲前两个，以及它们背后的全局对象。

## 编译器

Bilup 在脚本首次运行时编译它，然后保留编译后的形式。这就是同一个项目比在 Scratch 里快得多的原因。编译器默认开启，脚本首次触发时短暂的停顿就是那次编译。

你很少需要去想它。有两种情况值得了解：

- **调试与 Scratch 的差异。** 关掉编译器，看看它是否有责任。见[禁用编译器](/advanced/disable-compiler)。
- **阅读输出。** 生成的代码没有格式、没有注释，而且名字像 `b0`。它适合用来检查某个积木做了什么，不适合用来学 JavaScript。

要把它打印到控制台，请在你关心的脚本开始之前运行这句：

```js
vm.enableDebug();
```

每个脚本在编译时会打印出来。用 `vm.disableDebug()` 停止；更早编译的脚本不会再打印，直到它们重新编译。

## 从项目里运行 JavaScript

[Patching 扩展](/extensions/patching)添加三个积木，拼写都是 `js (...)`：

| 积木 | 类型 | 用途 |
| --- | --- | --- |
| `js (1 * 3)` | 报告器 | 求一个表达式的值并报告它。 |
| `js (1 === 1)` | 布尔 | 把表达式当作条件求值。 |
| `js (console.log("hello"))` | 命令 | 为了副作用而执行语句。 |

从**添加扩展 → Patching（Add Extension → Patching）**加载它。代码被放进编译后的脚本里，所以编译器必须开着；关掉时这些积木会抛出 `Patching blocks require the compiler`。

代码在编译后脚本的作用域里运行，那里存在这些名字：

| 名字 | 它是什么 |
| --- | --- |
| `target` | 运行该脚本的角色或舞台。 |
| `runtime` | 运行时：舞台尺寸、目标对象、全局状态。 |
| `stage` | 舞台目标对象。 |
| `thread` | 当前线程（进阶）。 |

所以包含 `target.x` 的报告器报告角色的 x 位置，包含 `console.log(runtime.stageWidth)` 的命令会打印舞台宽度。命令形式接受由分号分隔的多条语句；报告器和布尔形式期望一个表达式，并且不允许 `return`。

## 控制台

每个运行项目的页面都会设置 `window.vm`，所以 `vm` 在浏览器控制台里可用。打开开发者工具（大多数浏览器里是 `F12`，或用浏览器菜单），选择 **Console**，然后试试：

```js
vm.greenFlag();
vm.stopAll();
vm.setFramerate(60);
vm.setTurboMode(true);
vm.runtime.stageWidth;
vm.runtime.targets.map(t => t.getName());
```

在桌面版中，打开 **View → Toggle Developer Tools**。

`vm` 是实时的：改动立即生效，而且没有撤销。

## 什么是真正的全局

| 全局 | 何时存在 | 它是什么 |
| --- | --- | --- |
| `vm` / `window.vm` | VM 挂载之后 | 正在运行的 `VirtualMachine`。 |
| `Scratch` | 非沙箱扩展加载之后 | 扩展 API 对象。 |
| `Scratch.vm` | 与 `Scratch` 一起 | 同一个 VM。 |
| `Scratch.renderer` | 与 `Scratch` 一起 | `RenderWebGL` 实例。 |
| `Scratch.renderer.canvas` | 与 `Scratch` 一起 | WebGL 画布。 |
| `Scratch.gui` | 与 `Scratch` 一起 | `getBlockly()`、`getBlocklyEagerly()`、`wm`、`git`。 |
| `Scratch.translate` | 与 `Scratch` 一起 | 翻译辅助函数。 |
| `ScratchBlocks` | 编辑器工作区加载之后 | Blockly 实例。 |

有两个人们期待的名字**并不**存在：`Scratch.canvas`（请用 `Scratch.renderer.canvas`）和 `Scratch.addons`（插件没有全局 API 对象）。

`Scratch` 只在非沙箱扩展加载期间被赋值，之后保留下来。如果你没有加载过这样的扩展，请用 `vm`。

## 安全

编辑器页面上 JavaScript 周围没有沙箱。

Patching 代码、非沙箱扩展和控制台片段都与编辑器运行在同一个页面里。那个页面有你的 Bilup 会话、本地存储里的设置、项目，以及带你 Cookie 的网络访问。它们中的任何一个都能读取或改动这一切。

Bilup 在运行项目 JavaScript 之前会警告。带 Patching 积木的项目会显示**此项目包含 JavaScript Patching 积木。**，随后是：*"JavaScript Patching 以对 Bilup 的完全访问权限运行。它可能窃取你的登录会话、接管你的账号、读取或修改项目与设置，或运行其他恶意代码。只有在你信任此项目作者时才继续。"*

- 把 `js (...)` 积木、扩展 URL 和控制台片段当成同一件事：你选择要运行的代码。
- 不要粘贴陌生人的片段。"粘贴这个以解锁 X"是常见的攻击手法。
- `Scratch.canFetch`、`Scratch.canOpenWindow` 和其他 `can*` 辅助函数向安全管理器请求同意。它们不是沙箱；无视它们的代码不会被阻止。

扩展比一堆 `js (...)` 积木更容易审查，因为它的代码在一个文件里。无论如何，它都以完全访问权限运行。

## 打包

[Packager](/packager/overview)把编译后的运行时与项目打包在一起，所以依赖编译器的代码在编辑器外也能继续工作。它不是安全边界：同样的 JavaScript 在打包后的页面里运行。

## 另请参阅

- [Patching 扩展](/extensions/patching)
- [禁用编译器](/advanced/disable-compiler)
- [非沙箱扩展](/building-extensions/unsandboxed)
- [构建扩展](/building-extensions/introduction)
