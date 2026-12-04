---
title: 主题
sidebar_position: 6
---

# 主题

Bilup 主题是一组颜色选择，它们变成文档上的 CSS 自定义属性，外加工作区用的积木颜色。本页描述主题如何表示、存在哪里、如何应用，以及 Frosted Glass 如何复用同一条流水线。

引擎位于 `src/lib/themes/`。

## 主题是什么

主题是 `src/lib/themes/index.js` 中 `Theme` 类的一个实例。它的构造函数接收：

- `accent`：强调色名称，通过 `ACCENT_MAP` 解析（`src/lib/themes/accents.js`，`accent/` 下每个强调色一个文件）。
- `gui`：`light`、`dark` 或 `midnight` 之一，通过 `GUI_MAP` 解析（`src/lib/themes/gui.js`，文件在 `gui/` 下）。
- `blocks`：`three`（默认）、`dark`、`high-contrast` 或 `custom` 之一，通过 `BLOCKS_MAP` 解析。
- `menuBarAlign`、`wallpaper`、`fonts`，以及一个用于更细视觉选项的 `appearance` 对象。
- `name`：用来给自定义主题打标签。

`Theme` 是不可变的。`set(property, value)` 和 `setAppearance(changes)` 返回一个新的 `Theme`，而不是修改旧的，这就是 React 能按引用比较主题、只在有变化时重新应用的原因。

这个类按需计算派生颜色：

```js
getGuiColors()   // accent + GUI + block colours, merged with defaultsDeep
getBlockColors() // block palette
isDark()         // getGuiColors()['color-scheme'] === 'dark'
```

`Theme.defaults` 按 GUI 主题各创建一次（`light`、`dark`、`midnight`），所以 `Theme.defaults.dark` 是一个现成的对象。

## 检测起始主题

`src/lib/themes/themePersistance.js` 决定启动时用哪个主题。它读取 `localStorage` 中的 `tw:theme` 键，并处理几种情况：

- 旧值 `"light"` 和 `"dark"` 会被迁移到对应的默认主题。
- `{isCustom: true, customThemeUuid}` 恢复已保存的自定义主题。
- `{inlineCustomTheme}` 导入在别处嵌入的主题。
- 一个由 `accent`、`gui`、`blocks`、`menuBarAlign`、`wallpaper`、`fonts` 和 `appearance` 组成的普通对象会被重建成 `Theme`。

什么都没存时，它使用系统偏好：`prefers-contrast: more` 和 `prefers-color-scheme: dark`。它还监听 `storage` 事件，所以在另一个标签页改了主题会被重新应用。

只有非默认值会被写回。如果一切都和系统主题一致，这个键会被删掉。

## 应用主题：CSS 自定义属性

`src/lib/themes/guiHelpers.js` 中的 `applyGuiColors(theme)` 会写到 `document.documentElement` 上：

1. 每个浅色主题颜色写成 `--<name>-default`，这样缺少值时仍有回退。
2. 每个解析后的 GUI 颜色写成 `--<name>`，例如 `--ui-primary`、`--looks-secondary`、`--text-primary`。
3. 当 `ui-primary` 是十六进制颜色时，写成 `--ui-primary-rgb`，供半透明遮罩使用。
4. 积木颜色写成 `--editorTheme3-*`：`blockText`、`inputColor`、`inputColor-text`，以及每个分类的 `primary`、`secondary`、`tertiary`、`field-background`。工作区颜色还会加 `--editorTheme3-workspace-background`、`-toolbox-background`、`-toolbox-text`、`-flyout-background`、`-flyout-text`、`-scrollbar` 和 `-grid-color`。
5. 菜单栏背景，以及从它的相对亮度算出的可读前景色。`--accent-foreground` 用同样的方式选取。
6. `<meta name="theme-color">` 标签，让浏览器外框颜色匹配。
7. 壁纸、主题字体，以及可重新着色的图标所用的 `window.Recolor` 对象。插件可以注册 `AddonHooks.recolorCallbacks` 来响应。

因为这些属性是以裸名字设在 `documentElement` 上的，任何组件用 `var(--text-primary)` 就能消费。这也是社区站点给自己的属性加 `--mw-` 前缀的原因：无前缀的名字会和编辑器的冲突。

`TWThemeManagerHOC`（`src/containers/tw-theme-manager-hoc.jsx`）在主题对象变化时调用 `applyTheme`。`theme` reducer（`src/reducers/theme.js`）在 React 渲染前就应用初始颜色，所以首次绘制就是对的。

## 重新着色积木

界面靠 CSS 变量重新设置样式，但工作区由 scratch-blocks 绘制，换新调色板需要重建。`Theme#getBlocksThemeId()` 返回 `${blocks}-${blocksMediaFolder}`，`src/components/gui/gui.jsx` 在 `Blocks` 的 key 里用它：

```jsx
key={`${blocksId}/${theme.getBlocksThemeId()}`}
```

所以改变积木颜色是重新挂载工作区，而不是就地修改它。不是每个调色板都该影响舞台：只有当 `BLOCKS_MAP[blocks].useForStage` 为 true 时，`getStageBlockColors()` 才返回主题自己的颜色。`dark` 和 `custom` 回退到浅色调色板。

`custom` 调色板由 `editor-theme3` 插件在运行时填充。

## 自定义主题

`src/lib/themes/custom-themes.js` 定义 `CustomTheme extends Theme` 和 `customThemeManager`。自定义主题会获得一个 UUID，可以导出和导入为 JSON。这个库存在 `tw:custom-themes` 下，上限 50 个主题。管理器可以创建、更新、删除、列出、导入和导出主题，包括渐变的强调色。

项目可以携带一个主题。`mwProjectTheme` 切片保存 `visible`、`bilupTheme`、`promptKey` 和 `dontAskAgain`，`src/containers/mw-project-theme-modal.jsx` 渲染提示。接受后应用该主题，但不会改变用户保存的默认值。

## Frosted Glass

Frosted Glass 是一个独立的视觉效果，不是 `Theme` 的子类。它位于 `src/lib/bl-frosted-glass.js`，设置存在 `bl:frosted-glass` 下。

实现是一个单独的 `<style id="bl-frosted-glass">` 节点，里面是引用 `--fg-*` 变量的静态规则。改一个参数就重写变量块，浏览器只做增量重算。没有 `MutationObserver`：v2 引擎依赖稳定的选择器，主题系统在主题变化时再次调用 `applyFrostedGlass`。旧实现保留在 `bl-frosted-glass-legacy.js` 中。

设置项是 `enabled`、`blurRadius`、`opacity`、`themeBoost`、`saturation`、`edgeHighlight`、`lowPower` 和 `targets`。`targets` 为 `null` 表示全部，或者是从七个 id 中取出的列表：`window`、`alert`、`notification`、`toast`、`menu-bar-menu`、`context-menu` 和 `popover`。三个预设（`light`、`standard`、`rich`）各设置一整套参数。设置界面在 `src/components/tw-settings-modal/frosted-glass-page.jsx`。

玻璃色调跟随主题：它从文档读取 `--color-scheme`，然后深色主题用黑、浅色主题用白。深色主题会给不透明度加上 `themeBoost`。`applyGlassToDoc` 把同样的规则注入插件设置 iframe，那是另一个文档，无法继承编辑器的样式节点。

## 另请参阅

- [架构](/internals/architecture)
- [状态管理](/internals/state)
- [插件系统](/internals/addons-system)
- [主题](/editor/themes)
