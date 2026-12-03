---
title: 自定义 C 积木
sidebar_position: 9
---

# 自定义 C 积木

C 积木是那种包住其他积木的积木：`if`、`if/else`、`repeat`、`forever`。Bilup 允许扩展定义自己的这类积木。

:::warning
自定义 C 积木只在[非沙箱扩展](/building-extensions/unsandboxed)里能用。
:::

## 两种积木类型

- `Scratch.BlockType.LOOP` 用于重复类积木。它只有一个分支，所以 `branchCount` 是隐含的。
- `Scratch.BlockType.CONDITIONAL` 用于 `if`/`else` 风格的积木。把 `branchCount` 设成它控制的分支数。

底部没有连接口的积木（比如 `forever`）用 `isTerminal: true`。

## 驱动分支

控制运行哪个分支、以及是否循环，有两种方式。

**从积木函数返回值：**

- `CONDITIONAL`：返回要运行的分支序号（从 1 开始），或者返回 `0`／假值表示一个都不运行。
- `LOOP`：返回 `true` 表示运行分支并再来一轮，返回假值表示停止。

**或者显式调用 `util.startBranch(branchIndex, isLoop)`：**

- `branchIndex`（number）：要运行的分支，从 1 开始。第一个分支是 `1`。
- `isLoop`（boolean）：如果是 `true`，分支结束后会再次调用积木函数。

## 例子：if / else

```js
class ConditionalExtension {
  getInfo() {
    return {
      id: 'conditionalexample',
      name: 'Conditionals',
      blocks: [
        {
          opcode: 'myIfElse',
          text: ['if [CONDITION] then', 'else'],
          blockType: Scratch.BlockType.CONDITIONAL,
          branchCount: 2,
          arguments: {
            CONDITION: { type: Scratch.ArgumentType.BOOLEAN }
          }
        }
      ]
    };
  }

  myIfElse(args, util) {
    if (args.CONDITION) {
      util.startBranch(1); // the "if" branch
    } else {
      util.startBranch(2); // the "else" branch
    }
  }
}
Scratch.extensions.register(new ConditionalExtension());
```

同一个积木用返回值风格写：

```js
myIfElse(args) {
  return args.CONDITION ? 1 : 2; // 1-based branch index
}
```

注意 `text` 是一个数组。对于多分支积木，每个字符串是其中一个分支上方的标签。

## 例子：循环

```js
class LoopExtension {
  getInfo() {
    return {
      id: 'loopexample',
      name: 'Loops',
      blocks: [
        {
          opcode: 'foreverLoop',
          text: 'run forever',
          blockType: Scratch.BlockType.LOOP,
          isTerminal: true // no connection underneath
        },
        {
          opcode: 'repeatUntil',
          text: 'repeat until [CONDITION]',
          blockType: Scratch.BlockType.LOOP,
          arguments: {
            CONDITION: { type: Scratch.ArgumentType.BOOLEAN }
          }
        }
      ]
    };
  }

  foreverLoop(args, util) {
    util.startBranch(1, true); // run branch 1, then loop
  }

  repeatUntil(args, util) {
    if (!args.CONDITION) {
      util.startBranch(1, true); // condition false: run and loop again
    }
    // condition true: do nothing, loop ends
  }
}
Scratch.extensions.register(new LoopExtension());
```

带次数的 `repeat` 用返回值风格，并用 `util.stackFrame` 保存每轮循环的状态：

```js
repeatTimes(args, util) {
  const times = Math.round(Scratch.Cast.toNumber(args.TIMES));
  if (typeof util.stackFrame.loopCounter === 'undefined') {
    util.stackFrame.loopCounter = times;
  }
  util.stackFrame.loopCounter--;
  return util.stackFrame.loopCounter >= 0; // true = run branch again
}
```

`util.stackFrame` 是绑定在这次积木调用上的临时存储空间。保存循环计数器最该放这里，因为积木结束它就被清掉，也不会和这个积木的其他副本冲突。

## 分支图标

每个 `LOOP` 积木右下角都会带一个小小的重复图标。在积木上设置 `branchIconURI` 可以换成你自己的图片；值是一个 `data:` URL，在 `CONDITIONAL` 积木上也能用。把 `branchIconURI` 设成空值，积木就没有图标了。

## 需要记住的事

1. **分支从 1 开始。** 第一个分支是 `1`，不是 `0`。
2. **循环的输入会重新求值。** 在 `LOOP` 里，每次积木运行都会重新读取输入，所以 `repeat until [x = 5]` 看到的是 `x` 的当前值。
3. **`startBranch` 会让出执行权。** 执行转到分支；分支结束后（如果要循环）你的函数会被再次调用。
4. **`isTerminal` 不是“停止”。** 它只是不允许在下面接积木。如果终端积木放在循环末尾，除非有别的东西停掉线程，循环仍会继续。

## 下一步

下一步是一些[高级积木定制](/building-extensions/advanced-block-customization)技巧。
