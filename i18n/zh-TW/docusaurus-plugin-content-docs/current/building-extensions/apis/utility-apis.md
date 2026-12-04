---
title: Utility APIs
sidebar_position: 2
---

# Utility APIs

`Scratch.Cast` 實作了 Scratch 的型別轉換規則。使用它可以讓你的積木與內建積木行為一致，而不是遵從 JavaScript 的預設行為。沙箱和非沙箱擴充功能都能使用它。

因為積木參數不管宣告的 `type` 是什麼都可能是任意型別（見[處理輸入](/building-extensions/inputs)），所以在使用值之前先轉換它。

## 數值轉換

```js
const Cast = Scratch.Cast;

Cast.toNumber('42');      // 42
Cast.toNumber('3.14');    // 3.14
Cast.toNumber('123abc');  // 0
Cast.toNumber('abc');     // 0
Cast.toNumber('');        // 0
Cast.toNumber(true);      // 1
Cast.toNumber(false);     // 0
Cast.toNumber(null);      // 0
Cast.toNumber(NaN);       // 0  (Scratch maps NaN to 0)
```

## 字串轉換

`Cast.toString(value)` 就是 `String(value)`，只是帶著 Scratch 的預期。

```js
Cast.toString(42);     // '42'
Cast.toString(true);   // 'true'
Cast.toString(null);   // 'null'
```

不要依賴它以任何 Scratch 特有的方式格式化陣列或物件；它用的是 JavaScript 預設的 `String()`。

## 布林轉換

Scratch 的布林規則與 JavaScript 不同：字串 `''`、`'0'` 和 `'false'` 都是 false。

```js
Cast.toBoolean(true);       // true
Cast.toBoolean('');         // false
Cast.toBoolean('0');        // false
Cast.toBoolean('false');    // false
Cast.toBoolean('anything'); // true
Cast.toBoolean(0);          // false
Cast.toBoolean(1);          // true
```

## 比較

`Cast.compare(a, b)` 傳回負數、零或正數。當兩邊看起來都像數字時按數值比較，否則按字串忽略大小寫比較。

```js
Cast.compare('10', '9');        // > 0  (numeric: 10 > 9)
Cast.compare('apple', 'banana'); // < 0  (string)
Cast.compare('5', '5');          // 0
```

始終用 `< 0`、`> 0` 或 `=== 0` 來測試。永遠不要用 `=== 1` 或 `=== -1`；大小沒有保證。

## 型別檢查

```js
Cast.isInt(42);     // true
Cast.isInt('42');   // true (coerced)
Cast.isInt(3.14);   // false
Cast.isWhiteSpace(' '); // true
```

## 顏色

```js
Cast.toRgbColorList('#ff0000');   // [255, 0, 0]
Cast.toRgbColorObject('#00ff00'); // {r: 0, g: 255, b: 0}
```

## 清單索引

`Cast.toListIndex(index, length, acceptAll)` 把 Scratch 清單索引（從 1 開始，支援 `"last"`、`"random"` 和 `"all"`）轉換為可用的索引，超出範圍時傳回 `Cast.LIST_INVALID`。

```js
const i = Cast.toListIndex(args.INDEX, list.value.length, false);
if (i !== Cast.LIST_INVALID) {
  return list.value[i - 1];
}
```

## 另見

- [Scratch 物件 API](/building-extensions/apis/scratch-api)
- [雜項 API](/building-extensions/assorted-apis)，其中有 `Scratch.Cast` 的教學範例
