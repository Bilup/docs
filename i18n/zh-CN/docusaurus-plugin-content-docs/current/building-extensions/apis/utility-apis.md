---
title: Utility APIs
sidebar_position: 2
---

# Utility APIs

`Scratch.Cast` 实现了 Scratch 的类型转换规则。使用它可以让你的积木与内置积木行为一致，而不是遵从 JavaScript 的默认行为。沙箱和非沙箱扩展都能使用它。

因为积木参数不管声明的 `type` 是什么都可能是任意类型（见[处理输入](/building-extensions/inputs)），所以在使用值之前先转换它。

## 数值转换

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

## 字符串转换

`Cast.toString(value)` 就是 `String(value)`，只是带着 Scratch 的预期。

```js
Cast.toString(42);     // '42'
Cast.toString(true);   // 'true'
Cast.toString(null);   // 'null'
```

不要依赖它以任何 Scratch 特有的方式格式化数组或对象；它用的是 JavaScript 默认的 `String()`。

## 布尔转换

Scratch 的布尔规则与 JavaScript 不同：字符串 `''`、`'0'` 和 `'false'` 都是 false。

```js
Cast.toBoolean(true);       // true
Cast.toBoolean('');         // false
Cast.toBoolean('0');        // false
Cast.toBoolean('false');    // false
Cast.toBoolean('anything'); // true
Cast.toBoolean(0);          // false
Cast.toBoolean(1);          // true
```

## 比较

`Cast.compare(a, b)` 返回负数、零或正数。当两边看起来都像数字时按数值比较，否则按字符串忽略大小写比较。

```js
Cast.compare('10', '9');        // > 0  (numeric: 10 > 9)
Cast.compare('apple', 'banana'); // < 0  (string)
Cast.compare('5', '5');          // 0
```

始终用 `< 0`、`> 0` 或 `=== 0` 来测试。永远不要用 `=== 1` 或 `=== -1`；大小没有保证。

## 类型检查

```js
Cast.isInt(42);     // true
Cast.isInt('42');   // true (coerced)
Cast.isInt(3.14);   // false
Cast.isWhiteSpace(' '); // true
```

## 颜色

```js
Cast.toRgbColorList('#ff0000');   // [255, 0, 0]
Cast.toRgbColorObject('#00ff00'); // {r: 0, g: 255, b: 0}
```

## 列表索引

`Cast.toListIndex(index, length, acceptAll)` 把 Scratch 列表索引（从 1 开始，支持 `"last"`、`"random"` 和 `"all"`）转换为可用的索引，超出范围时返回 `Cast.LIST_INVALID`。

```js
const i = Cast.toListIndex(args.INDEX, list.value.length, false);
if (i !== Cast.LIST_INVALID) {
  return list.value[i - 1];
}
```

## 另见

- [Scratch 对象 API](/building-extensions/apis/scratch-api)
- [杂项 API](/building-extensions/assorted-apis)，其中有 `Scratch.Cast` 的教程示例
