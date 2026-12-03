---
title: 嵌入
sidebar_position: 4
---

# 嵌入

嵌入是沒有編輯器的播放器：一個舞臺、綠旗和停止控制項、一個全螢幕按鈕，除此之外什麼都沒有。用 `<iframe>` 把它放到頁面上。

```html
<iframe
  src="https://com.bilup.org/123456789/embed"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

把 `123456789` 換成數字形式的 Scratch 專案 ID。`/ID/embed` 路徑由社群應用程式提供，它會把請求轉送給嵌入播放器，並把 ID 放在片段裡（`/embed#123456789`）。片段形式載入的是同一個專案，所以下面兩個都可以：

```
https://com.bilup.org/123456789/embed
https://com.bilup.org/embed#123456789
```

對於你自己代管的檔案，跳過 ID，改為給嵌入傳 `project_url`：

```html
<iframe
  src="https://com.bilup.org/embed.html?project_url=https%3A%2F%2Fexample.com%2Fproject.sb3"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

主機應傳送 `Access-Control-Allow-Origin` 標頭。如果直接抓取失敗，Bilup 會透過自己的同源 `/api/proxy` 端點重試該檔案，這讓許多 `project_url` 連結在不支援 CORS 的主機上也能用。這個回退是給專案檔案用的，而且可能受限流影響；支援 CORS 的主機更穩妥。見 [CORS](/advanced/cors)。

Bilup 社群網站上的專案由網站自己用 `embed.html?platform_project=<id>` 嵌入。該 URL 由社群應用程式產生，對第三方來說不是穩定的介面。如果你需要為社群專案提供長期的嵌入，請下載 `.sb3`，用支援 CORS 的方式代管，或者透過 [Packager](/packager/overview)執行它。

## 尺寸

舞臺預設是 480x360。`482x412` 的框架按原始尺寸顯示它，剩下約 50 像素的高度給控制列，水平方向還有一點餘量。用 `border: 0` 時，多出來的寬度是選用的；`480x410` 是剛好貼合。你可以用任何尺寸，因為舞臺會縮放以配合框架並保持寬高比。

如果舞臺大小不是 4:3，框架仍然可用，但黑邊會變。專案載入完成後，嵌入會把真實大小報告給父頁面：

```js
window.addEventListener('message', event => {
  if (!event.data || event.data.type !== 'mw:stage-size') return;
  console.log(event.data.width, event.data.height);
});
```

你可以用這則訊息來設定 iframe 的大小，例如當專案使用了[自訂舞臺大小](/advanced/custom-stage-size)時。

要讓框架填滿容器，把它包進一個寬高比盒子：

```html
<div style="position: relative; width: 100%; aspect-ratio: 4 / 3;">
  <iframe
    src="https://com.bilup.org/123456789/embed"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allow="autoplay; fullscreen"
    allowfullscreen
  ></iframe>
</div>
```

## 全螢幕

`allowfullscreen` 是必需的。沒有它，播放器的全螢幕按鈕會被瀏覽器阻擋，因為 iframe 不能自行進入全螢幕。`allow="fullscreen"` 權杖在較新的權限語法裡起同樣的作用；兩個都保留沒有害處，還能涵蓋舊版瀏覽器。

`allow="autoplay"` 讓專案在觀看者與頁面互動之後開始播放音訊。它不能覆蓋瀏覽器「點擊或輕觸之前音訊不能開始」的規則。

## 沙箱

沙箱是選用的。它限制被嵌入頁面能做什麼，社群播放器對未獲得完整存取權限的專案會使用一個。它使用的權杖是：

```html
<iframe
  src="https://com.bilup.org/123456789/embed"
  width="482"
  height="412"
  style="border: 0;"
  allow="autoplay; fullscreen"
  allowfullscreen
  sandbox="allow-scripts allow-forms allow-pointer-lock allow-downloads allow-popups allow-popups-to-escape-sandbox"
></iframe>
```

| 權杖 | 為什麼需要它 |
| --- | --- |
| `allow-scripts` | 播放器是一個 JavaScript 應用程式；沒有它什麼都不會做。 |
| `allow-pointer-lock` | 捕獲滑鼠指標的專案需要它。 |
| `allow-downloads` | 讓專案可以提供檔案下載。 |
| `allow-forms` | 讓播放器能提交表單，一些提示框和擴充功能會用到。 |
| `allow-popups` | 讓專案開啟的連結能建立視窗。 |
| `allow-popups-to-escape-sandbox` | 讓這些視窗保持可用，而不是繼承沙箱。 |

不要給你無法控制內容的沙箱再加上 `allow-same-origin`，如果它已經有 `allow-scripts`。這兩個組合在一起會讓被嵌入的頁面移除自己的沙箱。嵌入還會執行一個儲存相容層，所以使用本機儲存的專案在沙箱內真實儲存無法使用時仍能運作。

帶沙箱的嵌入讀不到你的頁面。沒有沙箱的跨來源 iframe 同樣讀不到，因為瀏覽器的同源原則仍然生效。沒有沙箱的嵌入真正得到的是對 `com.bilup.org` 上自身來源的正常存取，包括它的儲存和已登入狀態，所以對你無法信任的專案請使用沙箱。

## 在執行階段載入專案

嵌入在啟動之後會監聽 `LOAD_SB3` 訊息。這對自訂載入器，或對無法透過 ID 存取的專案很有用。

```js
const frame = document.querySelector('iframe');
frame.contentWindow.postMessage({
  type: 'LOAD_SB3',
  data: 'https://example.com/project.sb3',
  title: 'Optional title'
}, 'https://com.bilup.org');
```

`data` 可以是一個 URL 字串、一個 `ArrayBuffer`，或一個裝著 `.sb3` 位元組的 `Uint8Array`。URL 由嵌入去抓取，所以它必須允許 CORS。載入完成後，嵌入會回覆傳送方：

```js
window.addEventListener('message', event => {
  if (!event.data || event.data.type !== 'LOAD_SB3_RESPONSE') return;
  // status is 'success' or 'error'; message has the detail
  console.log(event.data.status, event.data.message);
});
```

請求可以從嵌入自己的來源、從 `http://localhost:3000`、`:8080` 和 `:8601`、從 `file://` 頁面，以及從任何 HTTPS 頁面發出。localhost 以外的純 HTTP 來源會被拒絕。這個檢查限制的是誰能把專案推進框架；它不能替代對你放進 URL 的其他內容做清理。

## 另請參閱

- [URL 引數](/advanced/url-parameters)
- [未共享專案](/advanced/unshared-projects)
- [Packager：嵌入](/packager/embedding)
- [CORS](/advanced/cors)
