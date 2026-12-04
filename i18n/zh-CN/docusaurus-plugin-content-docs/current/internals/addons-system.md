---
title: 插件系统
sidebar_position: 7
---

# 插件系统

插件是修改编辑器的小功能：额外的工具、积木面板调整、外观变化。Bilup 的框架经由 TurboWarp 来自 Scratch Addons，改造成在编辑器构建里运行。本页描述清单、设置存储、运行时和窗口系统。面向用户的一侧在[插件](/editor/addons)中。

代码位于 `src/addons/`。

## 插件从哪里来

内置插件在 `src/addons/addons/` 里，每个插件一个文件夹，目前有 98 个文件夹。周围的大部分目录由 `src/addons/pull.js` 生成：

| 目录 | 内容 |
| --- | --- |
| `addons/` | 插件模块，已拉取并打补丁 |
| `addons-l10n/` | 运行时翻译 |
| `addons-l10n-settings/` | 设置页翻译 |
| `libraries/` | 插件使用的共享库 |
| `generated/` | 清单、运行时条目、翻译映射 |

`src/addons/addons.js` 在运行时不使用。它是 `pull.js` 生成那些目录时读取的列表。功能请求请上游提给 Scratch Addons；移植的 bug 在这里报。

## 清单

每个插件有一个来自上游的 `addon.json`。`pull.js` 把它规范化，并把 `_manifest_entry.js` 写进插件文件夹。运行时通过 `generated/addon-manifests` 导入这些条目。

一份清单包含：

- `name` 和 `description`，作为翻译键。
- `tags`，过滤为 `recommended`、`theme`、`beta` 和 `danger`，新拉取的插件会额外加 `new`。
- `credits`，其中不安全的链接和内部 id 会被去掉。
- `settings`，一个设置对象数组。每项有 `id`、`type`、默认值，以及可选的 `if` 条件。
- `userscripts` 和 `userstyles`，每项有 `url`、`matches` 列表和可选的 `if`。
- `enabledByDefault`、`unsupported`，以及 `clipboardWrite` 这类权限标志。

`pull.js` 会删掉移植版本不用的字段，比如 `versionAdded`、`latestUpdate`、`libraries` 和 `dynamicEnable`（所有插件都可以动态启用）。

## 设置存储

每个插件的启用标志和设置值都存在一个 `SettingsStore`（`src/addons/settings-store.js`）里，作为单例使用：

```js
import SettingsStore from './settings-store';

const settingStore = new SettingsStore();
const urlParameters = new URLSearchParams(location.search);
if (urlParameters.has('addons')) {
    settingStore.parseUrlParameter(urlParameters.get('addons'));
} else {
    settingStore.readLocalStorage();
}

export default settingStore;
```

存储把数据持久化到 `localStorage` 的 `tw:addons` 下。格式版本是 5，`migrateSettings()` 会升级旧的存档（例如把 `editor-devtools` 拆成 `find-bar` 和 `middle-click-popup`）。`?addons=` URL 参数会覆盖已存的设置，但不保存。

`SettingsStore` 继承一个事件目标的垫片，所以应用其余部分可以订阅它。它的主要方法：

| 分组 | 方法 |
| --- | --- |
| 读取和持久化 | `readLocalStorage()`、`saveToLocalStorage()` |
| 查询 | `getAddonEnabled(id)`、`getAddonSetting(id, settingId)`、`getAddonManifest(id)`、`getDefaultSettings(id)` |
| 修改 | `setAddonEnabled(id, enabled)`、`setAddonSetting(id, settingId, value)` |
| 重置 | `resetAddon(id, resetEverything)` |
| 迁移设置 | `export({theme})`、`import(data)`、`parseUrlParameter(value)` |
| 条件 | `evaluateCondition(addonId, condition)` |

一次改动会发出带插件 id 的 `addon-changed` 事件。运行时从事件详情里读取 `dynamicEnable` 和 `dynamicDisable`，以便不刷新就运行或停止插件。`src/addons/settings/` 里的设置界面是这个存储之上的视图：控件调用 `setAddonSetting`，存储负责持久化并通知。

## 运行时

`src/addons/entry.js` 是入口。它动态导入 `./api`，后者加载清单、翻译和生成的运行时条目。对每个启用的插件，它创建一个 `AddonRunner`，加载插件的资源，并执行每个 `if` 条件通过的 userscript。

每个 userscript 收到一个公开 API 对象：

```js
{
    global,
    console,
    addon: {
        tab,      // DOM helpers and traps for editor tabs
        settings, // get(), set(), events for this addon's settings
        self      // addon id, resource URLs, disabled state
    },
    msg,          // translated string lookup
    safeMsg       // same, with HTML escaped
}
```

运行器还会创建一张样式表，在插件被禁用时隐藏带 `addons-display-none-<id>` 类的元素，并把 `addon.self.disabled` 接上去。启动时，`boot()` 先从 IndexedDB 恢复自定义插件，再重新读取本地存储，然后运行所有启用的插件。

## 窗口系统

会打开面板的插件（例如调试器和变量管理器）使用 `src/addons/window-system/`。`window-manager.js` 导出一个 `WindowManager` 对象：

```js
const WindowManager = {
    createWindow (options = {}) {},
    getWindow (id) {},
    getAllWindows () {},
    closeWindow (id) {},
    closeAllWindows () {},
    bringToFront (id) {}
};
```

它也暴露为 `window.wm`。`createWindow` 返回两种实现之一：

- `AddonWindow` 是页面内可拖拽、可调整大小的窗口。这是常规情况。
- `NativeAddonWindow` 在环境支持、且窗口 id 不在页面内允许列表里时，打开一个真正的系统窗口。

窗口动画是一个已存储的偏好（`mw:window-animation`），可以通过 `WindowManager.getAnimationsEnabled()` 和 `setAnimationsEnabled()` 读取和设置。`window.jsx` 是 React 包装：它在挂载时创建窗口，用 portal 把内容放进去，并在卸载时关闭。

## 值得注意的插件

这 98 个文件夹包括：

| 领域 | 插件 id |
| --- | --- |
| 搜索和工具 | `find-bar`、`editor-devtools`、`debugger`、`variable-manager`、`performance-profiler`、`simple-project-analyzer`、`todo` |
| 积木面板和工作区 | `block-palette-icons`、`block-pins`、`folders`、`custom-zoom`、`workspace-tabs`、`editor-theme3` |
| 绘画编辑器 | `paint-snap`、`paint-skew`、`2d-color-picker`、`bitmap-copy`、`onion-skinning` |
| 媒体和输入 | `mediarecorder`、`gamepad`、`mute-project`、`clones` |
| 外观 | `tab-styles`、`window-theme`、`editor-compact`、`zebra-striping` |
| 季节限定 | `cat-blocks` |

有些编辑器工具是核心代码，不是插件：项目资源管理器（`src/containers/bl-project-assets-manager.jsx`）和书签菜单是编辑器构建的一部分，尽管它们菜单里的位置靠近插件功能。

## 另请参阅

- [插件](/editor/addons)
- [主题](/internals/theming)
- [状态管理](/internals/state)
- [架构](/internals/architecture)
