---
title: 進階積木自訂
sidebar_position: 10
---

# 進階積木自訂

本頁講幾種超出一般積木描述格式的技巧。它們都需要[非沙箱擴充功能](/building-extensions/unsandboxed)，而且都會伸進 Bilup 那些並不穩定的內部結構。

:::warning
這裡的每一樣東西都在操作內部物件和編輯器的 DOM。Bilup 或 Blockly 更新時它可能會壞掉，螢幕閱讀器看不到它，而且它在[打包器](/packager/overview)和播放器裡不生效。只有當一般積木格式確實做不到你要的效果時才用它，並且每次 Bilup 更新後都要重新測試。
:::

## 一個執行階段打補丁的輔助函式

很多進階擴充功能會包住 Bilup 既有的某個方法，在仍然呼叫原方法的同時加上自己的行為。下面這個小幫手是做這件事的常見安全寫法，其中還保證了只打一次補丁：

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

每個替換函式收到的第一個參數是 `callOriginal`，所以由它決定是否以及何時執行原方法：

```js
patch(vm.runtime.constructor.prototype, {
  visualReport(callOriginal, target, blockId, value) {
    callOriginal(target, blockId, value); // keep normal behavior
    // then do something extra with blockId / value
  }
});
```

如果你的擴充功能可以被停用，就配一個對應的 `unpatch`，並（像上面那樣）把原方法存起來，好把它們還原回去。

## 替換積木的外觀

Bilup 透過 Blockly 把積木渲染成 SVG。非沙箱擴充功能可以搆到 Blockly 的主工作區，找到自己的積木，替換它們 SVG 群組裡的內容，比如用圖片取代文字。「Image Blocks」擴充功能就是這麼做的。

思路是：給積木一段空的（或幾乎空的）文字，然後每當工作區發生變化，就找出型別是你的完整 opcode 的那些積木，重寫它們 `<g>` 元素的內容。`window.Blockly.getMainWorkspace()` 是編輯器的工作區；`getAllBlocks()` 回傳所有已渲染的積木，`getSvgRoot()` 給出它的 `<g>` 元素。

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

幾點說明：

- 末尾的 `<!--rotationCenter:x:y-->` 註解是 Scratch 的 SVG 載入器標記中心點的方式；要保留它。
- 讓積木標籤（幾乎）為空，這樣只顯示你的視覺內容。像 `‎` 這樣的零寬字元可以當作 `text` 的值。
- 重注入會頻繁執行，所以 DOM 操作要輕，並且在元素已經有你的自訂內容時儘早回傳（就是那個 `!g.querySelector('svg#custom')` 檢查）。
- 同樣的 `foreignObject` 技巧可以嵌入 HTML、影片或 iframe，但你嵌得越多，積木就越脆弱、越笨重。插入任何外部 URL 前都要驗證。

## 搆到另一個擴充功能

非沙箱擴充功能能看到有哪些擴充功能已載入，並且在了解其內部結構的情況下呼叫它們。這種做法的本質是脆弱的（它依賴另一個擴充功能私有的結構），所以把它當最後一招，並且要優雅地失敗。

```js
// Is an extension loaded?
const loaded = vm.extensionManager.isExtensionLoaded('someid');

// The registered instance of an extension, if you need its methods:
const instance = vm.runtime[`ext_someid`];
if (instance && typeof instance.someMethod === 'function') {
  instance.someMethod();
}
```

擴充功能之間沒有受支援的公開約定。如果兩端都由你控制，優先使用一個你自己定義的、小而明確的介面（比如 `window` 上一個約定好的屬性），而不是去戳私有欄位，並且始終對另一側不存在的情況做防護。

## 下一步

下一步，[一個專門為開發做的伺服器](/building-extensions/better-development-server)，它能免掉強制重新整理的麻煩。
