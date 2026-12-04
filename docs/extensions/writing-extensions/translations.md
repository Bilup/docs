---
title: Translations
sidebar_position: 5
---

# Translations

The gallery expects every extension to work in English and Chinese. English comes from the strings in your code; the Chinese strings live in two JSON files in the repository. The extension does the work of marking what can be translated, and the build adds the rest.

## Mark the strings

Wrap every string a user can see in `Scratch.translate()`: the extension name, block text, menu labels, and any words your blocks return. Here is the rewritten `getInfo()`; the methods are unchanged except for the AM/PM part below.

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

The menu values stay in English on purpose: they are not shown anywhere, and the code compares against them. Only the `text` is translatable.

## Words that are not a single string

A 12-hour time needs AM or PM, and the position of that word differs between languages. Do not glue the pieces together in code; give translators the whole sentence with placeholders:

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

With a Chinese translation of `{suffix}{time}`, the same code prints `下午3:04:05`.

## Rules for IDs

The `id` is what the translation files are keyed by, so it has to be stable and readable. Four rules cover almost everything:

- Use the bare ID. Do **not** add the extension ID prefix; the build adds it.
- Group by purpose, so a translator sees related strings together: `block.`, `menu.`, `time.`.
- Never reuse an ID for different English text, and never change an ID once translators have worked on it; the translation is lost.
- Add a `description` when the string alone is ambiguous. Translators see the English text and this description, and nothing else.

Placeholders in the English text must be copied exactly: `[UNIT]` and `[FORMAT]` are the block inputs, and `{time}` and `{suffix}` are the runtime values filled in by the second argument of `Scratch.translate()`.

## Where the Chinese goes

Two files hold translations, both keyed by `<path>@<id>`, where `<path>` is the extension's path in `extensions/` without `.js`. For `extensions/your-name/timekit.js` the prefix is `your-name/timekit`. The file name and the extension ID are not always the same string, and the path is what counts.

`translations/extension-metadata.json` holds the name and description for the gallery page, taken from the header comment:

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

`translations/extension-runtime.json` holds every string wrapped in `Scratch.translate()`:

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

The `zh-tw` object takes the same keys with Traditional Chinese values, for example `"your-name/timekit@menu.unit.hour": "小時"`.

Both files already contain entries for other extensions. Add yours to the existing `zh-cn` and `zh-tw` objects; do not replace them.

:::warning
Provide Chinese for your own extension if you can. If you cannot, say so in the pull request; the maintainers sync strings with translators, but an extension without Chinese is not ready for the gallery.
:::

## Checking the result

The development server serves your source file as it is, so block labels stay in English there. To see the real thing, build the site and serve the built files on port 8000:

```bash
npm run build
npx http-server build -p 8000 -c-1
```

Load `http://localhost:8000/your-name/timekit.js` in the editor and switch the editor language to Chinese. The block labels, menu entries and the palette name should all be Chinese, and `{time}` should read `下午3:04:05`, not `3:04:05 下午`.

## Next steps

Next, [draw the cover image](/extensions/writing-extensions/cover-image).
