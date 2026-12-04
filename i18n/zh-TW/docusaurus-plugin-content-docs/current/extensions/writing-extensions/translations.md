---
title: 翻譯
sidebar_position: 5
---

# 翻譯

擴充功能庫要求每個擴充功能在英文和中文下都能正常運作。英文來自你程式碼裡的字串；中文放在倉庫的兩個 JSON 檔案裡。擴充功能負責標出哪些內容可以翻譯，剩下的由建置完成。

## 標記字串

把每個使用者看得到的字串都用 `Scratch.translate()` 包起來：擴充功能名稱、積木文字、選單標籤，以及積木回傳的任何文字。下面是改寫後的 `getInfo()`；除了下面 AM/PM 那部分，各個方法都保持不變。

```js
getInfo() {
  return {
    id: 'timekit',
    name: Scratch.translate({
      id: 'extensionName',
      default: 'Time Kit'
    }),
    color1: '#2E7D8F',
    color2: '#256573',
    color3: '#1D4C57',
    blocks: [
      {
        opcode: 'currentUnit',
        blockType: Scratch.BlockType.REPORTER,
        text: Scratch.translate({
          id: 'block.currentUnit',
          default: 'current [UNIT]'
        }),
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
        text: Scratch.translate({
          id: 'block.currentTime',
          default: 'current time as [FORMAT]'
        }),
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
        text: Scratch.translate({
          id: 'block.isPeriod',
          default: 'is it [PERIOD]?'
        }),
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
        items: [
          {
            text: Scratch.translate({ id: 'menu.unit.year', default: 'year' }),
            value: 'year'
          },
          {
            text: Scratch.translate({ id: 'menu.unit.month', default: 'month' }),
            value: 'month'
          },
          {
            text: Scratch.translate({ id: 'menu.unit.day', default: 'day' }),
            value: 'day'
          },
          {
            text: Scratch.translate({ id: 'menu.unit.hour', default: 'hour' }),
            value: 'hour'
          },
          {
            text: Scratch.translate({ id: 'menu.unit.minute', default: 'minute' }),
            value: 'minute'
          },
          {
            text: Scratch.translate({ id: 'menu.unit.second', default: 'second' }),
            value: 'second'
          }
        ]
      },
      FORMAT_MENU: {
        acceptReporters: true,
        items: [
          {
            text: Scratch.translate({ id: 'menu.format.24', default: '24-hour' }),
            value: '24'
          },
          {
            text: Scratch.translate({ id: 'menu.format.12', default: '12-hour' }),
            value: '12'
          }
        ]
      },
      PERIOD_MENU: {
        acceptReporters: true,
        items: [
          {
            text: Scratch.translate({
              id: 'menu.period.morning',
              default: 'morning'
            }),
            value: 'morning'
          },
          {
            text: Scratch.translate({
              id: 'menu.period.afternoon',
              default: 'afternoon'
            }),
            value: 'afternoon'
          },
          {
            text: Scratch.translate({
              id: 'menu.period.evening',
              default: 'evening'
            }),
            value: 'evening'
          },
          {
            text: Scratch.translate({
              id: 'menu.period.night',
              default: 'night'
            }),
            value: 'night'
          }
        ]
      }
    }
  };
}
```

選單的值故意保持英文：它們不顯示在任何地方，程式碼還要拿它們做比較。只有 `text` 可以翻譯。

## 不是一個整串的詞

12 小時制需要一個 AM 或 PM，而這個詞在句子裡的位置各語言不同。不要在程式碼裡把碎片拼起來；把整句連同佔位符交給譯者：

```js
currentTime(args) {
  const now = new Date();
  const minutes = pad(now.getMinutes());
  const seconds = pad(now.getSeconds());
  if (Scratch.Cast.toString(args.FORMAT) === '12') {
    const hours = now.getHours();
    const hour12 = hours % 12 === 0 ? 12 : hours % 12;
    const suffix =
      hours < 12
        ? Scratch.translate({
            id: 'time.am',
            default: 'AM',
            description: 'Before noon, used after a 12-hour time.'
          })
        : Scratch.translate({
            id: 'time.pm',
            default: 'PM',
            description: 'After noon, used after a 12-hour time.'
          });
    return Scratch.translate(
      {
        id: 'time.twelveHour',
        default: '{time} {suffix}',
        description:
          '{time} is a time such as 3:04:05; {suffix} is AM or PM.'
      },
      { time: `${hour12}:${minutes}:${seconds}`, suffix }
    );
  }
  return `${pad(now.getHours())}:${minutes}:${seconds}`;
}
```

把 `{suffix}{time}` 作為中文譯文，同一段程式碼就會輸出 `下午3:04:05`。

## ID 的規則

翻譯檔案以 `id` 為鍵，所以它必須穩定、好讀。四條規則基本夠用：

- 使用裸 ID。**不要**加擴充功能 ID 前綴，建置會自動加上。
- 按用途分組，譯者就能看到相關的字串：`block.`、`menu.`、`time.`。
- 同一個 ID 不要用於不同的英文文字；譯者開始工作後也不要再改 ID，否則已有的譯文會遺失。
- 字串本身有歧義時加 `description`。譯者只能看到英文文字和這段說明，其他都看不到。

英文文字裡的佔位符必須原樣複製：`[UNIT]` 和 `[FORMAT]` 是積木輸入，`{time}` 和 `{suffix}` 則是 `Scratch.translate()` 第二個參數在執行時填入的值。

## 中文放在哪裡

有兩個檔案存放翻譯，都以 `<路徑>@<id>` 為鍵，其中 `<路徑>` 是擴充功能在 `extensions/` 裡的路徑去掉 `.js`。對 `extensions/your-name/timekit.js` 來說，前綴就是 `your-name/timekit`。檔名和擴充功能 ID 不一定相同，起作用的是路徑。

`translations/extension-metadata.json` 存放擴充功能庫頁面上顯示的名稱和描述，取自檔案頭註解：

```json
{
    "zh-cn": {
        "your-name/timekit@name": "时间工具",
        "your-name/timekit@description": "按项目需要的方式报告当前日期和时间。"
    },
    "zh-tw": {
        "your-name/timekit@name": "時間工具",
        "your-name/timekit@description": "依專案需要的方式回報目前日期和時間。"
    }
}
```

`translations/extension-runtime.json` 存放每個被 `Scratch.translate()` 包起來的字串：

```json
{
    "zh-cn": {
        "your-name/timekit@extensionName": "时间工具",
        "your-name/timekit@block.currentUnit": "当前的[UNIT]",
        "your-name/timekit@block.currentTime": "当前时间（[FORMAT]）",
        "your-name/timekit@block.isPeriod": "现在是[PERIOD]吗？",
        "your-name/timekit@menu.unit.year": "年份",
        "your-name/timekit@menu.unit.month": "月份",
        "your-name/timekit@menu.unit.day": "日期",
        "your-name/timekit@menu.unit.hour": "小时",
        "your-name/timekit@menu.unit.minute": "分钟",
        "your-name/timekit@menu.unit.second": "秒",
        "your-name/timekit@menu.format.24": "24 小时制",
        "your-name/timekit@menu.format.12": "12 小时制",
        "your-name/timekit@menu.period.morning": "上午",
        "your-name/timekit@menu.period.afternoon": "下午",
        "your-name/timekit@menu.period.evening": "傍晚",
        "your-name/timekit@menu.period.night": "夜间",
        "your-name/timekit@time.am": "上午",
        "your-name/timekit@time.pm": "下午",
        "your-name/timekit@time.twelveHour": "{suffix}{time}"
    }
}
```

`zh-tw` 物件使用同樣的鍵，值為繁體中文，例如 `"your-name/timekit@menu.unit.hour": "小時"`。

兩個檔案裡都已經有別的擴充功能的條目。把你的加進現有的 `zh-cn` 和 `zh-tw` 物件，不要取代整個檔案。

:::warning
能自己提供中文就自己提供。如果做不到，在拉取請求裡說明；維護者會和譯者同步字串，但沒有中文的擴充功能不算準備好進擴充功能庫。
:::

## 檢查結果

開發伺服器原樣提供你的原始檔案，所以在那裡積木標籤仍然是英文。要看真實效果，建置網站並把產物在 8000 埠上跑起來：

```bash
npm run build
npx http-server build -p 8000 -c-1
```

在編輯器裡載入 `http://localhost:8000/your-name/timekit.js`，並把編輯器語言切換成中文。積木標籤、選單項目和積木區裡的分類名都應該變成中文，`{time}` 那部分應該顯示成 `下午3:04:05`，而不是 `3:04:05 下午`。

## 下一步

接下來[畫封面圖](/extensions/writing-extensions/cover-image)。
