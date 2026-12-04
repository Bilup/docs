---
title: 封面图
sidebar_position: 6
---

# 封面图

扩展库页面会为每个扩展显示一张图。图片放在 `images/` 里，路径和扩展相同，只把扩展名换成图片扩展名，所以 `extensions/your-name/timekit.js` 对应 `images/your-name/timekit.svg`。

图片是可选的，但没有封面的扩展在扩展库网站和编辑器扩展库里都显得没做完，评审也常常会要求补一张。一旦加了，校验就会检查它，所以这些规则没有商量的余地。

## 规则

- **SVG、PNG 或 JPG。** 优先 SVG；PNG 和 JPG 应该是 600×300。
- **正好 2:1。** 其他宽高比都通不过校验。600×300 和 1200×600 都可以，600×301 不行。
- **SVG 里不能有文字。** 含 `<text>` 元素的 SVG 通不过校验，因为文字在不同设备上渲染效果不同。把文字转成路径，或者干脆不要文字。把文字画进 PNG 同样不行。
- **署名。** 在 `images/README.md` 里为你的图片加一行，凡不是你亲手画的都要注明来源。仓库里的图片以 GPL-3.0 授权。

不写文字不只是技术规则：图片没法翻译，下面这张钟面比一句说明更能表达这个扩展是做什么的。

## 一个起点

把它保存为 `images/your-name/timekit.svg`：

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="600" height="300" viewBox="0 0 600 300">
  <rect width="600" height="300" rx="24" fill="#1D4C57"/>
  <circle cx="152" cy="150" r="86" fill="none" stroke="#2E7D8F" stroke-width="12"/>
  <line x1="152" y1="150" x2="152" y2="96" stroke="#F2F7F8" stroke-width="10" stroke-linecap="round"/>
  <line x1="152" y1="150" x2="190" y2="172" stroke="#F2F7F8" stroke-width="10" stroke-linecap="round"/>
  <circle cx="152" cy="150" r="9" fill="#F2F7F8"/>
  <rect x="288" y="104" width="230" height="26" rx="13" fill="#2E7D8F"/>
  <rect x="288" y="146" width="168" height="26" rx="13" fill="#256573"/>
  <rect x="288" y="188" width="200" height="26" rx="13" fill="none" stroke="#2E7D8F" stroke-width="4"/>
</svg>
```

颜色和 `getInfo()` 里的 `color1`、`color2`、`color3` 一致，这样分类和它的扩展库卡片看起来就是同一个东西。`viewBox` 和 `width`／`height` 都是 2:1，所以图片在扩展库显示的尺寸下也能通过校验。

## 添加署名

打开 `images/README.md`，在现有文字下面加一行：

```markdown
- `your-name/timekit.svg` — drawn by Your Name.
```

如果图片基于别人的作品，写出作者并附上来源链接。不是你画的图，先征得同意再用。

## 检查它

在浏览器里打开这个文件，它应该填满一个 2:1 的矩形而没有被拉伸。如果图形被压扁，说明 `viewBox` 和内容不匹配。下一页会运行校验，它会按文件名报告宽高比问题和 `<text>` 元素，所以这里写错了很容易找到。

## 下一步

接下来[注册扩展并运行检查](/extensions/writing-extensions/checks)。
