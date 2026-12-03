---
title: 擴充功能結構
sidebar_position: 2
---

# 擴充功能結構

編譯擴充功能就是一個普通擴充功能加上一次 `Scratch.vm.exports.compiler.register` 呼叫。本頁講這次呼叫的形態。[下一頁](/building-extensions/compiled/first-extension)會建立一個完整範例。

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

這裡發生了兩次獨立的註冊。`compiler.register` 教會編譯器；`Scratch.extensions.register` 把積木加入積木區並提供直譯器回退。積木的 `opcode`（`square`）和擴充功能 `id`（`mathutils`）把它們串起來：在內部，編譯器條目的鍵是 `mathutils_square`，正好就是該積木的完整 opcode。

## compiler.register(extensionId, blocks)

- `extensionId`：你的擴充功能 `id`，與你在 `getInfo` 中傳入的字串相同。
- `blocks`：一個物件，把每個積木的 `opcode` 對應到描述元。

每個描述元包含：

| 欄位 | 說明 |
|:--|:--|
| `type` | `compiler.types` 之一。它是積木產生的值的型別（堆疊積木則是 `COMMAND`）。 |
| `compile` | 一個為該積木傳回**JavaScript 原始碼字串**的函式。 |

`compiler.types`：

| 型別 | 用於 |
|:--|:--|
| `NUMBER` | 總是產生數字的報告積木。 |
| `NUMBER_OR_NAN` | 產生可能為 `NaN` 的數字的報告積木。 |
| `STRING` | 產生字串的報告積木。 |
| `BOOLEAN` | 布林報告積木。 |
| `ANY` | 型別事先未知的報告積木。 |
| `COMMAND` | 執行一個動作且不傳回任何值的堆疊積木。 |

選擇具體的型別能幫助編譯器跳過下游多餘的轉換，所以優先選你的積木真正能保證的最窄型別。

## 編譯上下文

`compile` 接收一個物件：

```js
compile: ({ input, field, mutation, runtime, target, stage }) => `...`
```

| 屬性 | 提供什麼 |
|:--|:--|
| `input(name)` | 輸入 `name` 的 JavaScript 原始碼，轉換為 "any"。 |
| `input.number(name)` | 轉換為數字的輸入原始碼。 |
| `input.string(name)` | 轉換為字串的輸入原始碼。 |
| `input.boolean(name)` | 轉換為布林的輸入原始碼。 |
| `input.numberOrNaN(name)` | 轉換為可能為 `NaN` 的數字的輸入原始碼。 |
| `input.raw(name)` | 不做轉換的輸入原始碼。對於字面量，這就是裸值。 |
| `field(name)` | 欄位 `name` 的值，已經過 JSON 編碼（可以安全地作為字串字面量放進原始碼）。 |
| `mutation` | 積木的 mutation 物件（用於可變參數積木）。 |
| `runtime`、`target`、`stage` | 字串形式的變數名稱，在產生的程式碼中分別指向執行環境、目前目標和舞臺。用它們存取引擎狀態。 |

關鍵的思維模型：`compile` 在編譯時執行並傳回**文字**。`input.*` 輔助函式傳回文字（一個 JavaScript 表示式），你透過字串插值拼出更大的表示式。你傳回的內容會被拼接進編譯後的腳本，在執行時執行。

## 真實的內建範例

Bilup 自己的工具運算子就是這樣註冊的，程式碼在 `scratch-vm/src/compiler/mists-utils.js`。其中幾個 `compile` 函式原樣如下：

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

那裡的 `c` 就是 `const c = (type, compile) => Object.freeze({type, compile});`。你自己呼叫 `compiler.register` 時，直接傳入相同的 `{type, compile}` 形狀。

`compile` 必須傳回字串。當運算子優先順序可能咬你時，用括號包住表示式：輸入可能展開成類似 `a + b` 的東西，而 `${i.number('A')} ** 2` 如果輸入外面沒有括號，就會解析錯誤。

## 回退函式

積木仍然需要類別裡的普通方法（上面的 `square(args)`）。只要沒有使用編譯器它就會執行：編輯器設定裡開啟 **Disable Compiler** 時，在沒有 Bilup 編譯器的執行環境裡，以及編譯器不得不回退到直譯器的任何程式碼路徑中。讓回退行為與編譯版本完全一致，這樣結果永遠不會不同。

## 下一步

從頭到尾[建立第一個編譯擴充功能](/building-extensions/compiled/first-extension)。
