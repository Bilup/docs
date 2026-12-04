---
title: 自訂 C 積木
sidebar_position: 9
---

# 自訂 C 積木

C 積木是那種包住其他積木的積木：`if`、`if/else`、`repeat`、`forever`。Bilup 允許擴充功能定義自己的這類積木。

:::warning
自訂 C 積木只在[非沙箱擴充功能](/building-extensions/unsandboxed)裡能用。
:::

## 兩種積木型別

- `Scratch.BlockType.LOOP` 用於重複類積木。它只有一個分支，所以 `branchCount` 是隱含的。
- `Scratch.BlockType.CONDITIONAL` 用於 `if`/`else` 風格的積木。把 `branchCount` 設成它控制的分支數。

底部沒有連接埠的積木（比如 `forever`）用 `isTerminal: true`。

## 驅動分支

控制執行哪個分支、以及是否迴圈，有兩種方式。

**從積木函式回傳值：**

- `CONDITIONAL`：回傳要執行的分支序號（從 1 開始），或者回傳 `0`／假值表示一個都不執行。
- `LOOP`：回傳 `true` 表示執行分支並再來一輪，回傳假值表示停止。

**或者明確呼叫 `util.startBranch(branchIndex, isLoop)`：**

- `branchIndex`（number）：要執行的分支，從 1 開始。第一個分支是 `1`。
- `isLoop`（boolean）：如果是 `true`，分支結束後會再次呼叫積木函式。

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

同一個積木用回傳值風格寫：

```js
myIfElse(args) {
  return args.CONDITION ? 1 : 2; // 1-based branch index
}
```

注意 `text` 是一個陣列。對於多分支積木，每個字串是其中一個分支上方的標籤。

## 例子：迴圈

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

帶次數的 `repeat` 用回傳值風格，並用 `util.stackFrame` 保存每輪迴圈的狀態：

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

`util.stackFrame` 是綁在這一次積木呼叫上的暫存空間。保存迴圈計數器最該放這裡，因為積木結束它就被清掉，也不會和這個積木的其他副本衝突。

## 分支圖示

每個 `LOOP` 積木右下角都會帶一個小小的重複圖示。在積木上設定 `branchIconURI` 可以換成你自己的圖片；值是一個 `data:` URL，在 `CONDITIONAL` 積木上也能用。把 `branchIconURI` 設成空值，積木就沒有圖示了。

## 需要記住的事

1. **分支從 1 開始。** 第一個分支是 `1`，不是 `0`。
2. **迴圈的輸入會重新求值。** 在 `LOOP` 裡，每次積木執行都會重新讀取輸入，所以 `repeat until [x = 5]` 看到的是 `x` 的目前值。
3. **`startBranch` 會讓出執行權。** 執行轉到分支；分支結束後（如果要迴圈）你的函式會被再次呼叫。
4. **`isTerminal` 不是「停止」。** 它只是不允許在下面接積木。如果終端積木放在迴圈末端，除非有別的東西停掉執行緒，迴圈仍會繼續。

## 下一步

下一步是一些[進階積木自訂](/building-extensions/advanced-block-customization)技巧。
