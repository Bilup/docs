---
title: 提交擴充功能
hide_table_of_contents: true
---

# 提交擴充功能

[extensions.bilup.org](https://extensions.bilup.org/) 是一個經過篩選的非沙箱擴充功能畫廊，維護在 [Bilup/extensions](https://github.com/Bilup/extensions) 倉庫中。本頁是提交要求的摘要。倉庫裡的 `CONTRIBUTING.md` 才是權威；如果兩者不一致，以倉庫為準。

剛接觸擴充功能？先從[自訂擴充功能簡介](/building-extensions/introduction)和[非沙箱擴充功能](/building-extensions/unsandboxed)開始。畫廊擴充功能以非沙箱方式執行，所以那一頁上的規則都適用。

## 檔案放在哪裡

原始碼放在 `extensions/`。把新作品放進你自己的資料夾：`extensions/<your-name>/<extension>.js`。資料夾只是用於組織，別人仍可能編輯這個檔案。`npm start` 會在 `http://localhost:8000/<your-name>/<extension>.js` 提供它，而 8000 埠被信任可用於非沙箱載入，所以你測試的就是真實路徑。

## 檔案頭

每個擴充功能在任何程式碼之前都以行註解開頭：

```js
// Name: ExtensionName
// ID: extensionid
// Description: ExtensionDescription
// By: YourName <https://scratch.mit.edu/users/yourname>
// Original: TheOriginalAuthor <https://scratch.mit.edu/users/author>
// License: MPL-2.0
```

塊註解（`/* */`）不會被解析。欄位如下：

| 欄位 | 必需 | 規則 |
| --- | --- | --- |
| `Name` | 是 | 顯示在畫廊和擴充功能庫中；接近 `getInfo()` 返回的 `name` |
| `ID` | 是 | 小寫，並且與 `getInfo()` 返回的 `id` 完全一致 |
| `Description` | 是 | 顯示在畫廊和擴充功能庫中；以 `.`、`!` 或 `?` 結尾 |
| `By` | 否 | 署名你自己；可以重複 |
| `Original` | 否 | 署名你的作品所基於的那位作者；可以重複 |
| `License` | 是 | 有效的 SPDX 識別符號，區分大小寫 |

`By` 和 `Original` 使用 `Name` 或 `Name <link>`，連結必須指向 Scratch 個人主頁；校驗會拒絕其他主機。

## 封面圖

在擴充功能相同的路徑放一張圖片，用圖片副檔名：`extensions/<name>/<extension>.js` 對應 `images/<name>/<extension>.svg`。所以放在頂層的擴充功能使用 `images/<name>.svg`。

- 優先 **SVG**；也接受 **PNG** 和 **JPG**。使用 600×300。
- 長寬比必須正好是 2:1，否則校驗失敗。
- 避免使用文字；它無法被翻譯。
- 在 `images/README.md` 裡記錄每張圖的署名來源；圖片以 GPL-3.0 授權。

## 註冊它

把擴充功能的路徑加到 `extensions/extensions.json`，不要帶 `extensions/` 前綴，也不要帶 `.js`。清單順序就是畫廊順序，所以把相關的擴充功能放在一起。檔案裡允許寫註解。

## 翻譯

有兩個檔案存放翻譯，都以 `<extensionID>@<translationsID>` 為鍵：

- `translations/extension-metadata.json` —— 名稱和描述。
- `translations/extension-runtime.json` —— 積木文字、選單和其他執行時字串。

畫廊要求中文（`zh-cn`、`zh-tw`）和英文。英文是程式碼中的 `default`，所以這些 JSON 檔案承載中文字串。

把每個可翻譯的字串包起來：

```js
Scratch.translate({default: 'move [STEPS] steps', id: 'block.move'});
```

把裸的 `translationsID` 用作 `id`；**不要**包含 `extensionID@` 前綴，因為建置時會加上。按用途給 ID 分組（`block.move`、`menu.units`），並在譯者需要上下文時加上 `description`。

## 授權

一切都必須開源並與 GPLv3 相容，因為擴充功能會隨 Bilup Desktop 一起散佈。

- **新擴充功能推薦 MPL-2.0**；MIT 是歷史上的預設選項。把 SPDX 識別符號寫進檔案頭。
- 不允許：4.0 之前的 Creative Commons BY-SA、NoDerivs，以及 NonCommercial 或「僅個人使用」類授權。
- 範例是 CC-BY-4.0；網站、開發伺服器和圖片是 GPL-3.0。

## 檢查與稽核

```bash
npm run validate
npm run lint
npm run format
```

校驗會強制檢查檔案頭、描述標點、SPDX 授權、只允許 Scratch 作者連結，以及 2:1 的圖片比例。Lint 會抓常見的 JavaScript 錯誤，包括繞過 `Scratch.fetch()` 的請求。兩個都必須通過；Prettier 只需執行一次。

檢查通過且有一位稽核者批准後，拉取請求就會被合併。稽核者會確認擴充功能遵循規範、積木設計良好、每個都被測試過，以及程式碼是除你之外的人也能維護的。

## 會被拒絕的東西

強烈不建議：重複已有功能的擴充功能、非常小眾的擴充功能、主要目的是變現的擴充功能，以及玩笑擴充功能。不允許透過 `eval()` 或 `new Function()` 執行專案提供的程式碼。擴充功能會被無限期維護，所以一個壞掉的發佈就會破壞真實專案；在重新命名任何東西之前，先讀[維護相容性](/building-extensions/compatibility)。

## AI 政策

- 任何情況下都不接受 AI 生成的圖片。
- 說明你用了哪些工具，用了多少。
- 不要提交完全由 AI 生成的程式碼；必須有一個人類理解並測試每一處改動。
- 稽核者是志工，可能在決定是否稽核時考慮 AI 使用情況。

## 提交

1. **對 [Bilup/extensions](https://github.com/Bilup/extensions) 開一個拉取請求**。這是正常路徑：檢查自動執行，稽核是公開的。
2. **在 [www.bilup.org](https://www.bilup.org/) 連結的 QQ 群裡詢問**，並 @ 維護者（`@maintainers`）。git 不方便時用這個。
3. **寄郵件到 support@bilup.org。** 這可行，但不推薦：沒有自動檢查，沒有公開稽核，而且是最慢的途徑。

無論你用哪條路徑，發佈之後都要保持擴充功能 ID 和積木 opcode 穩定。
