---
title: 插件 API
sidebar_position: 7
---

插件修改编辑器和播放器。每个插件是 `scratch-gui/src/addons/addons/` 下的一个文件夹，带一个生成
的清单，通常还有一个用户脚本和一个用户样式。用户脚本运行时收到一个 API 对象。本页是这个对象的
参考，定义在 `scratch-gui/src/addons/api.js` 中。插件是什么、怎么开启，见[插件](/editor/addons)；
围绕它们的框架见[内部原理：插件系统](/internals/addons-system)。

## 插件从哪里来

- `scratch-gui/src/addons/addons/` 存放插件，目前 98 个文件夹。每个都有一份生成的
  `_manifest_entry.js` 和 `_runtime_entry.js`，与插件自己的 `userscript.js`、`userstyle.css` 和
  图像放在一起。
- 清单和运行条目由 `src/addons/pull.js` 生成到 `src/addons/generated/addon-manifests.js` 和
  `addon-entries.js`。编辑器导入的就是这些生成文件，所以没有列在里面的文件夹不会运行。
- 一个清单声明 `name`、`description`、`tags`、`settings`、`userscripts`、`userstyles`、
  `enabledByDefault`、`editorOnly`，以及可选的 `customCssVariables`。用户脚本和用户样式条目各自
  可以带一个 `if` 条件。
- 你在运行期自己导入的插件是自定义插件（`src/addons/custom-plugins.js`）。它们使用同样的清单
  结构，收到同样的 API 对象。

## 用户脚本入口

用户脚本导出一个函数，它收到 API 对象。插件被启用时，运行器调用它一次：

```js
export default async function ({addon, console, global, msg, safeMsg}) {
    const vm = addon.tab.traps.vm;
    // ... modify the editor ...
}
```

| 成员 | 是什么 |
| --- | --- |
| `addon` | 插件 API，分为 `addon.tab`、`addon.settings` 和 `addon.self`（见下文）。 |
| `console` | 浏览器控制台。 |
| `global` | 全局对象。 |
| `msg(key, vars)` | 来自插件翻译的一条消息，用 `intl-messageformat` 格式化。`key` 按 `<addonId>/<key>` 查找；加上 `/` 前缀可使用绝对键。没有翻译时返回键本身。 |
| `safeMsg(key, vars)` | 同样的查找，结果做 HTML 转义，用于放进标记的字符串。 |

## addon.tab

`addon.tab` 是伸进页面的主要表面。它是一个事件目标。

### traps

`tab.traps` 是通往编辑器内部的逃生口：

- `traps.vm`：活的 [`VirtualMachine`](/api-reference/vm-api)。
- `traps.getBlockly()`：在 scratch-blocks 实例加载完成后以它解决。
- `traps.getWorkspace()`：当前的 Blockly 工作区（在它存在之前是 `undefined`）。
- `traps.getPaper()`：在造型标签页打开造型编辑器后，以 paper.js 作用域解决。找不到当前工具时
  拒绝。
- `traps.getInternalKey(element)`：DOM 元素上的 React 内部实例键，用于从你找到的节点读取组件
  状态。

### redux

`tab.redux` 是编辑器的 Redux store 封装：`tab.redux.state` 是当前状态，
`tab.redux.initialize()` 确保 store 存在，`tab.redux.addEventListener('statechanged', handler)`
中 `handler` 收到事件的 `detail.action` 就是被分发的 action。

### DOM 助手

- `tab.waitForElement(selector, options)`：以第一个之前没见过的匹配元素解决。选项有
  `markAsSeen`、`condition()`（一个普通谓词）、`reduxCondition(state)` 和 `reduxEvents`（一个
  action 类型列表，在重新检查之前先等它们）。
- `tab.appendToSharedSpace({space, element, order, scope})`：把元素插入编辑器一个已知区域，并相对
  其他插件排序。返回是否找到该区域。区域有 `stageHeader`、`fullscreenStageHeader`、
  `afterGreenFlag`、`afterStopButton`、`afterSoundTab`、`assetContextMenuAfterExport`、
  `assetContextMenuAfterDelete`、`monitor` 和 `paintEditorZoomControls`；后三个使用 `scope`。
- `tab.displayNoneWhileDisabled(el, options)`：插件被禁用时隐藏 `el`，启用时把 `options.display`
  设为它的样式。
- `tab.scratchClass(...names, {others})`：把哈希过的编辑器类名（例如 `'green-flag'`）解析成真实的
  运行期类名，让你的选择器能匹配。`others` 追加普通类名。`tab.scratchClassReady()` 立即解决，
  为对称性而存在。
- `tab.recolorable()`：一个 `<img>`，其 SVG 会把自己重新着色为当前主题强调色。

### 菜单与对话框

- `tab.createBlockContextMenu(callback, {workspace, blocks, flyout, comments})`：把条目加到积木、
  工作区、面板或注释的右键菜单。`callback(items, block)` 返回新的条目列表。
- `tab.createEditorContextMenu(callback, options)`：把条目加到编辑器自己的右键菜单。
- `tab.createModal(title, {isOpen})`、`tab.confirm(...)`、`tab.prompt(...)`：编辑器风格的对话框。
- `tab.scratchMessage(id)`：按消息 id 查找编辑器的一条本地化字符串。

### 剪贴板

- `tab.copyImage(dataURL)`：把一个 PNG data URL 复制到剪贴板。返回 `Promise`，浏览器不支持写入
  剪贴板时拒绝。

### 模式与语言

- `tab.editorMode`：`'editor'`、`'projectpage'`、`'fullscreen'` 或 `'embed'`。
- `tab.direction`：当前语言的 `'ltr'` 或 `'rtl'`。

### 自定义积木

- `tab.addBlock(procedureCode, {args, displayName, callback})`：添加一个脚本可以调用的积木。
  `procedureCode` 使用 `%s`/`%n`/`%b` 占位符，`args` 给它们命名，`displayName` 改变标签，
  `callback(args, thread)` 运行这个积木。内里它调用 `vm.addAddonBlock`，所以积木住在
  **插件**分类（`a-b`）里，并且能存进项目。
- `tab.getCustomBlock(procedureCode)`：这样添加的积木的描述符，或 `null`。

## addon.settings

`addon.settings` 读取插件自己的设置，如清单中所声明。它是一个事件目标。

- `settings.get(id)`：某个设置的当前值。写入设置是设置 UI 的活；这个对象上没有 setter。
- 监听 `change` 事件，在用户改动设置时作出反应：

```js
addon.settings.addEventListener('change', () => {
    const speed = addon.settings.get('speed');
    // ... apply the new value ...
});
```

## addon.self

`addon.self` 是插件自己的状态。它是一个事件目标。

- `self.id`：插件的 ID。
- `self.disabled`：插件当前是否被禁用。
- `self.getResource(path)`：把打包资源路径（如 `'/icon.svg'`）变成 URL。对插件没有打包的资源
  抛出异常。
- 用户在编辑器打开时切换插件，会触发 `disabled` 和 `reenabled` 事件，这样插件不用重新加载就能
  清理或重新应用它的修改：

```js
addon.self.addEventListener('disabled', () => { /* undo changes */ });
addon.self.addEventListener('reenabled', () => { /* redo changes */ });
```

禁用还会应用运行器的 `addons-display-none-<id>` 类，所以你用 `tab.displayNoneWhileDisabled`
注册过的东西都会消失。

## 用户样式

插件可以附带 CSS。清单中的用户样式在插件启用且其 `if` 条件成立时应用；插件被禁用时样式表关闭。

设置以自定义属性形式出现在 `document.documentElement` 上。插件 ID 和设置 ID 都会转成驼峰，
所以插件 `my-addon` 配设置 `my-speed` 得到 `--myAddon-mySpeed`。清单的 `customCssVariables`
添加派生属性，每当设置变化时重新计算。支持的 `type` 值有 `alphaBlend`、`alphaThreshold`、
`brighten`、`makeHsv`、`map`、`multiply`、`recolorFilter`、`settingValue`、`ternary` 和
`textColor`。

## 另见

- [插件](/editor/addons)：面向用户的功能
- [内部原理：插件系统](/internals/addons-system)：清单、设置存储和窗口系统
- [VM API](/api-reference/vm-api)
- [GUI API](/api-reference/gui-api)
