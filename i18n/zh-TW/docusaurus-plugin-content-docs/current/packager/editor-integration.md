---
title: 編輯器整合
sidebar_position: 7
---

# 編輯器整合

Bilup 編輯器可以把目前專案直接交給打包器，所以你可以從編輯一步走到打包好的建置，無需儲存再重新上傳檔案。在[選單列](/editor/menu-bar)中使用 **檔案 → 打包專案**；打包器會在 `https://packager.bilup.org` 的編輯器視窗中開啟。底層是編輯器與打包器之間一次小的 `postMessage` 握手，這裡為工具開發者記錄它。

## 握手

1. 編輯器在 `https://packager.bilup.org/?import_from=<editor-origin>` 開啟打包器。
2. 打包器把 `{ p4: { type: 'ready-for-import' } }` 回發給編輯器。
3. 編輯器回覆 `{ p4: { type: 'start-import' } }`，好讓打包器顯示載入狀態。
4. 編輯器匯出專案並傳送 `{ p4: { type: 'finish-import', data, name } }`，傳輸 SB3 的 `ArrayBuffer`。
5. 如果匯出失敗，編輯器改為傳送 `{ p4: { type: 'cancel-import' } }`。

每條訊息都包在一個 `p4` 物件裡。

## finish-import

```js
source.postMessage({
  p4: {
    type: 'finish-import',
    data: buffer,        // SB3 ArrayBuffer
    name: 'My Project.sb3'
  }
}, origin, [buffer]);    // buffer is transferred, not copied
```

## 說明

- 編輯器只處理來源為 `https://packager.bilup.org` 的訊息。
- SB3 透過 `vm.saveProjectSb3('arraybuffer')` 生成。
- 檔名是目前專案標題加上 `.sb3`。

## 另請參閱

- [打包器概覽](/packager/overview)
