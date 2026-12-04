---
title: 等待非瞬时完成的事情
sidebar_position: 4
---

# 等待非瞬时完成的事情

有时积木必须先等一个异步操作完成，脚本才能继续。网络请求就是典型例子：不管你的连接多快，请求从来不是瞬时的。

积木表达“我还没做完”的方式是返回一个 [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)。Bilup 会等这个 Promise 敲定之后才运行下一个积木，期间可能去跑别的脚本（[下载](/example-extensions/async.js)）：

```js
class AsyncExtension {
  getInfo() {
    return {
      id: 'asyncexample',
      name: 'Async Blocks',
      blocks: [
        {
          opcode: 'wait',
          text: 'wait [TIME] seconds',
          blockType: Scratch.BlockType.COMMAND,
          arguments: {
            TIME: { type: Scratch.ArgumentType.NUMBER, defaultValue: 1 }
          }
        },
        {
          opcode: 'fetch',
          text: 'fetch [URL]',
          blockType: Scratch.BlockType.REPORTER,
          arguments: {
            URL: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: 'https://example.com/data.txt'
            }
          }
        }
      ]
    };
  }

  wait(args) {
    return new Promise((resolve) => {
      setTimeout(resolve, args.TIME * 1000);
    });
  }

  fetch(args) {
    return fetch(args.URL)
      .then((response) => response.text())
      .catch((error) => {
        console.error(error);
        return 'Uh oh! Something went wrong.';
      });
  }
}
Scratch.extensions.register(new AsyncExtension());
```

异步积木在 `getInfo()` 里的声明方式和普通积木完全一样。唯一变化的是函数返回什么。

## 关于这两个积木

`wait` 积木大致相当于 Scratch 内置的 `wait` 积木。`setTimeout` 不用 Promise，所以我们手工构造一个，并在超时回调里敲定它。因为 `wait` 是命令积木（没有返回值），它不带值敲定。

`fetch` 积木请求一个 URL。`fetch()` 本身已经返回 Promise，所以我们直接在它上面接链，而不是新建一个。报告积木必须返回字符串、数字或布尔值这条规则依然适用，所以我们调用 `.text()` 把 `Response` 对象转成字符串。

## 永远要处理错误

任何可能被拒绝的 Promise 都需要 `.catch()`。失败怎么处理取决于具体积木，但报告积木仍然应该返回一个合法的字符串或数字；返回一条错误信息（像上面那样）是个合理的默认做法。未被处理的拒绝会让脚本卡住。

:::info
在[非沙箱扩展](/building-extensions/unsandboxed)里，你应该用 `Scratch.fetch(url)` 而不是这里展示的普通 `fetch(url)`，这样用户设置的 fetch 权限才会被遵守。在沙箱扩展里，普通的 `fetch` 没问题：那里的 `Scratch.fetch` 只是原样转发给 `fetch`。
:::

## 练习

1. 写一个命令积木，第一次运行等 100ms，第二次等 200ms，第三次等 300ms，依此类推。

## 下一步

即便是不会返回 Promise 的积木也不是真正瞬时的，而且它们碰不到很多 API。要理解原因，我们得聊聊[沙箱](/building-extensions/sandbox)。
