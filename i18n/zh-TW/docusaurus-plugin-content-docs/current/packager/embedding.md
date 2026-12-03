---
title: 嵌入
sidebar_position: 2
slug: /packager/embedding
---

# 嵌入打包後的專案

:::info
本頁介紹嵌入 [Bilup 打包器](/packager/overview) 的輸出。如果要在不打包的情況下嵌入一個已共享的專案，請改看[嵌入](/advanced/embedding)。
:::

打包後的 HTML 建置是一個自包含檔案。把它託管在任何能提供檔案的地方，然後放進 `<iframe>`：

```html
<iframe
  src="project.html"
  width="480"
  height="360"
  frameborder="0"
  scrolling="no"
  allow="autoplay; fullscreen; gamepad"
  allowfullscreen
></iframe>
```

`src` 取決於你選擇的環境：

- `html`：生成的單一 `.html` 檔案。
- `zip`：zip 內的 `index.html`，與它的資源一起上傳。打包器自己的說明文字建議 zip 只用於發佈到網站；用於聊天或郵件時，請使用純 HTML。
- `zip-one-asset`：同樣的 `index.html`，專案被打包進一個 blob。

## 尺寸

打包後的播放器會縮放舞臺以適配 iframe，同時保持專案的寬高比（`resizeMode: 'preserve-ratio'`）。如果 iframe 太小，舞臺會縮小；如果 iframe 的寬高比不同，你會在背景色中看到留黑邊。

如果你啟用了畫面上的控制項（`controls.greenFlag`、`controls.stopAll`、`controls.fullscreen`、`controls.pause`），控制列會排在舞臺上方，其高度會從可用區域中扣除。請把這段高度加到 iframe 上，以免舞臺被縮小。控制列是一列 2rem 的按鈕。

如果希望舞臺跟隨 iframe 而不是縮放，請使用[動態舞臺縮放](/packager/dynamic-stage-resize)，並隨意設定 iframe 的尺寸。在該模式下，iframe 的尺寸就變成舞臺的尺寸，包括非常小的尺寸，所以請在專案中防止尺寸退化。

## 提供與安全

- 純 HTML 可從 `file://` 和任何 HTTP 主機執行。
- Zip 輸出把資源和 `script.js` 作為獨立檔案載入，所以要提供整個解壓後的資料夾，並保持相對路徑不變。
- 打包後的專案相對於你的頁面是不受沙箱限制的：它是 iframe 中的普通文件，不是沙箱化的元件。如果你不能控制該專案，請把它託管在獨立的來源上。
- 如果你啟用了全螢幕控制項，就需要 `allowfullscreen`。`allow="autoplay"` 可以避免 `autoplay` 開啟時的意外：瀏覽器仍可能在使用者互動前阻擋音效。
- 雲端變數連線到設定的 `cloudVariables.cloudHost`。如果你想讓建置與已發佈專案共享同步命名空間，請設定 `projectId`。

因為建置產物是你自己的檔案，嵌入不依賴專案在 Scratch 上是否已共享，這一點與[託管嵌入播放器](/advanced/embedding)不同。

## 不要做什麼

不要在沒有 `allow-scripts` 和 `allow-same-origin` 的情況下設定 `sandbox`，除非你已經測試過：播放器把資料存在 `localStorage` 中，並且需要執行腳本。不要指望 iframe 能隔離你不信任的專案：只打包你審查過的程式碼。

## 另請參閱

- [打包器概覽](/packager/overview)
- [嵌入已共享的專案](/advanced/embedding)
- [離線](/packager/offline)
