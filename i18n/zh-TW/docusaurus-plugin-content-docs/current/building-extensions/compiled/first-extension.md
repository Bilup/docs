---
title: 你的第一個編譯擴充功能
sidebar_position: 4
---

# 你的第一個編譯擴充功能

我們來建立一個小巧的「Math Utils」擴充功能，用兩個編譯報告積木 `square` 和 `power`，基於受支援的 [`compiler.register` API](/building-extensions/compiled/structure)。

## 樣板程式碼

編譯擴充功能必須以非沙箱方式執行，所以先做檢查，並取出你需要的部分：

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

## 註冊編譯實作

每個條目是 `type` 加上一個傳回 JavaScript 原始碼的 `compile` 函式。兩個報告積木都產生數字，所以它們的型別是 `T.NUMBER`：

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

`input.number('NUMBER')` 會展開為一個 JavaScript 表示式，它會求值 `NUMBER` 輸入並轉換成數字。`square` 外面的括號很重要：`NUMBER` 可能展開成類似 `a + b` 的東西，而 `a + b ** 2` 會先算 `**` 再算 `+`。

## 註冊帶回退的積木

現在是普通擴充功能。`opcode` 必須與你註冊的鍵一致，並且每個積木都有一個普通方法，在未編譯執行時產生相同的結果：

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

這就是完整的擴充功能。

## 測試它

1. 在編輯器裡以非沙箱方式載入它（從 `http://localhost:8000/` 載入，或使用「run without sandbox」選項；見[非沙箱擴充功能](/building-extensions/unsandboxed)）。
2. 使用 `square of (5)`，確認它回報 `25`。
3. 餵給它不同型別的輸入：字面量、變數，以及像 `square of ((3 + 2))` 這樣的巢狀報告積木。它們都應該正常運作，因為 `input.number` 會編譯輸入所產生的任何表示式。
4. 檢查回退：把 `square of` 報告積木放到舞臺上作為監視器（點擊它的勾選框），確認值為 `25`。監視器走的是同一個編譯器，所以這只證明編譯路徑可用。要實際執行 `square(args)`，開啟編輯器設定，啟用 **Disable Compiler**，然後再次執行積木。兩個結果必須一致；之後把編譯器重新開啟。

讓回退版本和編譯版本保持同步。如果它們可能不一致，專案的行為就會隨編譯器是否開啟而不同，那是一個很難查的 bug。

## 下一步

[進階編譯技巧](/building-extensions/compiled/advanced)：命令積木、可變參數輸入、原始輸入，以及存取執行環境狀態。
