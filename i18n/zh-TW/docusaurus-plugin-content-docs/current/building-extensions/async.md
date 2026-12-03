---
title: 等待非瞬間完成的事情
sidebar_position: 4
---

# 等待非瞬間完成的事情

有時積木必須先等一個非同步操作完成，指令才能繼續。網路請求就是典型例子：不管你的連線多快，請求從來不是瞬間的。

積木表達「我還沒做完」的方式是回傳一個 [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)。Bilup 會等這個 Promise 敲定之後才執行下一個積木，期間可能去跑別的指令（[下載](/example-extensions/async.js)）：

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

非同步積木在 `getInfo()` 裡的宣告方式和普通積木完全一樣。唯一變化的是函式回傳什麼。

## 關於這兩個積木

`wait` 積木大致相當於 Scratch 內建的 `wait` 積木。`setTimeout` 不用 Promise，所以我們手工建構一個，並在逾時回呼裡敲定它。因為 `wait` 是指令積木（沒有回傳值），它不帶值敲定。

`fetch` 積木請求一個 URL。`fetch()` 本身已經回傳 Promise，所以我們直接在它上面接鏈，而不是新建一個。報告積木必須回傳字串、數字或布林值這條規則依然適用，所以我們呼叫 `.text()` 把 `Response` 物件轉成字串。

## 永遠要處理錯誤

任何可能被拒絕的 Promise 都需要 `.catch()`。失敗怎麼處理取決於具體積木，但報告積木仍然應該回傳一個合法的字串或數字；回傳一條錯誤訊息（像上面那樣）是個合理的預設做法。未被處理的拒絕會讓指令卡住。

:::info
在[非沙箱擴充功能](/building-extensions/unsandboxed)裡，你應該用 `Scratch.fetch(url)` 而不是這裡展示的普通 `fetch(url)`，這樣使用者設定的 fetch 權限才會被遵守。在沙箱擴充功能裡，普通的 `fetch` 沒問題：那裡的 `Scratch.fetch` 只是原樣轉發給 `fetch`。
:::

## 練習

1. 寫一個指令積木，第一次執行等 100ms，第二次等 200ms，第三次等 300ms，依此類推。

## 下一步

即便是沒有回傳 Promise 的積木也不是真正瞬間的，而且它們碰不到很多 API。要理解原因，我們得聊聊[沙箱](/building-extensions/sandbox)。
