---
title: 參數與選單
sidebar_position: 4
---

# 參數與選單

時間工具現在只有一個積木，也沒有輸入。把檔案換成下面這一版，它有三個積木，其中兩個帶下拉選單：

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

重新整理編輯器。分類裡現在有三個積木，兩個下拉選單點一下就會展開。

## 宣告參數

每個積木加一個 `arguments` 物件。每個鍵就是一個參數，`text` 裡對應的那部分決定它出現的位置：

```js
text: 'current [UNIT]',
arguments: {
  UNIT: { type: Scratch.ArgumentType.STRING, menu: 'UNIT_MENU', defaultValue: 'hour' }
}
```

- `type` 是給編輯器的提示。`Scratch.ArgumentType.STRING` 接受任意文字，`NUMBER` 用來表示數字，依此類推。它從來不是對程式碼實際收到什麼的保證。
- `defaultValue` 是從積木區拖出的新積木一開始填的值。
- `menu` 把輸入變成下拉選單，選單本身定義在 `menus` 物件裡。

每個參數必須在 `text` 裡正好出現一次。標籤裡的順序和物件裡的順序不必一致。

積木執行時，你的方法會收到一個物件，每個參數對應一個屬性，按慣例叫 `args`。鍵名會存進專案檔案，所以現在就定好：以後重新命名 `UNIT` 會破壞已有專案。見[保持相容性](/building-extensions/compatibility)。

## 選單

選單是一個物件，包含選項和一個很重要的開關：

```js
FORMAT_MENU: {
  acceptReporters: true,
  items: [
    { text: '24-hour', value: '24' },
    { text: '12-hour', value: '12' }
  ]
}
```

- `acceptReporters: true` 讓下拉選單成為一個輸入：報告積木可以被拖進去，專案因此可以自己算出格式，而不是只能選固定項。
- `items` 可以是字串清單，也可以是 `{text, value}` 物件清單——當選單裡顯示的文字和程式碼收到的值不一樣時需要後者。這裡顯示的文字易讀，而值保持簡短穩定。
- `items` 的順序就是下拉選單裡的順序。

`acceptReporters: false` 的選單是一個欄位：只能選清單裡的那幾個字串。欄位是例外而非慣例；[事件帽子積木](/building-extensions/hats)是使用它的常見理由。

## 讀取值

選單的值可能是字串、數字或布林值，因為有人可能往輸入裡拖了報告積木。比較時統一走 `Scratch.Cast.toString()`，這樣兩種情況行為一致：

```js
switch (Scratch.Cast.toString(args.UNIT)) {
  case 'hour':
    return now.getHours();
  // ...
}
```

一般輸入也是一樣：做運算或字串處理之前先轉換。`Scratch.Cast.toNumber()`、`Scratch.Cast.toString()` 和 `Scratch.Cast.toBoolean()` 都列在[雜項 API](/building-extensions/assorted-apis)裡。

## 試一試

- 往每個下拉選單裡拖一個 `join` 報告積木。積木照樣能用；只有當拖進去的報告積木回傳了無法辨識的值時，才會退回 `0` 或 `false`。
- 把 `is it [night]?` 放進 `if ... then`，臨時改一下小時範圍，檢查邊界附近的結果。
- 重新開啟存過的專案，確認三個積木和它們的選項都還在。

## 下一步

積木只能在英文下運作。接下來[讓它們可以翻譯](/extensions/writing-extensions/translations)。
