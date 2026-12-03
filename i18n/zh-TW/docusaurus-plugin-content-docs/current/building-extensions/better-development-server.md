---
title: 更好的開發伺服器
sidebar_position: 11
---

# 更好的開發伺服器

[簡介](/building-extensions/introduction)裡那個 Python HTTP 伺服器能幹活，但有兩個彆扭的地方。本頁是選填的，但把這兩點磨平能省掉擴充功能開發中的大部分摩擦。

## 兩個問題

1. **快取。** `python3 -m http.server` 設定的快取標頭會讓瀏覽器一直攥著你的舊檔案。改完擴充功能之後，你往往得強制重新載入（忽略快取重新載入）才能看到變化。
2. **沙箱。** 任何不是從受信任來源提供的檔案都會以[沙箱](/building-extensions/sandbox)方式載入，這給每個積木強加了一幀的延遲。學習階段這沒什麼，但它掩蓋了積木發佈後真正的表現。

## 在埠 8000 上提供服務，以非沙箱方式開發

`http://localhost:8000/` 是 Bilup 信任的來源之一，所以從那裡提供的擴充功能會自動以[非沙箱](/building-extensions/unsandboxed)方式載入，不會每次載入都彈提示。把你的靜態伺服器指向埠 8000，然後直接載入檔案：

```bash
cd path/to/your/extensions
python3 -m http.server 8000
```

然後載入 `http://localhost:8000/your-extension.js`（或者用 `?extension=http://localhost:8000/your-extension.js` 自動載入）。必須是埠 `8000` 上的 `localhost`，一字不差；`127.0.0.1` 和 `0.0.0.0` 不受信任。

給擴充功能起一個包含你名字的 ID，比如 `yournamefetch`，這樣它不會和別人的擴充功能 ID 撞車。

## 擺脫強制重新載入

換一個會送出 no-cache 標頭的靜態伺服器，代替那個光溜溜的 Python 伺服器。比如裝了 Node.js 的話：

```bash
npx http-server -p 8000 -c-1
```

`-c-1` 關掉快取，所以普通重新載入總會取到最新檔案。任何等價的靜態伺服器都行；唯一要緊的是它跑在埠 8000 上，並且不快取。

## 下一步

有了更快的迭代循環，我們來聊聊[擴充功能能用的更多 API 和選項](/building-extensions/assorted-apis)。
