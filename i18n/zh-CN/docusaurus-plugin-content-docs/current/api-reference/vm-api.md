---
title: VM API
sidebar_position: 2
---

`VirtualMachine` 是运行项目的引擎。它加载和保存项目、控制播放、管理角色/造型/声音，并持有真正
执行积木的 [`Runtime`](/api-reference/runtime)。编辑器或播放器打开时，活的实例在 `window.vm`
上（见[总览](/api-reference/overview)）。

这个类位于 `scratch-vm/src/virtual-machine.js`，是 `scratch-vm` 包的默认导出：

```js
import VirtualMachine from 'scratch-vm';
const vm = new VirtualMachine();
vm.start();
```

`VirtualMachine` 继承 Node 的 `EventEmitter`，所以用 `vm.on(name, handler)` 监听。它发出什么，
见[事件](/api-reference/events)。

## 生命周期

- `start()`：启动运行时的帧循环。在任何其他操作之前调用一次。
- `quit()`：停止帧循环并释放资源。用于测试收尾；之后不要再使用运行时。`stop()` 是已弃用的
  别名。
- `greenFlag()`：启动所有绿旗脚本，就像点了绿旗。
- `stopAll()`：停止每个运行中的线程和活动（停止按钮）。
- `clear()`：丢弃当前项目的数据，放下编辑目标，重置为空运行时。

## 加载项目

- `loadProject(input)` 返回一个 `Promise`。`input` 可以是 JSON 字符串、普通项目对象，或持有
  `.sb`、`.sb2`、`.sb3` 文件的 `ArrayBuffer`/类型化数组。VM 校验输入、反序列化、加载它需要的
  扩展，并安装目标。Scratch 1（`.sb`）文件会自动转换。校验错误以 JSON 字符串而不是 `Error`
  的形式拒绝。
- `downloadProjectId(id)`：通过挂载的存储模块按 ID 拉取项目并加载。需要已挂载存储。它不返回
  任何东西；失败会被记入日志。
- `fromJSON(json)`：围绕 `loadProject` 的已弃用封装；请改用 `loadProject`。

```js
const buffer = await fetch('project.sb3').then(r => r.arrayBuffer());
await vm.loadProject(buffer);
vm.greenFlag();
```

## 保存与导出

- `saveProjectSb3(type, options)`：返回压缩 `.sb3` 的 `Promise`。`type` 是任意 JSZip 输出类型
  （默认 `'blob'`）。`options.allowOptimization`（默认 `true`）控制积木/注释 ID 优化，
  `options.meta` 会把额外字段合并进 `project.json` 的 `meta` 块，而不重新解析。
- `saveProjectSb3Stream(type, options)`：为同样的数据返回 JSZip 的 `StreamHelper`，用于流式处理
  大型项目。这里 `type` 默认 `'arraybuffer'`。
- `saveProjectSb3DontZip(options)`：返回 `Record<string, Uint8Array>`，把文件名映射到原始字节，
  跳过 zip 创建。返回的缓冲区是 VM 自己的；不要修改它们（`project.json` 除外，它是新构建的）。
- `getSb3CompressionOptions(fileName)`：普通保存会为该条目使用的 JSZip 逐文件压缩选项，这样手工
  构建的 sb3 文件能字节一致。
- `toJSON(optTargetId, serializationOptions)`：把整个项目（或给定 `optTargetId` 时只把一个角色）
  序列化成 JSON 字符串。
- `exportSprite(targetId, optZipType)`：返回一个角色及其素材的 `.sprite3` zip 的 `Promise`。
- `serializeAssets(targetId)`：为项目素材返回 `[{fileName, fileContent}]`，包括字体和自定义素材
  （给 `targetId` 时只返回该目标的）。
- `assets`（getter）：运行时中当前所有素材对象的数组。

`VirtualMachine.SUPPORTS_SERIALIZE_META` 在这个构建里是 `true`。如果你还要对着不理解
`options.meta` 的构建运行，检查它。

## 目标、角色与编辑目标

「编辑目标」是编辑器中当前选中的角色或舞台。工作区的积木编辑会路由到它。

- `editingTarget`：当前选中的 `Target`（一个 `RenderedTarget`），或 `null`。
- `setEditingTarget(targetId)`：切换正在编辑的目标。发出 `targetsUpdate` 和 `workspaceUpdate`。
- `addSprite(input)`：从 `.sprite2`/`.sprite3` 数据（字符串、对象或 ArrayBuffer）添加角色。返回
  一个 `Promise`。
- `renameSprite(targetId, newName)`：重命名角色（名称会自动去重）。对舞台或未知 ID 抛出异常。
- `deleteSprite(targetId)`：删除角色及其克隆。返回一个可恢复它的函数。
- `duplicateSprite(targetId)`：返回一个 `Promise`，在副本添加完成、放到原角色后面并被选中编辑时
  解决。
- `reorderTarget(targetIndex, newIndex)`：在列表中移动目标。返回是否有变化。
- `postSpriteInfo(data)`：更新编辑中或拖动中的目标信息（`x`、`y`、`direction`、`size`、
  `visible`、`rotationStyle`）。在运行时上发出 `SPRITE_INFO_CHANGED`，然后把项目标记为已更改。
- `startDrag(targetId)` / `stopDrag(targetId)`：让目标进入或退出拖动状态，使积木停止或恢复影响
  它的位置。
- `setVariableValue(targetId, variableId, value)` / `getVariableValue(targetId, variableId)`：按 ID
  写入或读取变量。`setVariableValue` 返回是否成功（并会把写入转发给云变量提供方）；
  `getVariableValue` 返回值或 `null`。
- `getTargetIdForDrawableId(drawableId)`：把渲染器可绘制对象映射到角色 ID，对舞台和未知 ID
  返回 `null`。
- `refreshWorkspace()`：为编辑目标强制发出一次 `workspaceUpdate`。
- `exportStandaloneBlocks(blockObjects)`、`shareBlocksToTarget(blocks, targetId,
  optFromTargetId)`、`shareCostumeToTarget(costumeIndex, targetId)`、
  `shareSoundToTarget(soundIndex, targetId)`：在角色之间移动素材所依赖的序列化、粘贴和拖放支持。

## 造型、声音与背景

除非传入可选的 target ID，这些操作都作用于编辑目标。多数返回 `Promise`。

- `addCostume(md5ext, costumeObject, optTargetId, optVersion)`、
  `addCostumeFromLibrary(md5ext, costumeObject)`、`duplicateCostume(costumeIndex)`、
  `renameCostume(costumeIndex, newName)`、`deleteCostume(costumeIndex)`（返回恢复函数或 `null`）。
- `updateBitmap(costumeIndex, bitmap, rotationCenterX, rotationCenterY, bitmapResolution)` 和
  `updateSvg(costumeIndex, svg, rotationCenterX, rotationCenterY)`：替换造型的图像。
- `getCostume(costumeIndex)`：造型的 SVG 字符串，或 PNG/JPG 的 data URI。
- `getExportedCostume(costumeObject)` / `getExportedCostumeBase64(costumeObject)`：把造型存到磁盘
  用的原始字节 / base64。
- `addSound(soundObject, optTargetId)`、`duplicateSound(soundIndex)`、
  `renameSound(soundIndex, newName)`、`deleteSound(soundIndex)`（返回恢复函数或 `null`）。
- `getSoundBuffer(soundIndex)` / `updateSoundBuffer(soundIndex, newBuffer, soundEncoding)`：读取或
  替换声音解码后的音频。传入 `soundEncoding` 也会替换存储的素材。
- `addBackdrop(md5ext, backdropObject)`：给舞台添加一个背景。
- `reorderCostume(targetId, costumeIndex, newIndex)` /
  `reorderSound(targetId, soundIndex, newIndex)`：重新排序；各自返回是否成功。

## 播放模式与运行时选项

- `setTurboMode(on)`：Turbo 模式（循环不让出给重绘）。发出 `TURBO_MODE_ON` 或
  `TURBO_MODE_OFF`。
- `setCompatibilityMode(on)`：30 TPS 的「2.0」计时。在这个引擎里它转发到 `setFramerate(30)` /
  `setFramerate(60)`。
- `setFramerate(fps)`：目标帧率。Bilup 允许任意值；`0` 跟随屏幕刷新率。
- `setInterpolation(enabled)`：帧插值，在项目原生帧率之上让运动更平滑。
- `setStageSize(width, height)`：自定义舞台尺寸。
- `setExtendableOperators(on)`：运算积木的输入是否接受报告积木。
- `setRuntimeOptions(options)` / `setCompilerOptions(options)`：切换运行时行为（围栏、克隆/列表
  上限、杂项上限）和编译器行为（启用/禁用编译器、warp 计时器）。每个都会合并进当前选项并发出
  一个 `*_CHANGED` 事件。
- `setInEditor(inEditor)`：为兼容性保留；运行时的实现什么都不做。
- `convertToPackagedRuntime()`：单向切换到打包模式。在 `attachStorage` 之前调用，它需要后者。
- `storeProjectOptions(extraOptions)`：写入项目设置注释（舞台上一行以 `// _twconfig_` 结尾的
  JSON），只包含与默认值不同的选项。`extraOptions.bilupTheme` 把主题存进项目。
- `enableDebug()` / `disableDebug()`：切换调试器的额外插桩。两者都返回一段简短的状态字符串。
- `getProjectSignature()`：项目加载时记录的签名，或 `null`。
- `addAddonBlock(options)` / `getAddonBlock(procedureCode)`：注册并查找由插件添加的积木。见
  [插件 API](/api-reference/addon-api)。

## 挂载子系统

VM 不创建自己的渲染器、音频引擎或存储；由宿主挂载它们。

- `attachRenderer(renderer)` 和 `renderer` getter（返回挂载的 `RenderWebGL` 或 `undefined`）。
- `attachAudioEngine(audioEngine)`。
- `attachStorage(storage)`：一个 `scratch-storage` 实例，`downloadProjectId` 和加载素材库都需要
  它。
- `attachV2BitmapAdapter(adapter)`：把 Scratch 2 位图转换成 Scratch 3 位图。`attachV2SVGAdapter()`
  存在但什么都不做。
- `setCloudProvider(provider)` / `setVideoProvider(provider)`：接上云变量和摄像头后端。
- `postIOData(device, data)`：把输入喂给虚拟 I/O 设备（`keyboard`、`mouse`、`mouseWheel`、
  `userData` 等）。
- `setLocale(locale, messages)` / `getLocale()`：改变并读取 VM 的语言。`setLocale` 发出
  `LOCALE_CHANGED`，并返回一个在积木刷新完成后解决的 `Promise`。
- `configureScratchLinkSocketFactory(factory)`：替换用于和 Scratch Link 通信的 socket 创建器，
  桌面应用就是这么做的。

## 扩展与外设

- `extensionManager`：`ExtensionManager`。用它加载内置和自定义扩展（`loadExtensionIdSync`、
  `loadExtensionURL`、`refreshBlocks`、`getExtensionURLs`）。
- `securityManager`：安全管理器，控制非沙箱扩展能做什么。
- `scanForPeripheral(extensionId)`、`connectPeripheral(extensionId, peripheralId)`、
  `disconnectPeripheral(extensionId)`、`getPeripheralIsConnected(extensionId)`：为 micro:bit 和
  EV3 这类扩展控制硬件外设。
- `exports`：暴露给扩展作者的内部类，包括 `Sprite`、`RenderedTarget`、`Variable`、`JSZip`，以及
  用于注册编译积木描述符的 `exports.compiler`（`register` 和 `types`）。名为
  `these_broke_before_and_will_break_again` 和 `i_will_not_ask_for_help_when_these_break` 的函数
  会伸进不稳定的编译器内部；名字本身就是警告。

## 进阶：一次加载实际如何运行

`loadProject` 校验输入，然后调用 `deserializeProject`，它会清空运行时，并按 `projectVersion`
选择 `sb2` 或 `sb3` 反序列化。结果（目标加上它们用到的扩展集合）交给 `installTargets`，它：

1. 等待已经在加载的异步扩展。
2. 加载所需扩展：内置的同步加载，自定义的在 `securityManager.canLoadExtensionFromProject` 允许
   之后通过它们的 URL 加载。即使加载被拒绝，项目自己的 ID 到 URL 映射也会被记住，这样保存时
   仍能写回。
3. 恢复扩展顺序，添加每个目标，并重命名重名的角色。
4. 按 `layerOrder` 排序 `runtime.executableTargets`，选择一个编辑目标（整个项目加载时是第一个
   角色），并在整个项目加载时解析存储的项目选项。
5. 发出 `targetsUpdate` 和 `workspaceUpdate`，并把云设备指向舞台。

加载进度通过 `LOAD_PROGRESS` 事件报告，阶段有 `unzipping`、`parsing`、`checking`、`building`
和 `installing`。

## 另见

- [事件](/api-reference/events)：完整事件列表
- [线程](/api-reference/threads)：运行时和调度器
- [扩展 API](/api-reference/extension-api)：编写扩展
- [嵌入](/advanced/embedding)和[打包器](/packager/overview)：发布项目
