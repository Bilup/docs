---
title: 主題
sidebar_position: 6
---

# 主題

Bilup 主題是一組顏色選擇，它們變成文件上的 CSS 自訂屬性，外加工作區用的積木顏色。本頁描述主題如何表示、存在哪裡、如何套用，以及 Frosted Glass 如何複用同一條流水線。

引擎位於 `src/lib/themes/`。

## 主題是什麼

主題是 `src/lib/themes/index.js` 中 `Theme` 類別的一個實例。它的建構子接收：

- `accent`：強調色名稱，透過 `ACCENT_MAP` 解析（`src/lib/themes/accents.js`，`accent/` 下每個強調色一個檔案）。
- `gui`：`light`、`dark` 或 `midnight` 之一，透過 `GUI_MAP` 解析（`src/lib/themes/gui.js`，檔案在 `gui/` 下）。
- `blocks`：`three`（預設）、`dark`、`high-contrast` 或 `custom` 之一，透過 `BLOCKS_MAP` 解析。
- `menuBarAlign`、`wallpaper`、`fonts`，以及一個用於更細視覺選項的 `appearance` 物件。
- `name`：用來給自訂主題打標籤。

`Theme` 是不可變的。`set(property, value)` 和 `setAppearance(changes)` 回傳一個新的 `Theme`，而不是修改舊的，這就是 React 能按引用比較主題、只在有變化時重新套用的原因。

這個類別按需計算衍生顏色：

```js
getGuiColors()   // accent + GUI + block colours, merged with defaultsDeep
getBlockColors() // block palette
isDark()         // getGuiColors()['color-scheme'] === 'dark'
```

`Theme.defaults` 按 GUI 主題各建立一次（`light`、`dark`、`midnight`），所以 `Theme.defaults.dark` 是一個現成的物件。

## 偵測起始主題

`src/lib/themes/themePersistance.js` 決定啟動時用哪個主題。它讀取 `localStorage` 中的 `tw:theme` 鍵，並處理幾種情況：

- 舊值 `"light"` 和 `"dark"` 會被遷移到對應的預設主題。
- `{isCustom: true, customThemeUuid}` 還原已儲存的自訂主題。
- `{inlineCustomTheme}` 匯入在別處嵌入的主題。
- 一個由 `accent`、`gui`、`blocks`、`menuBarAlign`、`wallpaper`、`fonts` 和 `appearance` 組成的普通物件會被重建成 `Theme`。

什麼都沒存時，它使用系統偏好：`prefers-contrast: more` 和 `prefers-color-scheme: dark`。它還監聽 `storage` 事件，所以在另一個分頁改了主題會被重新套用。

只有非預設值會被寫回。如果一切都和系統主題一致，這個鍵會被刪掉。

## 套用主題：CSS 自訂屬性

`src/lib/themes/guiHelpers.js` 中的 `applyGuiColors(theme)` 會寫到 `document.documentElement` 上：

1. 每個淺色主題顏色寫成 `--<name>-default`，這樣缺少值時仍有回退。
2. 每個解析後的 GUI 顏色寫成 `--<name>`，例如 `--ui-primary`、`--looks-secondary`、`--text-primary`。
3. 當 `ui-primary` 是十六進位顏色時，寫成 `--ui-primary-rgb`，供半透明遮罩使用。
4. 積木顏色寫成 `--editorTheme3-*`：`blockText`、`inputColor`、`inputColor-text`，以及每個分類的 `primary`、`secondary`、`tertiary`、`field-background`。工作區顏色還會加 `--editorTheme3-workspace-background`、`-toolbox-background`、`-toolbox-text`、`-flyout-background`、`-flyout-text`、`-scrollbar` 和 `-grid-color`。
5. 選單列背景，以及從它的相對亮度算出的可讀前景色。`--accent-foreground` 用同樣的方式選取。
6. `<meta name="theme-color">` 標籤，讓瀏覽器外框顏色匹配。
7. 壁紙、主題字型，以及可重新著色的圖示所用的 `window.Recolor` 物件。外掛可以註冊 `AddonHooks.recolorCallbacks` 來回應。

因為這些屬性是以下裸名字設在 `documentElement` 上的，任何元件用 `var(--text-primary)` 就能消費。這也是社群網站給自己的屬性加 `--mw-` 前綴的原因：無前綴的名字會和編輯器的衝突。

`TWThemeManagerHOC`（`src/containers/tw-theme-manager-hoc.jsx`）在主題物件變化時呼叫 `applyTheme`。`theme` reducer（`src/reducers/theme.js`）在 React 渲染前就套用初始顏色，所以首次繪製就是對的。

## 重新著色積木

介面靠 CSS 變數重新設定樣式，但工作區由 scratch-blocks 繪製，換新調色盤需要重建。`Theme#getBlocksThemeId()` 回傳 `${blocks}-${blocksMediaFolder}`，`src/components/gui/gui.jsx` 在 `Blocks` 的 key 裡用它：

```jsx
key={`${blocksId}/${theme.getBlocksThemeId()}`}
```

所以改變積木顏色是重新掛載工作區，而不是就地修改它。不是每個調色盤都該影響舞臺：只有當 `BLOCKS_MAP[blocks].useForStage` 為 true 時，`getStageBlockColors()` 才回傳主題自己的顏色。`dark` 和 `custom` 回退到淺色調色盤。

`custom` 調色盤由 `editor-theme3` 外掛在執行時填充。

## 自訂主題

`src/lib/themes/custom-themes.js` 定義 `CustomTheme extends Theme` 和 `customThemeManager`。自訂主題會獲得一個 UUID，可以匯出和匯入為 JSON。這個庫存在 `tw:custom-themes` 下，上限 50 個主題。管理器可以建立、更新、刪除、列出、匯入和匯出主題，包括漸層的強調色。

專案可以攜帶一個主題。`mwProjectTheme` 切片保存 `visible`、`bilupTheme`、`promptKey` 和 `dontAskAgain`，`src/containers/mw-project-theme-modal.jsx` 渲染提示。接受後套用該主題，但不會改變使用者儲存的預設值。

## Frosted Glass

Frosted Glass 是一個獨立的視覺效果，不是 `Theme` 的子類別。它位於 `src/lib/bl-frosted-glass.js`，設定存在 `bl:frosted-glass` 下。

實作是一個單獨的 `<style id="bl-frosted-glass">` 節點，裡面是引用 `--fg-*` 變數的靜態規則。改一個參數就重寫變數塊，瀏覽器只做增量重算。沒有 `MutationObserver`：v2 引擎依賴穩定的選擇器，主題系統在主題變化時再次呼叫 `applyFrostedGlass`。舊實作保留在 `bl-frosted-glass-legacy.js` 中。

設定項是 `enabled`、`blurRadius`、`opacity`、`themeBoost`、`saturation`、`edgeHighlight`、`lowPower` 和 `targets`。`targets` 為 `null` 表示全部，或者是從七個 id 中取出的清單：`window`、`alert`、`notification`、`toast`、`menu-bar-menu`、`context-menu` 和 `popover`。三個預設（`light`、`standard`、`rich`）各設定一整套參數。設定介面在 `src/components/tw-settings-modal/frosted-glass-page.jsx`。

玻璃色調跟隨主題：它從文件讀取 `--color-scheme`，然後深色主題用黑、淺色主題用白。深色主題會給不透明度加上 `themeBoost`。`applyGlassToDoc` 把同樣的規則注入外掛設定 iframe，那是另一個文件，無法繼承編輯器的樣式節點。

## 另請參閱

- [架構](/internals/architecture)
- [狀態管理](/internals/state)
- [外掛系統](/internals/addons-system)
- [主題](/editor/themes)
