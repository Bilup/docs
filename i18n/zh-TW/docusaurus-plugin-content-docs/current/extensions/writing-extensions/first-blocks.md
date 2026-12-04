---
title: 擴充功能檔案
sidebar_position: 3
---

# 擴充功能檔案

開啟 `extensions/your-name/timekit.js`，寫入：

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

儲存檔案，重新整理編輯器，積木區底部會出現一個 **Time Kit** 分類。把這個積木拖進程式，例如放進「說」積木裡，然後點綠旗。

## 檔案頭

最前面幾行由建置腳本讀取，所以格式是固定的：

```js
// Name: Time Kit
// ID: timekit
// Description: Reports the current date and time in the formats a project needs.
// By: Your Name <https://scratch.mit.edu/users/yourname>
// License: MPL-2.0
```

| 欄位 | 必需 | 規則 |
| --- | --- | --- |
| `Name` | 是 | 顯示在擴充功能庫網站和編輯器擴充功能庫中；盡量和 `getInfo()` 回傳的 `name` 一致 |
| `ID` | 是 | 小寫，並且和 `getInfo()` 回傳的 `id` 完全一致 |
| `Description` | 是 | 顯示在擴充功能庫中；以 `.`、`!` 或 `?` 結尾 |
| `By` | 否 | 署名你自己；可以重複 |
| `Original` | 否 | 署名你的作品所基於的那位作者；可以重複 |
| `License` | 是 | 有效的 SPDX 識別符號，區分大小寫 |

有三個細節很容易寫錯：

- 只有行註解有效。`/* */` 區塊註解會被忽略。
- 檔案頭必須在任何程式碼之前，而且解析會在第一行不以 `//` 開頭的行處停止。空行或下面的 IIFE 都會終止檔案頭，所以中間不要插入任何東西。
- `By` 和 `Original` 接受 `Name` 或 `Name <link>`，連結必須指向 Scratch 個人主頁。其他主機會被校驗拒絕。

`MPL-2.0` 是新擴充功能推薦的授權。完整的可用與不可用授權清單在[提交擴充功能](/extensions/push-rules#授權)裡。

## 包裝函式

```js
(function (Scratch) {
  'use strict';
  // ...
})(Scratch);
```

擴充功能庫中的擴充功能和編輯器、以及其他所有擴充功能共用一個頁面。這個立即執行函式運算式讓變數保持私有，兩個都宣告了 `vm` 或 `helper` 的擴充功能就不會互相覆蓋。Lint 也要求這樣：所有宣告都必須寫在包裝函式裡面。

`Scratch` 是 Bilup 交給擴充功能的物件，裡面有各種類別、列舉，以及在非沙箱擴充功能裡還能拿到的 VM。

## 非沙箱檢查

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('Time Kit must run unsandboxed');
}
```

擴充功能庫從受信任的位址提供擴充功能，所以在那裡它們以非沙箱方式執行。如果有人從不受信任的位址載入同一個檔案，它就會跑在 [iframe 沙箱](/building-extensions/sandbox)裡。與其半殘地運作，不如立刻失敗：主控台裡的錯誤會直接說明問題。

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

註冊之後，Bilup 會呼叫一次 `getInfo()` 來了解這個擴充功能包含什麼。

| 欄位 | 型別 | 說明 |
| :-: | :-: | :-- |
| `id` | string | 在已載入的擴充功能中唯一。只能包含字母和數字，而且它會成為每個積木內部 opcode 的一部分，所以一旦有專案用了這個擴充功能，就**絕不能改** |
| `name` | string | 積木區裡顯示的名字，省略時用 `id` |
| `color1`、`color2`、`color3` | string | 分類的顏色，十六進位值。選用，但自訂顏色能讓分類更好認 |
| `blocks` | array | 這個擴充功能提供的積木 |

每個積木要設定 `opcode`、`blockType`、`text`，後面還會加 `arguments`。`opcode` 就是執行時要執行的方法名，所以 `opcode: 'currentTime'` 會呼叫 `this.currentTime()`。`Scratch.BlockType` 的所有取值和其他積木選項都列在 [Scratch 物件 API](/building-extensions/apis/scratch-api)裡。

如果 `timekit` 已經被另一個已載入的擴充功能佔用，換一個更長的 ID，比如 `yournametimekit`，並且兩處都改：檔案頭和 `getInfo()` 必須始終一致。

## 積木函式

```js
currentTime() {
  return new Date().toLocaleTimeString();
}
```

報告積木回傳字串或數字，布林積木回傳 `true` 或 `false`，指令積木不回傳值。不要回傳 `null`、`undefined`、陣列或物件：它們不是合法的積木值，會讓程式出現奇怪的行為。

## 註冊

```js
Scratch.extensions.register(new TimeKit());
```

沒有這一行，積木區裡什麼都不會出現。每個擴充功能物件呼叫一次，並且要寫在包裝函式裡面。如果擴充功能在這一行的前面拋錯，主控台會報錯，分類永遠不會載入。

## 常見問題

| 現象 | 常見原因 |
| --- | --- |
| 沒有分類，主控台報語法錯誤 | 檔案裡打錯了字；主控台會指出行號 |
| 沒有分類，也沒有報錯 | 沒有呼叫 `register()`，或者它寫在包裝函式外面 |
| 專案裡的積木消失了 | `id` 被改過，或者兩個擴充功能用了同一個 `id` |
| 原始碼看起來還是舊的 | URL 沒有指向你改的檔案，或者伺服器沒有執行 |
| 主控台裡出現 404 | URL 裡的路徑和磁碟上的路徑不一致 |

## 下一步

積木能用了，但它還沒有輸入。接下來[新增參數和選單](/extensions/writing-extensions/inputs-and-menus)。
