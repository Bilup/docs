---
title: 实用工具
sidebar_position: 9
---

`scratch-vm/src/util/` 存放引擎到处使用的小型辅助模块。扩展作者最常需要 `Cast`；其余在你直接
操作 VM 时很方便。`Cast` 作为 `Scratch.Cast` 暴露给扩展（见[扩展 API](/api-reference/extension-api)）。

## Cast

`util/cast.js` 按 Scratch 积木的方式转换值。Scratch 是松散类型的，所以一个期望数字的积木必须
接受 `"5"`、`true` 或 `"apple"` 并表现可预测。始终用 `Cast` 而不是裸的 JavaScript 转换来强制
转换输入，这样你的积木与 Scratch 的规则完全一致。

- `Cast.toNumber(value)`：转成数字，非数字输入和 `NaN` 都当作 `0`。
- `Cast.toBoolean(value)`：按 Scratch 的规则转成布尔值（字符串 `""`、`"0"` 和 `"false"` —— 最后
  一个不区分大小写 —— 都是假）。
- `Cast.toString(value)`：转成字符串。
- `Cast.compare(v1, v2)`：Scratch 的比较。返回负数、`0` 或正数，两边看起来都像数字时按数字比较，
  否则不区分大小写比较。
- `Cast.toListIndex(index, length, acceptAll)`：把 Scratch 列表索引（包括 `"last"`、`"random"`、
  `"all"`）变成真实索引，或变成 `Cast.LIST_INVALID` 和 `Cast.LIST_ALL` 之一。
- `Cast.toRgbColorList(value)` / `Cast.toRgbColorObject(value)`：把颜色（`#rrggbb` 字符串或十进制
  数）解析成 `[r, g, b]` 或 `{r, g, b, a}`。无法解析的十六进制字符串变成黑色。
- `Cast.isInt(value)`：值是否是整数（或整数值的字符串）。
- `Cast.isWhiteSpace(value)`：值是否是 `null`、空或只有空白。

## Color

`util/color.js` 在各种颜色表示之间转换。值是 `{r, g, b}` 对象（0 到 255）、`#rrggbb` 十六进制
字符串、HSV 对象（`{h, s, v}`）或 24 位十进制数。

`Color.decimalToHex`、`Color.decimalToRgb`、`Color.hexToRgb`、`Color.rgbToHex`、
`Color.rgbToDecimal`、`Color.hexToDecimal`、`Color.hsvToRgb`、`Color.rgbToHsv`，以及用来混合
两种颜色的 `Color.mixRgb(rgb0, rgb1, fraction1)`。常量 `Color.RGB_BLACK` 和 `Color.RGB_WHITE`
省去了手写那些对象。

## MathUtil

`util/math-util.js`：

- `MathUtil.degToRad(deg)` / `MathUtil.radToDeg(rad)`。
- `MathUtil.clamp(n, min, max)`：限制在一个范围内。
- `MathUtil.wrapClamp(n, min, max)`：围绕一个范围环绕（像方向一样）。
- `MathUtil.tan(angle)`：以度为单位的正切，在极点返回 `Infinity` 而不是一个巨大的浮点数。
- `MathUtil.scale(i, iMin, iMax, oMin, oMax)`：把一个数字从一个范围重新映射到另一个。
- `MathUtil.reducedSortOrdering(elts)`：渲染器按图层排序时使用的比较器。
- `MathUtil.inclusiveRandIntWithout(lower, upper, excluded)`：一个范围内的随机整数，跳过一个值。

## StringUtil

`util/string-util.js`（`StringUtil`）：

- `StringUtil.unusedName(name, existingNames)`：追加 `2`、`3`、… 直到名字唯一。
- `StringUtil.caseInsensitiveUnusedName(name, existingNames)`：同上，忽略大小写。
- `StringUtil.withoutTrailingDigits(s)`：去掉结尾的数字。
- `StringUtil.splitFirst(text, separator)`：只在第一次出现处分割，分隔符不存在时返回
  `[text, null]`。
- `StringUtil.stringify(obj)`：`JSON.stringify`，但把 `Infinity`、`-Infinity` 和 `NaN` 写成 `0`
  而不是 `null`，这正是保存项目需要的。
- `StringUtil.replaceUnsafeChars(unsafe)`：把 `<`、`>`、`&`、`'` 和 `"` 换成它们的名称，用于
  非面向用户的字符串（那些用 XML 转义）。

## 其他助手

- `util/uid.js`：为积木、变量和目标生成唯一 ID。
- `util/new-block-ids.js`：就地重写一组积木的 ID，保持内部引用一致（粘贴和分享积木时使用）。
- `util/base64-util.js`（`Base64Util`）：用于素材的 `base64ToUint8Array`、`uint8ArrayToBase64`、
  `arrayBufferToBase64`。
- `util/timer.js`（`Timer`）：调度器和积木使用的毫秒计时器，带 `time()`、`start()`、
  `timeElapsed()`，以及跟随运行时时钟的自己的 `setTimeout`。
- `util/clone.js`（`Clone`）：`Clone.simple(original)`，一次 JSON 来回的深拷贝，丢弃 JSON 无法
  表达的任何东西。
- `util/variable-util.js`（`VariableUtil`）：跨目标收集和重写变量引用，全局变量被重命名或合并时
  使用。
- `util/get-monitor-id.js`：为带字段的报告积木构建唯一的监视器 ID。
- `util/xml-escape.js`：为 scratch-blocks XML 转义文本。
- `util/async-limiter.js`（`AsyncLimiter`）：以并发上限运行异步任务；扩展加载器用它，使同一时间
  只有一个非沙箱扩展在注册。
- `util/log.js`：VM 的日志器。

## 另见

- [扩展 API](/api-reference/extension-api)：`Scratch.Cast`
- [VM API](/api-reference/vm-api)
- [积木注册](/api-reference/block-registration)
