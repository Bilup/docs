---
title: 处理输入
sidebar_position: 3
---

# 处理输入

大多数积木都会接受一个或多个值作为输入（也叫参数）。下面这个积木判断两个值是否*严格*相等，所以和 Scratch 的 `=` 积木不同，它把 `"a"` 和 `"A"` 当成不同的值（[下载](/example-extensions/strict-equality.js)）：

```js
class StrictEqualityExtension {
  getInfo() {
    return {
      id: 'strictequalityexample',
      name: 'Strict Equality',
      blocks: [
        {
          opcode: 'strictlyEquals',
          blockType: Scratch.BlockType.BOOLEAN,
          text: '[ONE] strictly equals [TWO]',
          arguments: {
            ONE: {
              type: Scratch.ArgumentType.STRING
            },
            TWO: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: 'Second value'
            }
          }
        }
      ]
    };
  }

  strictlyEquals(args) {
    return args.ONE === args.TWO;
  }
}
Scratch.extensions.register(new StrictEqualityExtension());
```

## 声明参数

给积木加一个 `arguments` 对象。每个键就是一个参数。键名用什么格式都行（全大写是常见的约定）。每个参数通常会设置：

| 字段 | 类型 | 说明 |
|:-:|:-:|:--|
| `type` | `Scratch.ArgumentType.*` | 输入的形状，以及默认的文本框接受什么。这只是给编辑器的提示；你的代码实际收到的值仍然可以是任何类型。 |
| `defaultValue` | string | 可选。积木区里预填的值。不要给布尔输入设置它。 |
| `menu` | string | 把输入变成下拉菜单。下文讲。 |

参数类型：

| 值 | 接受 | 例子 |
|:-:|:--|:--|
| `Scratch.ArgumentType.STRING` | 任意文本 | apple、123、true |
| `Scratch.ArgumentType.NUMBER` | 一个数字 | 123 |
| `Scratch.ArgumentType.BOOLEAN` | 一个布尔输入槽；不接受拖入非布尔值 | true |
| `Scratch.ArgumentType.COLOR` | 一个十六进制颜色 | #ff4c4c |
| `Scratch.ArgumentType.ANGLE` | 方向转盘（0 = 上，90 = 右，顺时针递增） | 90 |
| `Scratch.ArgumentType.MATRIX` | 一个 5x5 的开关网格 | 1110101010... |
| `Scratch.ArgumentType.NOTE` | 钢琴音符选择器 | 60 |
| `Scratch.ArgumentType.COSTUME` | 当前角色里的造型名称 | costume1 |
| `Scratch.ArgumentType.SOUND` | 当前角色里的声音名称 | recording1 |
| `Scratch.ArgumentType.IMAGE` | 一个内嵌图片，不是输入（见[杂项 API](/building-extensions/assorted-apis)） | 不适用 |

## 把参数放进积木

Bilup 猜不出每个输入在标签里该放在哪，所以你要在 `text` 里用 `[ARGUMENT_NAME]` 标出来。每个参数必须在 `text` 里正好出现一次。顺序无所谓。

积木运行时，你的函数收到的第一个参数是一个对象，每个参数对应一个属性。约定俗成的做法是叫它 `args`，或者直接解构：

```js
// Using args.X
goto(args) {
  console.log(args.X, args.Y);
}

// Or destructuring
goto({X, Y}) {
  console.log(X, Y);
}
```

一个参数的值可能是字符串、数字或布尔值，**不管声明的是什么 `type`**。类型只是给编辑器的建议，从来不是保证。你的代码必须自己转换值，比如用 [`Scratch.Cast`](/building-extensions/assorted-apis#scratchcast)。

## 静态菜单

要给输入一个固定选项的下拉菜单，把它的 `type` 设成 `Scratch.ArgumentType.STRING`，加上 `menu` 指定菜单名，再在 `menus` 对象里定义这个菜单（[下载](/example-extensions/strings-1.js)）：

```js
class Strings1 {
  getInfo() {
    return {
      id: 'strings1example',
      name: 'Encoding',
      blocks: [
        {
          opcode: 'convert',
          blockType: Scratch.BlockType.REPORTER,
          text: 'convert [TEXT] to [FORMAT]',
          arguments: {
            TEXT: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: 'Apple'
            },
            FORMAT: {
              type: Scratch.ArgumentType.STRING,
              menu: 'FORMAT_MENU'
            }
          }
        }
      ],
      menus: {
        FORMAT_MENU: {
          acceptReporters: true,
          items: ['uppercase', 'lowercase']
        }
      }
    };
  }

  convert(args) {
    // TEXT could be a number or boolean, so convert to a string
    // before calling string methods on it.
    if (args.FORMAT === 'uppercase') {
      return args.TEXT.toString().toUpperCase();
    } else {
      return args.TEXT.toString().toLowerCase();
    }
  }
}
Scratch.extensions.register(new Strings1());
```

每个菜单是一个对象，包含：

| 字段 | 类型 | 说明 |
|:-:|:-:|:--|
| `items` | array | 字符串，或者 `{text, value}` 对象（见下文）。不能为空。 |
| `acceptReporters` | boolean | 积木能不能拖进菜单里。几乎总是设成 `true`。 |

这里有个重要的区别。`acceptReporters: true` 的菜单是一个**输入**：用户可以往里拖任何报告积木。`acceptReporters: false` 的菜单是一个**字段**：它只能是那几个固定字符串之一。你几乎总是想要输入。唯一的常见例外是[事件帽子积木](/building-extensions/hats)，它们只支持字段菜单。

:::warning
把菜单在字段和输入之间切换（改 `acceptReporters`）是破坏向后兼容的改动，会损坏已有的项目。一开始就定好。见[保持兼容性](/building-extensions/compatibility)。
:::

直接把菜单设成数组（而不是对象）会隐含地把它变成字段。别这么做；始终用带 `acceptReporters: true` 的对象形式。

## 动态菜单

如果选项取决于项目，把 `items` 设成**一个方法的名字**而不是数组。每次下拉菜单打开时 Bilup 都会调用这个方法：

```js
class SpriteMenu {
  getInfo() {
    return {
      id: 'dynamicmenu',
      name: 'Dynamic Menu',
      blocks: [
        {
          opcode: 'goTo',
          blockType: Scratch.BlockType.COMMAND,
          text: 'go to [SPRITE]',
          arguments: {
            SPRITE: { type: Scratch.ArgumentType.STRING, menu: 'SPRITES' }
          }
        }
      ],
      menus: {
        SPRITES: {
          acceptReporters: true,
          items: 'getSpriteNames'
        }
      }
    };
  }

  getSpriteNames() {
    return Scratch.vm.runtime.targets
      .filter(target => !target.isStage)
      .map(target => target.getName());
  }
}
Scratch.extensions.register(new SpriteMenu());
```

这个方法会收到正在编辑的角色的 ID，并返回一个字符串数组，或者 `{text, value}` 对象数组。它必须至少返回一项；返回空数组是错误。`Scratch.vm` 只有非沙箱扩展能用，所以沙箱扩展得靠别的东西来生成列表，比如之前收到的参数。

## 分开显示文本和值

有时下拉菜单里显示的标签应该和代码收到的值不一样。这类条目可以用 `{text, value}` 对象（[下载](/example-extensions/strings-2.js)）：

```js
menus: {
  FORMAT_MENU: {
    acceptReporters: true,
    items: [
      { text: 'UPPERCASE', value: 'up' },
      { text: 'lowercase', value: 'low' }
    ]
  }
}
```

下拉菜单显示 "UPPERCASE"，但积木收到的是 `"up"`。

## 练习

1. 加一个积木，把两个参数拼成一个字符串，像 Scratch 的 `join` 积木那样。两个都要转成字符串，好让 `join ((1 + 2)) ((3 + 4))` 得到 `"37"` 而不是 `10`。
2. 加一个布尔积木，带一个数字输入和 "odd"、"even" 的菜单，按菜单说的判断这个数字是奇数还是偶数。

## 下一步

到目前为止，积木几乎都是立刻完成的。那么，[如果积木需要等某个东西](/building-extensions/async)，比如一个网络请求呢？
