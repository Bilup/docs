---
title: 事件積木與帽子積木
sidebar_position: 7
---

# 事件積木與帽子積木

事件積木和帽子積木都控制指令*何時*執行。它們看起來很像，但行為不同。本頁大部分內容需要[非沙箱擴充功能](/building-extensions/unsandboxed)；唯一的例外（邊緣觸發的帽子積木）在最後提到。

## 事件積木

事件積木回應外部的事情來執行指令，比如「當綠旗被點擊」「當角色被點擊」。積木本身從不執行；它只是標記事件發生時該啟動哪些指令堆疊。

:::warning
事件積木只在非沙箱擴充功能裡受支援。
:::

下面是一個「當空白鍵被按下」事件積木（[下載](/example-extensions/unsandboxed/when-space-key-pressed.js)）：

```js
(function(Scratch) {
  'use strict';
  if (!Scratch.extensions.unsandboxed) throw new Error('Must run unsandboxed');

  class WhenSpaceKeyPressed {
    getInfo() {
      return {
        id: 'eventexampleunsandboxed',
        name: 'Event Block Example',
        blocks: [
          {
            blockType: Scratch.BlockType.EVENT,
            opcode: 'whenSpacePressed',
            text: 'when space key pressed',
            isEdgeActivated: false // required boilerplate for EVENT blocks
          }
        ]
      };
    }
    // Note: whenSpacePressed has NO function. Event blocks never run code.
  }

  document.addEventListener('keydown', (e) => {
    if (e.key === ' ') {
      Scratch.vm.runtime.startHats('eventexampleunsandboxed_whenSpacePressed');
    }
  });

  Scratch.extensions.register(new WhenSpaceKeyPressed());
})(Scratch);
```

有兩點需要特別注意：

- 事件積木上的 `isEdgeActivated: false` 是**必需的樣板程式碼**。
- `whenSpacePressed` 這個 opcode 沒有對應的方法。事件積木不需要你寫程式碼。

用 `startHats` 啟動事件積木下面的指令。它有兩種形式：

- 當你在積木**外面**時（事件處理常式、計時器、回呼裡），用 `Scratch.vm.runtime.startHats(...)`
- 當你在執行中的積木**裡面**時，用 `util.startHats(...)`

:::warning
在執行中的積木裡用 `Scratch.vm.runtime.startHats` 而不是 `util.startHats`，可能會破壞指令執行。形式要和你的位置相符。
:::

`startHats` 的第一個參數是**完整**的 opcode，`extensionid_opcode`。上面那個是 `eventexampleunsandboxed_whenSpacePressed`。它會啟動專案裡所有頂部積木是這個 opcode 的指令。

這裡用的是 `keydown` 監聽器，但任何能給你回呼的東西都可以：點擊、`setInterval`、`fetch` 完成，等等。

## 依選單篩選

與其每個按鍵做一個單獨的積木，不如用一個欄位選單，並把篩選條件當作第二個參數傳給 `startHats`（[下載](/example-extensions/unsandboxed/when-key-pressed.js)）：

```js
getInfo() {
  return {
    id: 'eventexample2unsandboxed',
    name: 'Event Block Example 2',
    blocks: [
      {
        blockType: Scratch.BlockType.EVENT,
        opcode: 'whenPressed',
        text: 'when [KEY] key pressed',
        isEdgeActivated: false,
        arguments: {
          KEY: { type: Scratch.ArgumentType.STRING, menu: 'key' }
        }
      }
    ],
    menus: {
      key: {
        acceptReporters: false, // event blocks only support field menus
        items: [
          { text: 'space', value: ' ' },
          'a', 'b', 'c'
        ]
      }
    }
  };
}
```

```js
document.addEventListener('keydown', (e) => {
  Scratch.vm.runtime.startHats('eventexample2unsandboxed_whenPressed', {
    KEY: e.key
  });
});
```

事件積木的選單**必須是欄位選單**（`acceptReporters: false`）；不能把報告積木拖進去。`startHats` 的第二個參數是一個物件，鍵是參數名稱，值會拿來和選單的**值**（不是顯示文字）比對。只有欄位全部相符的指令才會被啟動。

## 依角色篩選

`startHats` 的第三個（也就是最後一個）參數是一個目標。如果給了，只有那個目標裡的事件積木會啟動。常用的取得目標的方式（[下載](/example-extensions/unsandboxed/when-key-pressed-stage.js)）：

- `Scratch.vm.runtime.getTargetForStage()` 取得舞臺
- `Scratch.vm.runtime.getSpriteTargetByName('Sprite1')` 取得指定名稱的角色
- `Scratch.vm.runtime.targets` 取得完整清單

只想依角色篩選、不依欄位篩選時，第二個參數傳 `null` 或 `{}`。

## 重新啟動既有的執行緒

預設情況下，再次觸發事件不會重新啟動已經在跑的指令（所以它裡面的 `wait` 會繼續數下去）。要改成重新啟動，就在積木上設 `shouldRestartExistingThreads: true`（[下載](/example-extensions/unsandboxed/when-key-pressed-restart.js)）。這和 Scratch 的「當我接收到」每次廣播都重新啟動的行為一致。

## 讀取啟動的執行緒

`startHats` 會回傳它啟動的 `Thread` 物件陣列。你可以用它來計數或監控（[下載](/example-extensions/unsandboxed/broadcast-5.js)）：

```js
broadcast({EVENT}, util) {
  const threads = util.startHats('broadcast5example_whenReceived', { EVENT_OPTION: EVENT });
  return `Started ${threads.length} new threads!`;
}
```

## 謂詞式帽子積木

謂詞帽子積木是更強大的事件積木。它是 `Scratch.BlockType.HAT` 加上 `isEdgeActivated: false`。和事件積木不同，它**確實**有函式：`startHats` 跑完它之後，積木的輸入會被求值，函式回傳 `true` 就讓指令執行，回傳 `false` 就跳過（回傳一個會解析為布林值的 Promise 也可以）（[下載](/example-extensions/unsandboxed/when.js)）：

```js
class When {
  getInfo() {
    return {
      id: 'whenunsandboxed',
      name: 'When',
      blocks: [
        {
          blockType: Scratch.BlockType.HAT,
          opcode: 'when',
          text: 'when [CONDITION]',
          isEdgeActivated: false,
          arguments: {
            CONDITION: { type: Scratch.ArgumentType.BOOLEAN }
          }
        }
      ]
    };
  }
  when(args) {
    return Scratch.Cast.toBoolean(args.CONDITION);
  }
}

Scratch.vm.runtime.on('BEFORE_EXECUTE', () => {
  Scratch.vm.runtime.startHats('whenunsandboxed_when');
});
```

Bilup 不會替你啟動謂詞帽子積木，所以要自己呼叫 `startHats`。這裡它掛在執行階段的 `BEFORE_EXECUTE` 事件上，這個事件每幀在指令執行前觸發一次，所以帽子積木每幀都會被求值。和事件積木一樣，你可以在任何能拿到回呼的地方觸發它。

## 邊緣觸發的帽子積木

謂詞帽子積木在條件*為真*的期間一直執行。邊緣觸發的帽子積木在條件*變為*真時執行一次，像 Scratch 的「當計時器 > 5」。它是 `Scratch.BlockType.HAT` 加上 `isEdgeActivated: true`（[下載](/example-extensions/timer-reimplementation.js)）：

```js
let startTime = Date.now();

class TimerReimplementationExample {
  getInfo() {
    return {
      id: 'timerreimplementationexample',
      name: 'Timer Example',
      blocks: [
        {
          opcode: 'whenTimerGreaterThan',
          blockType: Scratch.BlockType.HAT,
          text: 'when timer > [TIME]',
          isEdgeActivated: true,
          arguments: {
            TIME: { type: Scratch.ArgumentType.NUMBER, defaultValue: '3' }
          }
        },
        { opcode: 'timer', blockType: Scratch.BlockType.REPORTER, text: 'timer' },
        { opcode: 'resetTimer', blockType: Scratch.BlockType.COMMAND, text: 'reset timer' }
      ]
    };
  }
  whenTimerGreaterThan({TIME}) {
    return this.timer() > Scratch.Cast.toNumber(TIME);
  }
  timer() {
    return (Date.now() - startTime) / 1000;
  }
  resetTimer() {
    startTime = Date.now();
  }
}
Scratch.extensions.register(new TimerReimplementationExample());
```

:::info
邊緣觸發的帽子積木在**任何**擴充功能裡都能用，沙箱擴充功能也行，因為 Bilup 會在每幀開始時自動為它們呼叫 `startHats`。不要給它們配 `shouldRestartExistingThreads: true`。
:::

條件成立的期間這個積木一直回傳 `true`，但指令只會在從假變成真的那一刻啟動。一旦為真，要等條件變成假、再變回真，它才會再次觸發。和謂詞帽子積木一樣，邊緣帽子積木可以帶輸入，也可以回傳 Promise。

## 練習

1. 做幾個每 1 秒、5 秒、10 秒觸發一次的事件積木，然後用一個選單把它們合成一個積木。
2. 做一個帶文字輸入的指令積木，觸發一個普通的 Scratch 廣播。內建的「當我接收到」opcode 是 `event_whenbroadcastreceived`，它的參數是 `BROADCAST_OPTION`。
3. 把它改成一個報告積木，回傳新執行緒啟動在哪些角色裡的角色名稱，用逗號分隔。（提示：每個 `Thread` 有 `.target`，每個目標有 `.getName()`。）

## 下一步

我們已經講了不少 API。下一步：[怎麼改擴充功能又不弄壞既有的專案？](/building-extensions/compatibility)
