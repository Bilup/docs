---
title: 封面圖
sidebar_position: 6
---

# 封面圖

擴充功能庫頁面會為每個擴充功能顯示一張圖。圖片放在 `images/` 裡，路徑和擴充功能相同，只把副檔名換成圖片副檔名，所以 `extensions/your-name/timekit.js` 對應 `images/your-name/timekit.svg`。

圖片是選用的，但沒有封面的擴充功能在擴充功能庫網站和編輯器擴充功能庫裡都顯得沒做完，稽核也常常會要求補一張。一旦加了，校驗就會檢查它，所以這些規則沒有商量的餘地。

## 規則

- **SVG、PNG 或 JPG。** 優先 SVG；PNG 和 JPG 應該是 600×300。
- **正好 2:1。** 其他長寬比都通不過校驗。600×300 和 1200×600 都可以，600×301 不行。
- **SVG 裡不能有文字。** 含 `<text>` 元素的 SVG 通不過校驗，因為文字在不同裝置上呈現效果不同。把文字轉成路徑，或者乾脆不要文字。把文字畫進 PNG 同樣不行。
- **署名。** 在 `images/README.md` 裡為你的圖片加一行，凡不是你親手畫的都要註明來源。倉庫裡的圖片以 GPL-3.0 授權。

不寫文字不只是技術規則：圖片沒法翻譯，下面這張鐘面比一句說明更能表達這個擴充功能是做什麼的。

## 一個起點

把它儲存為 `images/your-name/timekit.svg`：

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

顏色和 `getInfo()` 裡的 `color1`、`color2`、`color3` 一致，這樣分類和它的擴充功能庫卡片看起來就是同一個東西。`viewBox` 和 `width`／`height` 都是 2:1，所以圖片在擴充功能庫顯示的尺寸下也能通過校驗。

## 新增署名

開啟 `images/README.md`，在現有文字下面加一行：

```markdown
- `your-name/timekit.svg` — drawn by Your Name.
```

如果圖片基於別人的作品，寫出作者並附上來源連結。不是你畫的圖，先徵得同意再用。

## 檢查它

在瀏覽器裡開啟這個檔案，它應該填滿一個 2:1 的矩形而沒有被拉伸。如果圖形被壓扁，表示 `viewBox` 和內容不匹配。下一頁會執行校驗，它會按檔名回報長寬比問題和 `<text>` 元素，所以在這裡寫錯了很容易找到。

## 下一步

接下來[註冊擴充功能並執行檢查](/extensions/writing-extensions/checks)。
