---
title: 事件积木与帽子积木
sidebar_position: 7
---

# 事件积木与帽子积木

事件积木和帽子积木都控制脚本*何时*运行。它们看起来很像，但行为不同。本页大部分内容需要[非沙箱扩展](/building-extensions/unsandboxed)；唯一的例外（边沿触发的帽子积木）在最后提到。

## 事件积木

事件积木响应外部的事情来运行脚本，比如“当绿旗被点击”“当角色被点击”。积木本身从不执行；它只是标记事件发生时该启动哪些脚本堆。

:::warning
事件积木只在非沙箱扩展里受支持。
:::

下面是一个“当空格键被按下”事件积木（[下载](/example-extensions/unsandboxed/when-space-key-pressed.js)）：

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

有两点需要特别注意：

- 事件积木上的 `isEdgeActivated: false` 是**必需的样板代码**。
- `whenSpacePressed` 这个 opcode 没有对应的方法。事件积木不需要你写代码。

用 `startHats` 启动事件积木下面的脚本。它有两种形式：

- 当你在积木**外面**时（事件处理器、定时器、回调里），用 `Scratch.vm.runtime.startHats(...)`
- 当你在正在运行的积木**里面**时，用 `util.startHats(...)`

:::warning
在正在运行的积木里用 `Scratch.vm.runtime.startHats` 而不是 `util.startHats`，可能会破坏脚本执行。形式要和你的位置匹配。
:::

`startHats` 的第一个参数是**完整**的 opcode，`extensionid_opcode`。上面那个是 `eventexampleunsandboxed_whenSpacePressed`。它会启动项目里所有顶部积木是这个 opcode 的脚本。

这里用的是 `keydown` 监听器，但任何能给你回调的东西都可以：点击、`setInterval`、`fetch` 完成，等等。

## 按菜单筛选

与其每个按键做一个单独的积木，不如用一个字段菜单，并把筛选条件作为第二个参数传给 `startHats`（[下载](/example-extensions/unsandboxed/when-key-pressed.js)）：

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

事件积木的菜单**必须是字段菜单**（`acceptReporters: false`）；不能把报告积木拖进去。`startHats` 的第二个参数是一个对象，键是参数名，值会拿来和菜单的**值**（不是显示文本）比对。只有字段全部匹配的脚本才会被启动。

## 按角色筛选

`startHats` 的第三个（也就是最后一个）参数是一个目标。如果给了，只有那个目标里的事件积木会启动。常用的获取目标的方式（[下载](/example-extensions/unsandboxed/when-key-pressed-stage.js)）：

- `Scratch.vm.runtime.getTargetForStage()` 取得舞台
- `Scratch.vm.runtime.getSpriteTargetByName('Sprite1')` 取得指定名字的角色
- `Scratch.vm.runtime.targets` 取得完整列表

只想按角色筛选、不按字段筛选时，第二个参数传 `null` 或 `{}`。

## 重启已有的线程

默认情况下，再次触发事件不会重启已经在跑的脚本（所以它里面的 `wait` 会继续数下去）。要改成重启，就在积木上设 `shouldRestartExistingThreads: true`（[下载](/example-extensions/unsandboxed/when-key-pressed-restart.js)）。这和 Scratch 的“当我接收到”每次广播都重启的行为一致。

## 读取启动的线程

`startHats` 会返回它启动的 `Thread` 对象数组。你可以用它来计数或监控（[下载](/example-extensions/unsandboxed/broadcast-5.js)）：

```js
broadcast({EVENT}, util) {
  const threads = util.startHats('broadcast5example_whenReceived', { EVENT_OPTION: EVENT });
  return `Started ${threads.length} new threads!`;
}
```

## 谓词式帽子积木

谓词帽子积木是更强大的事件积木。它是 `Scratch.BlockType.HAT` 加上 `isEdgeActivated: false`。和事件积木不同，它**确实**有函数：`startHats` 跑完它之后，积木的输入会被求值，函数返回 `true` 就让脚本运行，返回 `false` 就跳过（返回一个会解析为布尔值的 Promise 也可以）（[下载](/example-extensions/unsandboxed/when.js)）：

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

Bilup 不会替你启动谓词帽子积木，所以要自己调 `startHats`。这里它挂在运行时的 `BEFORE_EXECUTE` 事件上，这个事件每帧在脚本运行前触发一次，所以帽子积木每帧都会被求值。和事件积木一样，你可以在任何能拿到回调的地方触发它。

## 边沿触发的帽子积木

谓词帽子积木在条件*为真*的期间一直运行。边沿触发的帽子积木在条件*变为*真时运行一次，像 Scratch 的“当计时器 > 5”。它是 `Scratch.BlockType.HAT` 加上 `isEdgeActivated: true`（[下载](/example-extensions/timer-reimplementation.js)）：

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
边沿触发的帽子积木在**任何**扩展里都能用，沙箱扩展也行，因为 Bilup 会在每帧开始时自动为它们调用 `startHats`。不要给它们配 `shouldRestartExistingThreads: true`。
:::

条件成立的期间这个积木一直返回 `true`，但脚本只会在从假变成真的那一刻启动。一旦为真，要等条件变成假、再变回真，它才会再次触发。和谓词帽子积木一样，边沿帽子积木可以带输入，也可以返回 Promise。

## 练习

1. 做几个每 1 秒、5 秒、10 秒触发一次的事件积木，然后用一个菜单把它们合成一个积木。
2. 做一个带文本输入的命令积木，触发一个普通的 Scratch 广播。内置的“当我接收到”opcode 是 `event_whenbroadcastreceived`，它的参数是 `BROADCAST_OPTION`。
3. 把它改成一个报告积木，返回新线程启动在哪些角色里的角色名，用逗号分隔。（提示：每个 `Thread` 有 `.target`，每个目标有 `.getName()`。）

## 下一步

我们已经讲了不少 API。下一步：[怎么改扩展又不弄坏已有的项目？](/building-extensions/compatibility)
