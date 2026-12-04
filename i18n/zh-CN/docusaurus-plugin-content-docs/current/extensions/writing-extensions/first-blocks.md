---
title: 扩展文件
sidebar_position: 3
---

# 扩展文件

打开 `extensions/your-name/timekit.js`，写入：

```js
// Name: Time Kit
// ID: timekit
// Description: Reports the current date and time in the formats a project needs.
// By: Your Name <https://scratch.mit.edu/users/yourname>
// License: MPL-2.0

(function (Scratch) {
  'use strict';

  if (!Scratch.extensions.unsandboxed) {
    throw new Error('Time Kit must run unsandboxed');
  }

  class TimeKit {
    getInfo() {
      return {
        id: 'timekit',
        name: 'Time Kit',
        color1: '#2E7D8F',
        blocks: [
          {
            opcode: 'currentTime',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current time'
          }
        ]
      };
    }

    currentTime() {
      return new Date().toLocaleTimeString();
    }
  }

  Scratch.extensions.register(new TimeKit());
})(Scratch);
```

保存文件，刷新编辑器，积木区底部会出现一个 **Time Kit** 分类。把这个积木拖进脚本，比如放进“说”积木里，然后点绿旗。

## 文件头

最前面几行由构建脚本读取，所以格式是固定的：

```js
// Name: Time Kit
// ID: timekit
// Description: Reports the current date and time in the formats a project needs.
// By: Your Name <https://scratch.mit.edu/users/yourname>
// License: MPL-2.0
```

| 字段 | 必需 | 规则 |
| --- | --- | --- |
| `Name` | 是 | 显示在扩展库网站和编辑器扩展库里；尽量和 `getInfo()` 返回的 `name` 一致 |
| `ID` | 是 | 小写，并且和 `getInfo()` 返回的 `id` 完全一致 |
| `Description` | 是 | 显示在扩展库里；以 `.`、`!` 或 `?` 结尾 |
| `By` | 否 | 署名你自己；可以重复 |
| `Original` | 否 | 署名你的作品所基于的那位作者；可以重复 |
| `License` | 是 | 有效的 SPDX 标识符，区分大小写 |

有三个细节很容易写错：

- 只有行注释有效。`/* */` 块注释会被忽略。
- 文件头必须在任何代码之前，而且解析会在第一行不以 `//` 开头的行处停止。空行或下面的 IIFE 都会终止文件头，所以中间不要插入任何东西。
- `By` 和 `Original` 接受 `Name` 或 `Name <link>`，链接必须指向 Scratch 个人主页。其他主机会被校验拒绝。

`MPL-2.0` 是新扩展推荐的许可。完整的可用与不可用许可清单在[提交扩展](/extensions/push-rules#许可)里。

## 包装函数

```js
(function (Scratch) {
  'use strict';
  // ...
})(Scratch);
```

扩展库中的扩展和编辑器、以及其他所有扩展共用一个页面。这个立即执行函数表达式让变量保持私有，两个都声明了 `vm` 或 `helper` 的扩展就不会互相覆盖。Lint 也要求这样：所有声明都必须写在包装函数里面。

`Scratch` 是 Bilup 交给扩展的对象，里面有各种类、枚举，以及在非沙箱扩展里还能拿到的 VM。

## 非沙箱检查

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('Time Kit must run unsandboxed');
}
```

扩展库从受信任的地址提供扩展，所以在那里它们以非沙箱方式运行。如果有人从不受信任的地址加载同一个文件，它就会跑在 [iframe 沙箱](/building-extensions/sandbox)里。与其半残地工作，不如立刻失败：控制台里的报错会直接说明问题。

## getInfo()

```js
getInfo() {
  return {
    id: 'timekit',
    name: 'Time Kit',
    color1: '#2E7D8F',
    blocks: [
      {
        opcode: 'currentTime',
        blockType: Scratch.BlockType.REPORTER,
        text: 'current time'
      }
    ]
  };
}
```

注册之后，Bilup 会调用一次 `getInfo()` 来了解这个扩展包含什么。

| 字段 | 类型 | 说明 |
| :-: | :-: | :-- |
| `id` | string | 在已加载的扩展中唯一。只能包含字母和数字，而且它会成为每个积木内部 opcode 的一部分，所以一旦有项目用了这个扩展，就**绝不能改** |
| `name` | string | 积木区里显示的名字，省略时用 `id` |
| `color1`、`color2`、`color3` | string | 分类的颜色，十六进制值。可选，但自定义颜色能让分类更好认 |
| `blocks` | array | 这个扩展提供的积木 |

每个积木要设置 `opcode`、`blockType`、`text`，后面还会加 `arguments`。`opcode` 就是运行时执行的方法名，所以 `opcode: 'currentTime'` 会调用 `this.currentTime()`。`Scratch.BlockType` 的所有取值和其他积木选项都列在 [Scratch 对象 API](/building-extensions/apis/scratch-api)里。

如果 `timekit` 已经被另一个已加载的扩展占用，换一个更长的 ID，比如 `yournametimekit`，并且两处都改：文件头和 `getInfo()` 必须始终一致。

## 积木函数

```js
currentTime() {
  return new Date().toLocaleTimeString();
}
```

报告积木返回字符串或数字，布尔积木返回 `true` 或 `false`，命令积木不返回值。不要返回 `null`、`undefined`、数组或对象：它们不是合法的积木值，会让脚本出现奇怪的行为。

## 注册

```js
Scratch.extensions.register(new TimeKit());
```

没有这一行，积木区里什么都不会出现。每个扩展对象调用一次，并且要写在包装函数里面。如果扩展在这一行之前抛错，控制台会报错，分类永远不会加载。

## 常见问题

| 现象 | 常见原因 |
| --- | --- |
| 没有分类，控制台报语法错误 | 文件里打错了字；控制台会指出行号 |
| 没有分类，也没有报错 | 没有调用 `register()`，或者它写在包装函数外面 |
| 项目里的积木消失了 | `id` 被改过，或者两个扩展用了同一个 `id` |
| 源码看起来还是旧的 | URL 没有指向你改的文件，或者服务器没有运行 |
| 控制台里出现 404 | URL 里的路径和磁盘上的路径不一致 |

## 下一步

积木能用了，但它还没有输入。接下来[添加参数和菜单](/extensions/writing-extensions/inputs-and-menus)。
