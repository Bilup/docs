---
title: 遺留的修補方式
sidebar_position: 3
---

# 遺留的修補方式

在 Bilup 加入 [`compiler.register` API](/building-extensions/compiled/structure) 之前，編譯擴充功能是透過**修補編譯器的內部程式碼產生器**來實作的。本頁解釋這種更舊的做法，以便你辨識並維護現有擴充功能。新工作請用 `compiler.register`；它更短、受支援，而且不會因編譯器重寫而失效。

:::warning
這裡的一切都會經過 Bilup 明確標記為不受支援的 API。這個存取器的名稱字面上就是 `i_will_not_ask_for_help_when_these_break`。編譯器的內部已經重寫過一次（這就是相容墊片存在的原因），而且它們還可能再變。不要在這上面建置新擴充功能。
:::

## 相容墊片

舊的 TurboWarp 編譯擴充功能修補兩個產生器類別：`ScriptTreeGenerator`（把積木變成中間樹）和 `JSGenerator`（把該樹變成 JavaScript）。Bilup 目前的編譯器結構不同，所以它提供一個相容墊片來模擬舊類別：

```js
const compilerAPI = vm.exports.i_will_not_ask_for_help_when_these_break();
const { JSGenerator, ScriptTreeGenerator } = compilerAPI;
```

呼叫它會把 Bilup 切換到遺留相容模式。傳回的物件在行為上足夠像舊產生器，讓現有擴充功能繼續運作。

那些擴充功能使用的模式是一個「patch」輔助函式，它在保留原方法的同時包裝它：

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

然後它們修補兩個產生器上的 `descendStackedBlock` 和 `descendInput`，以辨識自己的積木 opcode，在樹階段產生中間節點，並在 JavaScript 階段產生原始碼。JavaScript 階段使用從產生器匯出中取出的 `TypedInput` 等輔助工具和型別常數（`TYPE_NUMBER` 等），並寫入 `this.source`。

要讓這樣的擴充功能繼續存活，你不需要學這些細節；你只需要知道 (a) 它依賴這個墊片，(b) 現代等價寫法要小得多。

## 同一個積木的兩種寫法

遺留風格中的一個「square」報告積木需要在每個階段各打一個修補，以符合它的 opcode 並產生 `(${n} * ${n})`。現代等價寫法則就是全部內容：

```js
vm.exports.compiler.register('mathutils', {
  square: {
    type: vm.exports.compiler.types.NUMBER,
    compile: ({ input }) => `(${input.number('NUMBER')} ** 2)`
  }
});
```

如果你在維護一個遺留擴充功能且有條件，把它移植到 `compiler.register` 就能完全去掉對不受支援墊片的依賴。

## 更新的內部存取器

Bilup 還提供了 `vm.exports.these_broke_before_and_will_break_again()`，它傳回*目前*的編譯器內部（真正的 `IRGenerator`、`ScriptTreeGenerator`，`IntermediateInput`/`IntermediateStackBlock` 類別，以及 `StackOpcode` / `InputOpcode` / `InputType` 列舉）。它帶有同樣的「不受支援、會壞」警告。它的存在是為了那些確實需要深入新編譯器的擴充功能；幾乎沒有擴充功能需要，因為 `compiler.register` 涵蓋了正常情況。

## 下一步

跳過遺留路徑，[用受支援的方式建立第一個編譯擴充功能](/building-extensions/compiled/first-extension)。
