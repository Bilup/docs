---
title: 設定開發伺服器
sidebar_position: 2
---

# 設定開發伺服器

直接在你要提交的那個倉庫裡開發，這樣路徑、檔案頭和檢查從一開始就是真實的。

## 取得倉庫

你需要 Node.js 20 或更新版本，以及 git。然後：

```bash
git clone https://github.com/Bilup/extensions.git
cd extensions
npm install
```

`npm install` 會下載開發伺服器和用於自動補完的型別定義。如果你沒有主倉庫的推送權限，先在 GitHub 上 fork 一份，再複製自己的 fork；其餘步驟完全一樣。

## 啟動伺服器

```bash
npm start
```

終端機會印出 `Development server is ready on http://localhost:8000/`。開發期間讓它一直開著。它會監看 `extensions/`、`images/`、`translations/` 等內容資料夾，檔案改動時自動重新建置，並送出停用快取的標頭，所以一般重新整理就足以看到改動。

## 建立擴充功能檔案

擴充功能放在 `extensions/` 裡。把新作品放進你自己的資料夾，通常用 GitHub 或 Scratch 使用者名稱：

```
extensions/
  your-name/
    timekit.js
```

這個資料夾只用於組織；別人仍然可以編輯這個檔案，而且名字以後很難改，所以一開始就挑一個你能接受的名字。

這時檔案可以是空的。開發伺服器會把 `extensions/` 下每個 `.js` 檔案按對應路徑發佈出去，不管它有沒有被註冊，所以在瀏覽器裡開啟 [http://localhost:8000/your-name/timekit.js](http://localhost:8000/your-name/timekit.js)。你應該能取得這個檔案；空檔案會顯示一個空白頁。回傳 404 表示資料夾或檔名和 URL 對不上。

## 為什麼 8000 埠很重要

只有來自一小串受信任位址的擴充功能，Bilup 才會不經詢問直接以非沙箱方式執行。其中兩個是：

- `https://extensions.bilup.org/`
- `http://localhost:8000/`

埠必須正好是 `localhost:8000`。`127.0.0.1` 和其他埠都不受信任，從那裡載入的擴充功能會以[沙箱](/building-extensions/sandbox)方式執行，行為和正式發佈後不一樣。在 8000 埠測試，你測的就是擴充功能庫實際會執行的版本。

## 在編輯器裡載入它

在[編輯器](https://com.bilup.org/editor)裡開啟**新增擴充功能**，捲到最底部選擇**自訂擴充功能**，然後貼上 URL：

```
http://localhost:8000/your-name/timekit.js
```

更快的循環是 `?extension` URL 參數，編輯器一開啟就會載入擴充功能：

```
https://com.bilup.org/editor?extension=http://localhost:8000/your-name/timekit.js
```

因為這個位址受信任，不會跳出安全提示，也沒有需要勾選的核取方塊，擴充功能直接取得完整權限。這很方便，而且和發佈之後拿到的權限完全一樣。

如果分類沒有出現在積木區底部，表示擴充功能載入失敗。開啟開發者主控台：語法錯誤、載入時拋出的例外、空位址或打不開的位址，以及廣告封鎖外掛擋住 `localhost`，都會顯示在那裡。

## 在分支上工作

讓 `main` 保持乾淨，把工作做在分支上，這樣拉取請求裡就是一組整齊的改動：

```bash
git checkout -b add-timekit
```

## 下一步

現在[編寫擴充功能檔案](/extensions/writing-extensions/first-blocks)。
