---
title: 你好，世界！
sidebar_position: 2
---

# 你好，世界！

下面是一個完整的擴充功能，它只加了一個積木：一個回傳 "World!" 的報告積木。把它存成 `hello-world.js`，放在你的[開發伺服器](/building-extensions/introduction)能提供的位置（[下載](/example-extensions/hello-world.js)）。

```js
class HelloWorld {
  getInfo() {
    return {
      id: 'helloworld',
      name: 'It works!',
      blocks: [
        {
          opcode: 'hello',
          blockType: Scratch.BlockType.REPORTER,
          text: 'Hello!'
        }
      ]
    };
  }

  hello() {
    return 'World!';
  }
}

Scratch.extensions.register(new HelloWorld());
```

在編輯器裡載入它：點「新增擴充功能」，捲到最底部，「自訂擴充功能」，然後填本機伺服器的 URL（或者貼上程式碼／選檔案）。現在**不要**勾選「不使用沙箱執行擴充功能」（Run extension without sandbox）。

稍等一下，積木區裡會出現一個叫 "It works!" 的擴充功能。如果沒有出現，開啟開發者主控台找錯誤。常見原因是 JavaScript 語法錯誤、執行階段錯誤（這兩種都會顯示在主控台裡），或者廣告封鎖外掛擋住了送往 localhost 的請求。

現在按程式碼執行的順序把這個檔案走一遍。

## 註冊

```js
Scratch.extensions.register(new HelloWorld());
```

`Scratch` 是 Bilup 交給每個擴充功能的全域物件。`Scratch.extensions.register` 就是你的擴充功能告訴 Bilup「我存在」的方式。類別名稱（`HelloWorld`）無所謂，也不需要唯一。

**每個擴充功能物件**呼叫一次 `register()`。如果一直不呼叫，Bilup 會等到載入逾時，積木永遠不出現。一個檔案可以註冊多個擴充功能物件；每個物件會變成單獨的分類，在 `await` 之後完成的註冊也會被接收。

## getInfo()

```js
getInfo() {
  return {
    id: 'helloworld',
    name: 'It works!',
    blocks: [
      {
        opcode: 'hello',
        blockType: Scratch.BlockType.REPORTER,
        text: 'Hello!'
      }
    ]
  };
}
```

呼叫 `register()` 之後，Bilup 會對你的物件呼叫 `getInfo()`，來了解這個擴充功能的情況。它必須回傳一個描述擴充功能的物件：

| 欄位 | 型別 | 說明 |
|:-:|:-:|:--|
| `id` | string | 這個擴充功能的唯一 ID。兩個已載入的擴充功能不能共用 ID，而且 Bilup 只接受字母和數字（`/^[a-z0-9]+$/i`），所以不能有空格、連字號或符號。它會成為每個積木內部 opcode 的一部分，一旦有專案用了它，就**絕不能改**。 |
| `name` | string | 積木區裡顯示的名稱。省略時預設用 `id`。 |
| `blocks` | array | 這個擴充功能提供的積木。 |

每個積木物件通常包含：

| 欄位 | 型別 | 說明 |
|:-:|:-:|:--|
| `opcode` | string | 積木執行時要跑的那個方法的名稱。`opcode: 'hello'` 會執行 `this.hello()`。在同一個擴充功能內必須唯一。 |
| `func` | string | 選填。要執行的方法名稱，用於它和 `opcode` 不一致的情況。想以後重新命名方法又不動 opcode 時很有用。 |
| `blockType` | `Scratch.BlockType.*` | 積木的形狀和行為。見下文。 |
| `text` | string | 積木上顯示的標籤。參數佔位符寫在這裡（下一頁講）。 |
| `arguments` | object | 選填。在[處理輸入](/building-extensions/inputs)裡講。 |

常見的積木型別：

| 值 | 形狀 | 例子 |
|:-:|:--|:--|
| `Scratch.BlockType.COMMAND` | 堆疊積木，沒有回傳值 | 移動 10 步 |
| `Scratch.BlockType.REPORTER` | 圓形積木，回傳字串或數字 | x 座標 |
| `Scratch.BlockType.BOOLEAN` | 尖角積木，回傳 true/false | 按下滑鼠？ |
| `Scratch.BlockType.HAT` | 滿足條件時啟動指令 | 當音量 > 10 |
| `Scratch.BlockType.EVENT` | 發生事件時啟動指令 | 當角色被點擊 |

`HAT` 和 `EVENT` 在[事件積木與帽子積木](/building-extensions/hats)裡講。`CONDITIONAL` 和 `LOOP`（C 形積木）在[自訂 C 積木](/building-extensions/custom-c-blocks)裡講。`BUTTON` 和 `LABEL` 根本不是積木：它們往積木區裡放一個可點的按鈕或一行文字，`XML` 則插入原始 Blockly XML。所有取值都列在 [Scratch 物件 API](/building-extensions/apis/scratch-api) 裡。

## 積木函式

```js
hello() {
  return 'World!';
}
```

這就是 `opcode: 'hello'` 指定的方法。報告積木回傳字串或數字；布林積木回傳 `true` 或 `false`。不要回傳 `null`、`undefined`、陣列或物件；它們不是合法的積木值，會出問題。

## 快速迭代

改檔案，然後重新載入編輯器頁面。有兩件事能讓這個過程更快：

- `?extension=` URL 參數會自動載入擴充功能。如果你的檔案在 `http://localhost:8080/hello-world.js`，開啟 `https://com.bilup.org/editor?extension=http://localhost:8080/hello-world.js` 就能不經擴充功能庫直接載入它。重複這個參數可以一次載入多個擴充功能。
- 如果重新載入後改動沒生效，用瀏覽器的「強制重新載入」（忽略快取重新載入）。

## 練習

1. 把這個積木改成回傳你最喜歡的數字而不是字串，並把積木文字也改成對應的樣子。
2. 改掉這個積木的 opcode（記得方法名稱也要一起改）。
3. 再加一個 `blockType: Scratch.BlockType.BOOLEAN` 的積木，隨機回傳 `true` 或 `false`。

## 下一步

接下來，[讓積木接受輸入](/building-extensions/inputs)。
