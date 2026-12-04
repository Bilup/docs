---
title: 進階編譯技巧
sidebar_position: 5
---

# 進階編譯技巧

本頁講 [`compiler.register` API](/building-extensions/compiled/structure) 中超出普通報告積木的部分：命令積木、欄位、可變參數輸入、原始輸入，以及存取執行環境狀態。這裡的一切都對照 Bilup 自己內建運算子的編譯方式驗證過。

牢記這個思維模型：`compile` **只在編譯時執行一次**，並傳回**一段 JavaScript 字串**。它自己不能做執行環境的工作；它決定產生的程式碼會做哪些執行環境工作。任何必須對執行中的專案做出反應的東西，都必須放在你傳回的字串裡。

## 命令積木

給描述元設定 `type: COMMAND`。你傳回的字串會被當作語句使用（編譯器會補上 `;`），所以傳回一個帶副作用的表示式：

```js
compiler.register('myext', {
  logmessage: {
    type: T.COMMAND,
    compile: ({ input }) => `console.log(${input.string('MESSAGE')})`
  }
});
```

要執行多條語句，把它們包進一個立即呼叫的函式：

```js
compile: ({ input, target }) =>
  `(() => { const n = ${input.number('N')}; ${target}.setXY(n, n); })()`
```

## 存取執行環境、目標和舞臺

上下文提供的是在產生作用域中指向引擎物件的變數名稱。把它們插值進你的原始碼：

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

`runtime` 是執行環境，`target` 是執行該積木的目標，`stage` 是舞臺。例如，內建的舞臺寬度積木會編譯成一個傳回 `runtime.stageWidth` 的模板。

## 欄位

`field(name)` 傳回已經 JSON 編碼過的欄位值，所以可以安全地作為字串字面量拼接：

```js
compile: ({ field }) => `someTable[${field('CHOICE')}]`
// if the CHOICE field is "red", this becomes: someTable["red"]
```

## 輸入轉換

選擇與你的 JavaScript 期望相符的轉換。選對了可以避免輸出中多餘的轉換。

| 輔助函式 | 產生 |
|:--|:--|
| `input('A')` | 輸入，轉換為 "any"。 |
| `input.number('A')` | 轉換為數字。 |
| `input.numberOrNaN('A')` | 轉換為可能為 `NaN` 的數字。 |
| `input.string('A')` | 轉換為字串。 |
| `input.boolean('A')` | 轉換為布林。 |
| `input.raw('A')` | 不做轉換。對於運算子下拉選單，這就是裸的運算子文字。 |

`input.raw` 就是讓把運算子作為欄位接收的積木建構表示式的方式。內建的比較積木正是這麼做的：

```js
compare: {
  type: T.BOOLEAN,
  compile: ({ input: i }) => `(${i.number('A')} ${i.raw('C')} ${i.number('B')})`
}
// with C = "<", this becomes: (a < b)
```

只在你能控制的值或固定選單上使用 `raw`。把任意使用者字串作為原始原始碼拼接會有注入風險。

## 可變參數輸入

接受可變數量輸入的積木（比如對多個值求 `min`/`max`）從 `mutation` 讀取數量。Bilup 就是這樣編譯自己的可變參數 `operator_min` 和 `operator_max` 的，只是改了識別字：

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

這裡的輸入命名為 `NUM1`、`NUM2` 等等，與內建運算子積木一致；你自己的積木宣告什麼名字就用什麼名字。上限很重要：專案可能帶著一個被破壞或手動改成一百萬的 `itemcount`，如果沒有 `Math.min(..., 20)`，你就會產生一個帶一百萬參數的呼叫。

## 選擇結果型別

`type` 是積木產生的值，編譯器用它來跳過消費你輸出的積木中的轉換。要誠實：

- 只有當結果總是真實數字時才用 `NUMBER`。如果它可能是 `NaN`（比如一次可能失敗的解析），就用 `NUMBER_OR_NAN`，否則編譯器可能假定它是有效數字，並跳過呼叫方需要的 `NaN` 防護。
- 當你無法承諾型別時用 `ANY`，例如 `JSON.parse` 的結果。

```js
jsonparse: { type: T.ANY, compile: ({ input: i }) => `JSON.parse(${i.string('A')})` }
```

## 優先順序與括號

輸入會展開成完整表示式，而不只是字面量，所以對任何運算子優先順序可能改變含義的地方都加括號。最好同時包住輸入和整個結果：

```js
// risky: input might be `a + b`
compile: ({ input: i }) => `${i.number('X')} ** 2`
// safe
compile: ({ input: i }) => `((${i.number('X')}) ** 2)`
```

## 保持回退同步

每個編譯積木仍然需要它的直譯器方法（見[你的第一個編譯擴充功能](/building-extensions/compiled/first-extension)）。只要不使用編譯器它就會執行，所以它必須計算出相同的結果。當你改變編譯邏輯時，也要改變回退。

## 不要做的事

編譯器是刻意做窄的，這正是要點。它沒有受支援的 API 來做多趟編譯、把共用輔助函式提升進輸出、掛鉤編譯器的生命週期，或在編譯時持有跨積木的狀態。如果你發現自己想要這些，那這個積木大概太大了，不值得編譯；改成寫成普通的[非沙箱積木](/building-extensions/unsandboxed)。

## 另見

- [編譯擴充功能概覽](/building-extensions/compiled/overview)
- [遺留的修補方式](/building-extensions/compiled/patching)
