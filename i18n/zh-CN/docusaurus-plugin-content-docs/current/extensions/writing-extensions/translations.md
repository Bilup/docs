---
title: 翻译
sidebar_position: 5
---

# 翻译

扩展库要求每个扩展在英文和中文下都能正常工作。英文来自你代码里的字符串；中文放在仓库的两个 JSON 文件里。扩展负责标出哪些内容可以翻译，剩下的由构建来完成。

## 标记字符串

把每个用户能看到的字符串都用 `Scratch.translate()` 包起来：扩展名称、积木文字、菜单标签，以及积木返回的任何文字。下面是改写后的 `getInfo()`；除了下面 AM/PM 那部分，各个方法都保持不变。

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

菜单的值故意保持英文：它们不显示在任何地方，代码还要拿它们做比较。只有 `text` 是可翻译的。

## 不是一个整串的词

12 小时制需要一个 AM 或 PM，而这个词在句子里的位置各语言不同。不要在代码里把碎片拼起来；把整句连同占位符交给译者：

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

把 `{suffix}{time}` 作为中文译文，同一段代码就会输出 `下午3:04:05`。

## ID 的规则

翻译文件以 `id` 为键，所以它必须稳定、好读。四条规则基本够用：

- 使用裸 ID。**不要**加扩展 ID 前缀，构建会自动加上。
- 按用途分组，译者就能看到相关的字符串：`block.`、`menu.`、`time.`。
- 同一个 ID 不要用于不同的英文文本；译者开始工作后也不要再改 ID，否则已有的译文会丢失。
- 字符串本身有歧义时加 `description`。译者只能看到英文文本和这段说明，别的都看不到。

英文文本里的占位符必须原样复制：`[UNIT]` 和 `[FORMAT]` 是积木输入，`{time}` 和 `{suffix}` 则是 `Scratch.translate()` 第二个参数在运行时填进去的值。

## 中文放在哪里

有两个文件存放翻译，都以 `<路径>@<id>` 为键，其中 `<路径>` 是扩展在 `extensions/` 里的路径去掉 `.js`。对 `extensions/your-name/timekit.js` 来说，前缀就是 `your-name/timekit`。文件名和扩展 ID 不一定相同，起作用的是路径。

`translations/extension-metadata.json` 存放扩展库页面上显示的名称和描述，取自文件头注释：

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

`translations/extension-runtime.json` 存放每个被 `Scratch.translate()` 包起来的字符串：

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

`zh-tw` 对象使用同样的键，值为繁体中文，例如 `"your-name/timekit@menu.unit.hour": "小時"`。

两个文件里都已经有别的扩展的条目。把你的加进现有的 `zh-cn` 和 `zh-tw` 对象，不要替换整个文件。

:::warning
能自己提供中文就自己提供。如果做不到，在拉取请求里说明；维护者会和译者同步字符串，但没有中文的扩展不算准备好进扩展库。
:::

## 检查结果

开发服务器原样提供你的源文件，所以在那里积木标签仍然是英文。要看真实效果，构建站点并把产物在 8000 端口上跑起来：

```bash
npm run build
npx http-server build -p 8000 -c-1
```

在编辑器里加载 `http://localhost:8000/your-name/timekit.js`，并把编辑器语言切换成中文。积木标签、菜单项和积木区里的分类名都应该变成中文，`{time}` 那部分应该显示成 `下午3:04:05`，而不是 `3:04:05 下午`。

## 下一步

接下来[画封面图](/extensions/writing-extensions/cover-image)。
