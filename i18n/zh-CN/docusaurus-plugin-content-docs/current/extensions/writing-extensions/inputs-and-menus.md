---
title: 参数与菜单
sidebar_position: 4
---

# 参数与菜单

时间工具现在只有一个积木，也没有输入。把文件换成下面这一版，它有三个积木，其中两个带下拉菜单：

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

  const pad = (value) => String(value).padStart(2, '0');

  class TimeKit {
    getInfo() {
      return {
        id: 'timekit',
        name: 'Time Kit',
        color1: '#2E7D8F',
        color2: '#256573',
        color3: '#1D4C57',
        blocks: [
          {
            opcode: 'currentUnit',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current [UNIT]',
            arguments: {
              UNIT: {
                type: Scratch.ArgumentType.STRING,
                menu: 'UNIT_MENU',
                defaultValue: 'hour'
              }
            }
          },
          {
            opcode: 'currentTime',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current time as [FORMAT]',
            arguments: {
              FORMAT: {
                type: Scratch.ArgumentType.STRING,
                menu: 'FORMAT_MENU',
                defaultValue: '24'
              }
            }
          },
          {
            opcode: 'isPeriod',
            blockType: Scratch.BlockType.BOOLEAN,
            text: 'is it [PERIOD]?',
            arguments: {
              PERIOD: {
                type: Scratch.ArgumentType.STRING,
                menu: 'PERIOD_MENU',
                defaultValue: 'morning'
              }
            }
          }
        ],
        menus: {
          UNIT_MENU: {
            acceptReporters: true,
            items: ['year', 'month', 'day', 'hour', 'minute', 'second']
          },
          FORMAT_MENU: {
            acceptReporters: true,
            items: [
              { text: '24-hour', value: '24' },
              { text: '12-hour', value: '12' }
            ]
          },
          PERIOD_MENU: {
            acceptReporters: true,
            items: ['morning', 'afternoon', 'evening', 'night']
          }
        }
      };
    }

    currentUnit(args) {
      const now = new Date();
      switch (Scratch.Cast.toString(args.UNIT)) {
        case 'year':
          return now.getFullYear();
        case 'month':
          return now.getMonth() + 1;
        case 'day':
          return now.getDate();
        case 'hour':
          return now.getHours();
        case 'minute':
          return now.getMinutes();
        case 'second':
          return now.getSeconds();
        default:
          return 0;
      }
    }

    currentTime(args) {
      const now = new Date();
      const minutes = pad(now.getMinutes());
      const seconds = pad(now.getSeconds());
      if (Scratch.Cast.toString(args.FORMAT) === '12') {
        const hours = now.getHours();
        const suffix = hours < 12 ? 'AM' : 'PM';
        const hour12 = hours % 12 === 0 ? 12 : hours % 12;
        return `${hour12}:${minutes}:${seconds} ${suffix}`;
      }
      return `${pad(now.getHours())}:${minutes}:${seconds}`;
    }

    isPeriod(args) {
      const hour = new Date().getHours();
      switch (Scratch.Cast.toString(args.PERIOD)) {
        case 'morning':
          return hour >= 5 && hour < 12;
        case 'afternoon':
          return hour >= 12 && hour < 18;
        case 'evening':
          return hour >= 18 && hour < 22;
        case 'night':
          return hour >= 22 || hour < 5;
        default:
          return false;
      }
    }
  }

  Scratch.extensions.register(new TimeKit());
})(Scratch);
```

刷新编辑器。分类里现在有三个积木，两个下拉菜单点一下就会展开。

## 声明参数

每个积木加一个 `arguments` 对象。每个键就是一个参数，`text` 里对应的那部分决定它出现的位置：

```js
text: 'current [UNIT]',
arguments: {
  UNIT: { type: Scratch.ArgumentType.STRING, menu: 'UNIT_MENU', defaultValue: 'hour' }
}
```

- `type` 是给编辑器的提示。`Scratch.ArgumentType.STRING` 接受任意文本，`NUMBER` 用来表示数字，依此类推。它从来不是对代码实际收到什么的保证。
- `defaultValue` 是从积木区拖出的新积木一开始填的值。
- `menu` 把输入变成下拉菜单，菜单本身定义在 `menus` 对象里。

每个参数必须在 `text` 里正好出现一次。标签里的顺序和对象里的顺序不必一致。

积木运行时，你的方法会收到一个对象，每个参数对应一个属性，按惯例叫 `args`。键名会存进项目文件，所以现在就定好：以后重命名 `UNIT` 会破坏已有项目。见[保持兼容性](/building-extensions/compatibility)。

## 菜单

菜单是一个对象，包含选项和一个很重要的开关：

```js
FORMAT_MENU: {
  acceptReporters: true,
  items: [
    { text: '24-hour', value: '24' },
    { text: '12-hour', value: '12' }
  ]
}
```

- `acceptReporters: true` 让下拉菜单成为一个输入：报告积木可以被拖进去，项目因此可以自己算出格式，而不是只能选固定项。
- `items` 可以是字符串列表，也可以是 `{text, value}` 对象列表——当菜单里显示的文字和代码收到的值不一样时需要后者。这里显示的文字易读，而值保持简短稳定。
- `items` 的顺序就是下拉菜单里的顺序。

`acceptReporters: false` 的菜单是一个字段：只能选列表里的那几个字符串。字段是例外而非常态；[事件帽子积木](/building-extensions/hats)是使用它的常见理由。

## 读取值

菜单的值可能是字符串、数字或布尔值，因为有人可能往输入里拖了报告积木。比较时统一走 `Scratch.Cast.toString()`，这样两种情况行为一致：

```js
switch (Scratch.Cast.toString(args.UNIT)) {
  case 'hour':
    return now.getHours();
  // ...
}
```

普通输入也是一样：做运算或字符串处理之前先转换。`Scratch.Cast.toNumber()`、`Scratch.Cast.toString()` 和 `Scratch.Cast.toBoolean()` 都列在[杂项 API](/building-extensions/assorted-apis)里。

## 试一试

- 往每个下拉菜单里拖一个 `join` 报告积木。积木照样能用；只有当拖进去的报告积木返回了无法识别的值时，才会退回到 `0` 或 `false`。
- 把 `is it [night]?` 放进 `if ... then`，临时改一下小时范围，检查边界附近的结果。
- 重新打开保存过的项目，确认三个积木和它们的选项都还在。

## 下一步

积木只能在英文下工作。接下来[让它们可以翻译](/extensions/writing-extensions/translations)。
