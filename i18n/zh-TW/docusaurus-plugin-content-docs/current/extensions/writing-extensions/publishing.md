---
title: 發起拉取請求
sidebar_position: 8
---

# 發起拉取請求

一切就緒，接下來把工作變成對 [Bilup/extensions](https://github.com/Bilup/extensions) 的拉取請求。這是常規路徑：檢查自動執行，稽核公開進行。

## 提交並推送

先確認你改了哪些東西。拉取請求裡應該只有你的擴充功能、它的圖片、註冊那一行、翻譯條目，以及你寫了的話還有說明頁，別的不該有。

```bash
git status
git add extensions/your-name/timekit.js
git add images/your-name/timekit.svg
git add extensions/extensions.json
git add translations/extension-metadata.json
git add translations/extension-runtime.json
git commit -m "Add Time Kit extension"
git push -u origin add-timekit
```

如果你複製的是自己的 fork，`origin` 就是這個 fork，直接推送即可；GitHub 會印出一個建立拉取請求的連結。如果你複製的是沒有寫入權限的主倉庫，就推送到自己的 fork，再從那裡發起請求。

最後一次提交之後，再跑一遍 `npm run validate` 和 `npm run lint`。這比等自動檢查告訴你同樣的事情要省事。

## 寫描述

能回答下面這些問題的描述，稽核會快很多：

- 這個擴充功能做什麼，一兩句話，以及它加了哪些積木。
- 它為什麼應該進擴充功能庫：它做了什麼現有擴充功能做不到的事。
- 你怎麼測試的，包括上一頁清單裡的那些情況。

## 檢查

倉庫會在拉取請求上執行同樣的校驗、Lint 和格式檢查。某一項失敗時，點開那個失敗項就能看到檔案和訊息；內容和本機命令輸出相同。修好後推到同一個分支，檢查會重新執行。

檢查通過並且有一位稽核者批准後，拉取請求就會被合併。[REVIEW_PROCESS.md](https://github.com/Bilup/extensions/blob/main/REVIEW_PROCESS.md) 列出了稽核者要確認的內容：擴充功能遵循規範、積木設計良好、每個都被測試過，以及程式碼是除你之外的人也能維護的。稽核者是志工，所以安靜一週之後禮貌地問一句沒有問題。

## 合併之後

- 擴充功能會在 `https://extensions.bilup.org/your-name/timekit.js` 提供，專案可以從這個位址載入它。因為位址受信任，它以非沙箱方式執行。
- 它會出現在擴充功能庫網站和編輯器的擴充功能庫裡，使用檔案頭裡的名稱和描述，以及中繼資料檔案裡的中文。
- 路徑、擴充功能 ID、積木 opcode 和參數名從此成為別人專案的一部分。重新命名其中任何一個都會破壞這些專案；[保持相容性](/building-extensions/compatibility)說明了以後安全修改擴充功能的方式。
- 擴充功能會被無限期維護，你在的時候由你維護，之後由接手的人維護。一個壞掉的發佈就會破壞真實的專案，這也是稽核會問可維護性的原因。

## 如果被拒絕

擴充功能庫是經過篩選的，[提交擴充功能](/extensions/push-rules)列出了會被拒絕的幾類：重複已有功能的擴充功能、非常小眾的工具、主要目的是變現的擴充功能，以及玩笑。

被拒絕並不代表你的程式碼有問題。小眾擴充功能對你自己仍然有用：從自己的伺服器載入它，或者用[打包器](/packager/overview)一起打包。

## 其他途徑

拉取請求是推薦途徑，但不是唯一途徑。你可以在 [www.bilup.org](https://www.bilup.org/) 連結的 QQ 群裡提問並 @ 維護者，或者寄郵件到 support@bilup.org。這兩種方式更慢，也沒有自動檢查，所以只在 git 確實不方便時使用。
