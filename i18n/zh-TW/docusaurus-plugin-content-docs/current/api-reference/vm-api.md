---
title: VM API
sidebar_position: 2
---

`VirtualMachine` 是執行專案的引擎。它載入和儲存專案、控制播放、管理角色/造型/音效，並持有
真正執行積木的 [`Runtime`](/api-reference/runtime)。編輯器或播放器開啟時，活的實例在
`window.vm` 上（見[總覽](/api-reference/overview)）。

這個類別位於 `scratch-vm/src/virtual-machine.js`，是 `scratch-vm` 套件的預設匯出：

```js
import VirtualMachine from 'scratch-vm';
const vm = new VirtualMachine();
vm.start();
```

`VirtualMachine` 繼承 Node 的 `EventEmitter`，所以用 `vm.on(name, handler)` 監聽。它發出什麼，
見[事件](/api-reference/events)。

## 生命週期

- `start()`：啟動執行環境的影格迴圈。在任何其他操作之前呼叫一次。
- `quit()`：停止影格迴圈並釋放資源。用於測試收尾；之後不要再使用執行環境。`stop()` 是已棄用
  的別名。
- `greenFlag()`：啟動所有綠旗腳本，就像點了綠旗。
- `stopAll()`：停止每個執行中的執行緒和活動（停止按鈕）。
- `clear()`：丟棄目前專案的資料，放下編輯目標，重置為空執行環境。

## 載入專案

- `loadProject(input)` 傳回一個 `Promise`。`input` 可以是 JSON 字串、普通專案物件，或持有
  `.sb`、`.sb2`、`.sb3` 檔案的 `ArrayBuffer`/型別化陣列。VM 驗證輸入、反序列化、載入它需要的
  擴充功能，並安裝目標。Scratch 1（`.sb`）檔案會自動轉換。驗證錯誤以 JSON 字串而不是
  `Error` 的形式拒絕。
- `downloadProjectId(id)`：透過掛載的儲存模組按 ID 取得專案並載入。需要已掛載儲存。它不傳回
  任何東西；失敗會被記入日誌。
- `fromJSON(json)`：圍繞 `loadProject` 的已棄用封裝；請改用 `loadProject`。

```js
const buffer = await fetch('project.sb3').then(r => r.arrayBuffer());
await vm.loadProject(buffer);
vm.greenFlag();
```

## 儲存與匯出

- `saveProjectSb3(type, options)`：傳回壓縮 `.sb3` 的 `Promise`。`type` 是任意 JSZip 輸出型別
  （預設 `'blob'`）。`options.allowOptimization`（預設 `true`）控制積木/註解 ID 最佳化，
  `options.meta` 會把額外欄位合併進 `project.json` 的 `meta` 區塊，而不重新解析。
- `saveProjectSb3Stream(type, options)`：為同樣的資料傳回 JSZip 的 `StreamHelper`，用於串流處理
  大型專案。這裡 `type` 預設 `'arraybuffer'`。
- `saveProjectSb3DontZip(options)`：傳回 `Record<string, Uint8Array>`，把檔名對映到原始位元組，
  跳過 zip 建立。傳回的緩衝區是 VM 自己的；不要修改它們（`project.json` 除外，它是新建立的）。
- `getSb3CompressionOptions(fileName)`：普通儲存會為該項目使用的 JSZip 逐檔案壓縮選項，這樣手工
  建立的 sb3 檔案能位元組一致。
- `toJSON(optTargetId, serializationOptions)`：把整個專案（或給定 `optTargetId` 時只把一個角色）
  序列化成 JSON 字串。
- `exportSprite(targetId, optZipType)`：傳回一個角色及其素材的 `.sprite3` zip 的 `Promise`。
- `serializeAssets(targetId)`：為專案素材傳回 `[{fileName, fileContent}]`，包括字型和自訂素材
  （給 `targetId` 時只傳回該目標的）。
- `assets`（getter）：執行環境中目前所有素材物件的陣列。

`VirtualMachine.SUPPORTS_SERIALIZE_META` 在這個建置裡是 `true`。如果你還要對著不理解
`options.meta` 的建置執行，檢查它。

## 目標、角色與編輯目標

「編輯目標」是編輯器中目前選取的角色或舞臺。工作區的積木編輯會路由到它。

- `editingTarget`：目前選取的 `Target`（一個 `RenderedTarget`），或 `null`。
- `setEditingTarget(targetId)`：切換正在編輯的目標。發出 `targetsUpdate` 和 `workspaceUpdate`。
- `addSprite(input)`：從 `.sprite2`/`.sprite3` 資料（字串、物件或 ArrayBuffer）新增角色。傳回
  一個 `Promise`。
- `renameSprite(targetId, newName)`：重新命名角色（名稱會自動去重）。對舞臺或未知 ID 拋出
  例外。
- `deleteSprite(targetId)`：刪除角色及其分身。傳回一個可恢復它的函式。
- `duplicateSprite(targetId)`：傳回一個 `Promise`，在副本新增完成、放到原角色後面並被選取
  編輯時解決。
- `reorderTarget(targetIndex, newIndex)`：在清單中移動目標。傳回是否有變化。
- `postSpriteInfo(data)`：更新編輯中或拖曳中的目標資訊（`x`、`y`、`direction`、`size`、
  `visible`、`rotationStyle`）。在執行環境上發出 `SPRITE_INFO_CHANGED`，然後把專案標記為已
  變更。
- `startDrag(targetId)` / `stopDrag(targetId)`：讓目標進入或退出拖曳狀態，使積木停止或恢復影響
  它的位置。
- `setVariableValue(targetId, variableId, value)` / `getVariableValue(targetId, variableId)`：按 ID
  寫入或讀取變數。`setVariableValue` 傳回是否成功（並會把寫入轉發給雲端變數提供者）；
  `getVariableValue` 傳回值或 `null`。
- `getTargetIdForDrawableId(drawableId)`：把渲染器可繪製物件對映到角色 ID，對舞臺和未知 ID
  傳回 `null`。
- `refreshWorkspace()`：為編輯目標強制發出一次 `workspaceUpdate`。
- `exportStandaloneBlocks(blockObjects)`、`shareBlocksToTarget(blocks, targetId,
  optFromTargetId)`、`shareCostumeToTarget(costumeIndex, targetId)`、
  `shareSoundToTarget(soundIndex, targetId)`：在角色之間移動素材所依賴的序列化、貼上和拖放支援。

## 造型、音效與背景

除非傳入可選的 target ID，這些操作都作用於編輯目標。多數傳回 `Promise`。

- `addCostume(md5ext, costumeObject, optTargetId, optVersion)`、
  `addCostumeFromLibrary(md5ext, costumeObject)`、`duplicateCostume(costumeIndex)`、
  `renameCostume(costumeIndex, newName)`、`deleteCostume(costumeIndex)`（傳回恢復函式或 `null`）。
- `updateBitmap(costumeIndex, bitmap, rotationCenterX, rotationCenterY, bitmapResolution)` 和
  `updateSvg(costumeIndex, svg, rotationCenterX, rotationCenterY)`：替換造型的影像。
- `getCostume(costumeIndex)`：造型的 SVG 字串，或 PNG/JPG 的 data URI。
- `getExportedCostume(costumeObject)` / `getExportedCostumeBase64(costumeObject)`：把造型存到磁碟
  用的原始位元組 / base64。
- `addSound(soundObject, optTargetId)`、`duplicateSound(soundIndex)`、
  `renameSound(soundIndex, newName)`、`deleteSound(soundIndex)`（傳回恢復函式或 `null`）。
- `getSoundBuffer(soundIndex)` / `updateSoundBuffer(soundIndex, newBuffer, soundEncoding)`：讀取或
  替換音效解碼後的音訊。傳入 `soundEncoding` 也會替換儲存的素材。
- `addBackdrop(md5ext, backdropObject)`：給舞臺新增一個背景。
- `reorderCostume(targetId, costumeIndex, newIndex)` /
  `reorderSound(targetId, soundIndex, newIndex)`：重新排序；各自傳回是否成功。

## 播放模式與執行環境選項

- `setTurboMode(on)`：Turbo 模式（迴圈不讓出給重繪）。發出 `TURBO_MODE_ON` 或
  `TURBO_MODE_OFF`。
- `setCompatibilityMode(on)`：30 TPS 的「2.0」計時。在這個引擎裡它轉發到 `setFramerate(30)` /
  `setFramerate(60)`。
- `setFramerate(fps)`：目標影格率。Bilup 允許任意值；`0` 跟隨螢幕重新整理率。
- `setInterpolation(enabled)`：影格插值，在專案原生影格率之上讓運動更平滑。
- `setStageSize(width, height)`：自訂舞臺尺寸。
- `setExtendableOperators(on)`：運算積木的輸入是否接受報告積木。
- `setRuntimeOptions(options)` / `setCompilerOptions(options)`：切換執行環境行為（圍欄、分身/
  清單上限、雜項上限）和編譯器行為（啟用/停用編譯器、warp 計時器）。每個都會合併進目前選項
  並發出一個 `*_CHANGED` 事件。
- `setInEditor(inEditor)`：為相容性保留；執行環境的實作什麼都不做。
- `convertToPackagedRuntime()`：單向切換到打包模式。在 `attachStorage` 之前呼叫，它需要後者。
- `storeProjectOptions(extraOptions)`：寫入專案設定註解（舞臺上一行以 `// _twconfig_` 結尾的
  JSON），只包含與預設值不同的選項。`extraOptions.bilupTheme` 把主題存進專案。
- `enableDebug()` / `disableDebug()`：切換除錯器的額外插樁。兩者都傳回一段簡短的狀態字串。
- `getProjectSignature()`：專案載入時記錄的簽章，或 `null`。
- `addAddonBlock(options)` / `getAddonBlock(procedureCode)`：註冊並尋找由外掛新增的積木。見
  [外掛 API](/api-reference/addon-api)。

## 掛載子系統

VM 不建立自己的渲染器、音訊引擎或儲存；由宿主掛載它們。

- `attachRenderer(renderer)` 和 `renderer` getter（傳回掛載的 `RenderWebGL` 或 `undefined`）。
- `attachAudioEngine(audioEngine)`。
- `attachStorage(storage)`：一個 `scratch-storage` 實例，`downloadProjectId` 和載入素材庫都需要
  它。
- `attachV2BitmapAdapter(adapter)`：把 Scratch 2 位圖轉換成 Scratch 3 位圖。`attachV2SVGAdapter()`
  存在但什麼都不做。
- `setCloudProvider(provider)` / `setVideoProvider(provider)`：接上雲端變數和攝影機後端。
- `postIOData(device, data)`：把輸入餵給虛擬 I/O 裝置（`keyboard`、`mouse`、`mouseWheel`、
  `userData` 等）。
- `setLocale(locale, messages)` / `getLocale()`：改變並讀取 VM 的語言。`setLocale` 發出
  `LOCALE_CHANGED`，並傳回一個在積木重新整理完成後解決的 `Promise`。
- `configureScratchLinkSocketFactory(factory)`：替換用於和 Scratch Link 通訊的 socket 建立器，
  桌面應用程式就是這麼做的。

## 擴充功能與周邊裝置

- `extensionManager`：`ExtensionManager`。用它載入內建和自訂擴充功能（`loadExtensionIdSync`、
  `loadExtensionURL`、`refreshBlocks`、`getExtensionURLs`）。
- `securityManager`：安全管理器，控制非沙箱擴充功能能做什麼。
- `scanForPeripheral(extensionId)`、`connectPeripheral(extensionId, peripheralId)`、
  `disconnectPeripheral(extensionId)`、`getPeripheralIsConnected(extensionId)`：為 micro:bit 和
  EV3 這類擴充功能控制硬體周邊裝置。
- `exports`：暴露給擴充功能作者的內部類別，包括 `Sprite`、`RenderedTarget`、`Variable`、`JSZip`，
  以及用於註冊編譯積木描述元的 `exports.compiler`（`register` 和 `types`）。名為
  `these_broke_before_and_will_break_again` 和 `i_will_not_ask_for_help_when_these_break` 的函式
  會伸進不穩定的編譯器內部；名字本身就是警告。

## 進階：一次載入實際如何執行

`loadProject` 驗證輸入，然後呼叫 `deserializeProject`，它會清空執行環境，並按 `projectVersion`
選擇 `sb2` 或 `sb3` 反序列化。結果（目標加上它們用到的擴充功能集合）交給 `installTargets`，它：

1. 等待已經在載入的非同步擴充功能。
2. 載入所需擴充功能：內建的同步載入，自訂的在 `securityManager.canLoadExtensionFromProject` 允許
   之後透過它們的 URL 載入。即使載入被拒絕，專案自己的 ID 到 URL 對映也會被記住，這樣儲存時
   仍能寫回。
3. 恢復擴充功能順序，新增每個目標，並重新命名重名的角色。
4. 按 `layerOrder` 排序 `runtime.executableTargets`，選擇一個編輯目標（整個專案載入時是第一個
   角色），並在整個專案載入時解析儲存的專案選項。
5. 發出 `targetsUpdate` 和 `workspaceUpdate`，並把雲端裝置指向舞臺。

載入進度透過 `LOAD_PROGRESS` 事件報告，階段有 `unzipping`、`parsing`、`checking`、`building`
和 `installing`。

## 另見

- [事件](/api-reference/events)：完整事件清單
- [執行緒](/api-reference/threads)：執行環境和排程器
- [擴充功能 API](/api-reference/extension-api)：撰寫擴充功能
- [嵌入](/advanced/embedding)和[打包器](/packager/overview)：發佈專案
