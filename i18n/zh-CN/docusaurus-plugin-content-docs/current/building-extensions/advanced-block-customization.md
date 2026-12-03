---
title: 高级积木定制
sidebar_position: 10
---

# 高级积木定制

本页讲几种超出常规积木描述格式的技巧。它们都需要[非沙箱扩展](/building-extensions/unsandboxed)，而且都会伸进 Bilup 那些并不稳定的内部结构。

:::warning
这里的每一样东西都在操作内部对象和编辑器的 DOM。Bilup 或 Blockly 更新时它可能会坏掉，屏幕阅读器看不到它，而且它在[打包器](/packager/overview)和播放器里不生效。只有当常规积木格式确实做不到你要的效果时才用它，并且每次 Bilup 更新后都要重新测试。
:::

## 一个运行时打补丁的辅助函数

很多高级扩展会包住 Bilup 已有的某个方法，在仍然调用原方法的同时加上自己的行为。下面这个小助手是做这件事的常见安全写法，其中还保证了只打一次补丁：

```js
const PATCHES_ID = '__myextension_patches';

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

每个替换函数收到的第一个参数是 `callOriginal`，所以由它决定是否以及何时运行原方法：

```js
patch(vm.runtime.constructor.prototype, {
  visualReport(callOriginal, target, blockId, value) {
    callOriginal(target, blockId, value); // keep normal behavior
    // then do something extra with blockId / value
  }
});
```

如果你的扩展可以被停用，就配一个对应的 `unpatch`，并（像上面那样）把原方法存起来，好把它们还原回去。

## 替换积木的外观

Bilup 通过 Blockly 把积木渲染成 SVG。非沙箱扩展可以够到 Blockly 的主工作区，找到自己的积木，替换它们 SVG 组里的内容，比如用图片取代文字。“Image Blocks”扩展就是这么做的。

思路是：给积木一段空的（或几乎空的）文字，然后每当工作区发生变化，就找出类型是你的完整 opcode 的那些积木，重写它们 `<g>` 元素的内容。`window.Blockly.getMainWorkspace()` 是编辑器的工作区；`getAllBlocks()` 返回所有已渲染的积木，`getSvgRoot()` 给出它的 `<g>` 元素。

```js
function injectVisuals() {
  const workspace = window.Blockly && window.Blockly.getMainWorkspace();
  if (!workspace) return;

  for (const blockSvg of workspace.getAllBlocks()) {
    if (blockSvg.type !== 'imageBlocks_cat') continue; // full opcode: <id>_<opcode>
    const g = blockSvg.getSvgRoot();
    if (!g || g.querySelector('svg#custom')) continue;
    g.innerHTML = `<svg id="custom" width="92" height="92" viewBox="0,0,92,92">
      <image href="https://example.com/cat.png" height="92" width="92" />
    </svg><!--rotationCenter:46:46-->`;
  }
}

vm.runtime.on('PROJECT_CHANGED', injectVisuals);
vm.runtime.on('BLOCK_DRAG_UPDATE', injectVisuals);
vm.runtime.on('BLOCK_DRAG_END', injectVisuals);
```

几点说明：

- 末尾的 `<!--rotationCenter:x:y-->` 注释是 Scratch 的 SVG 加载器标记中心点的方式；要保留它。
- 让积木标签（几乎）为空，这样只显示你的视觉内容。像 `‎` 这样的零宽字符可以当作 `text` 的值。
- 重注入会频繁运行，所以 DOM 操作要轻，并且在元素已经有你的自定义内容时尽早返回（就是那个 `!g.querySelector('svg#custom')` 检查）。
- 同样的 `foreignObject` 技巧可以嵌入 HTML、视频或 iframe，但你嵌得越多，积木就越脆弱、越笨重。插入任何外部 URL 前都要校验。

## 够到另一个扩展

非沙箱扩展能看到有哪些扩展已加载，并且在了解其内部结构的情况下调用它们。这种做法的本质是脆弱的（它依赖另一个扩展私有的结构），所以把它当最后一招，并且要优雅地失败。

```js
// Is an extension loaded?
const loaded = vm.extensionManager.isExtensionLoaded('someid');

// The registered instance of an extension, if you need its methods:
const instance = vm.runtime[`ext_someid`];
if (instance && typeof instance.someMethod === 'function') {
  instance.someMethod();
}
```

扩展之间没有受支持的公开约定。如果两端都由你控制，优先用一个你自己定义的、小而明确的接口（比如 `window` 上一个约定好的属性），而不是去戳私有字段，并且始终对另一侧不存在的情况做防护。

## 下一步

下一步，[一个专门为开发做的服务器](/building-extensions/better-development-server)，它能免掉强制刷新的麻烦。
