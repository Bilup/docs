---
title: 處理輸入
sidebar_position: 3
---

# 處理輸入

大多數積木都會接受一個或多個值作為輸入（也叫參數）。下面這個積木判斷兩個值是否*嚴格*相等，所以和 Scratch 的 `=` 積木不同，它把 `"a"` 和 `"A"` 當成不同的值（[下載](/example-extensions/strict-equality.js)）：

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

## 宣告參數

給積木加一個 `arguments` 物件。每個鍵就是一個參數。鍵名用什麼格式都行（全大寫是常見的慣例）。每個參數通常會設定：

| 欄位 | 型別 | 說明 |
|:-:|:-:|:--|
| `type` | `Scratch.ArgumentType.*` | 輸入的形狀，以及預設的文字框接受什麼。這只是給編輯器的提示；你的程式碼實際收到的值仍然可以是任何型別。 |
| `defaultValue` | string | 選填。積木區裡預填的值。不要給布林輸入設定它。 |
| `menu` | string | 把輸入變成下拉式選單。下文講。 |

參數型別：

| 值 | 接受 | 例子 |
|:-:|:--|:--|
| `Scratch.ArgumentType.STRING` | 任意文字 | apple、123、true |
| `Scratch.ArgumentType.NUMBER` | 一個數字 | 123 |
| `Scratch.ArgumentType.BOOLEAN` | 一個布林輸入槽；不接受拖入非布林值 | true |
| `Scratch.ArgumentType.COLOR` | 一個十六進位顏色 | #ff4c4c |
| `Scratch.ArgumentType.ANGLE` | 方向轉盤（0 = 上，90 = 右，順時針遞增） | 90 |
| `Scratch.ArgumentType.MATRIX` | 一個 5x5 的開關格線 | 1110101010... |
| `Scratch.ArgumentType.NOTE` | 鋼琴音符選擇器 | 60 |
| `Scratch.ArgumentType.COSTUME` | 目前角色裡的造型名稱 | costume1 |
| `Scratch.ArgumentType.SOUND` | 目前角色裡的音效名稱 | recording1 |
| `Scratch.ArgumentType.IMAGE` | 一個內嵌圖片，不是輸入（見[雜項 API](/building-extensions/assorted-apis)） | 不適用 |

## 把參數放進積木

Bilup 猜不出每個輸入在標籤裡該放在哪，所以你要在 `text` 裡用 `[ARGUMENT_NAME]` 標出來。每個參數必須在 `text` 裡正好出現一次。順序無所謂。

積木執行時，你的函式收到的第一個參數是一個物件，每個參數對應一個屬性。約定俗成的做法是叫它 `args`，或者直接解構：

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

一個參數的值可能是字串、數字或布林值，**不管宣告的是什麼 `type`**。型別只是給編輯器的建議，從來不是保證。你的程式碼必須自己轉換值，比如用 [`Scratch.Cast`](/building-extensions/assorted-apis#scratchcast)。

## 靜態選單

要給輸入一個固定選項的下拉式選單，把它的 `type` 設成 `Scratch.ArgumentType.STRING`，加上 `menu` 指定選單名稱，再在 `menus` 物件裡定義這個選單（[下載](/example-extensions/strings-1.js)）：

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

每個選單是一個物件，包含：

| 欄位 | 型別 | 說明 |
|:-:|:-:|:--|
| `items` | array | 字串，或者 `{text, value}` 物件（見下文）。不能為空。 |
| `acceptReporters` | boolean | 積木能不能拖進選單裡。幾乎總是設成 `true`。 |

這裡有個重要的差別。`acceptReporters: true` 的選單是一個**輸入**：使用者可以往裡拖任何報告積木。`acceptReporters: false` 的選單是一個**欄位**：它只能是那幾個固定字串之一。你幾乎總是想要輸入。唯一的常見例外是[事件帽子積木](/building-extensions/hats)，它們只支援欄位選單。

:::warning
把選單在欄位和輸入之間切換（改 `acceptReporters`）是破壞向後相容的改動，會損壞既有的專案。一開始就定好。見[維持相容性](/building-extensions/compatibility)。
:::

直接把選單設成陣列（而不是物件）會隱含地把它變成欄位。別這麼做；始終用帶 `acceptReporters: true` 的物件形式。

## 動態選單

如果選項取決於專案，把 `items` 設成**一個方法的名稱**而不是陣列。每次下拉式選單開啟時 Bilup 都會呼叫這個方法：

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

這個方法會收到正在編輯的角色的 ID，並回傳一個字串陣列，或者 `{text, value}` 物件陣列。它必須至少回傳一項；回傳空陣列是錯誤。`Scratch.vm` 只有非沙箱擴充功能能用，所以沙箱擴充功能得靠別的東西來產生清單，比如之前收到的參數。

## 分開顯示文字和值

有時下拉式選單裡顯示的標籤應該和程式碼收到的值不一樣。這類項目可以用 `{text, value}` 物件（[下載](/example-extensions/strings-2.js)）：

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

下拉式選單顯示 "UPPERCASE"，但積木收到的是 `"up"`。

## 練習

1. 加一個積木，把兩個參數串成一個字串，像 Scratch 的 `join` 積木那樣。兩個都要轉成字串，好讓 `join ((1 + 2)) ((3 + 4))` 得到 `"37"` 而不是 `10`。
2. 加一個布林積木，帶一個數字輸入和 "odd"、"even" 的選單，按選單說的判斷這個數字是奇數還是偶數。

## 下一步

到目前為止，積木幾乎都是立刻完成的。那麼，[如果積木需要等某個東西](/building-extensions/async)，比如一個網路請求呢？
