---
title: Renderer API
sidebar_position: 5
---

# Renderer API

渲染器（scratch-render）用 WebGL 繪製舞臺。[非沙箱擴充功能](/building-extensions/unsandboxed)透過 `Scratch.renderer` 存取它（等價於 `util.runtime.renderer`）。

大多數擴充功能從不接觸渲染器；角色會替你繪製。只有要在舞臺上繪製自己的圖形時才需要它。模型有兩層：

- **皮膚**持有紋理（點陣圖、SVG、畫筆畫布或文本）。
- **可繪製物件**是引用某個皮膚的有位置實例。你給可繪製物件指定皮膚，然後設定它的位置、縮放、特效和圖層。

```js
myBlock(args, util) {
  const renderer = util.runtime.renderer;

  const skinId = renderer.createBitmapSkin(imageData, 1);
  const drawableId = renderer.createDrawable('pen'); // a layer group
  renderer.updateDrawableSkinId(drawableId, skinId);
  renderer.updateDrawableProperties(drawableId, {
    position: [0, 0],
    scale: [100, 100],
    visible: true
  });
}
```

這些是內部 API。它們可能隨 Bilup 版本變化，所以要為程式碼做防護，並清理你建立的皮膚和可繪製物件。

## 皮膚

| 方法 | 說明 |
|:--|:--|
| `createBitmapSkin(bitmapData, resolution, rotationCenter?)` | 從 `ImageData`、畫布或影像建立皮膚。`resolution` 通常是 `1` 或 `2`。傳回皮膚 id。 |
| `createSVGSkin(svgData, rotationCenter?)` | 從 SVG 字串建立皮膚。傳回皮膚 id。 |
| `createPenSkin()` | 一個空皮膚，你用畫筆方法在其上繪製。傳回皮膚 id。 |
| `createTextSkin(type, text, pointsLeft)` | 對話/思考氣泡皮膚。 |
| `updateBitmapSkin(skinId, imgData, resolution, rotationCenter?)` | 替換點陣圖皮膚的內容。 |
| `updateSVGSkin(skinId, svgData, rotationCenter?)` | 替換 SVG 皮膚的內容。 |
| `destroySkin(skinId)` | 釋放皮膚。用完後就做這一步。 |
| `getSkinSize(skinId)` | 皮膚的 `[width, height]`。 |
| `getSkinRotationCenter(skinId)` | 旋轉中心 `[x, y]`。 |

## 可繪製物件

| 方法 | 說明 |
|:--|:--|
| `createDrawable(group)` | 在圖層組（例如 `'pen'`）中建立可繪製物件。傳回可繪製物件 id。 |
| `destroyDrawable(drawableId, group)` | 移除可繪製物件。 |
| `updateDrawableSkinId(drawableId, skinId)` | 讓可繪製物件指向某個皮膚。 |
| `updateDrawableProperties(drawableId, properties)` | 設定 `position` `[x,y]`、`direction`、`scale` `[sx,sy]`、`visible`、`ghost` 等特效，以及 `skinId`。 |
| `getCurrentSkinSize(drawableId)` | 可繪製物件目前皮膚的 `[width, height]`。 |
| `getBounds(drawableId)` | 舞臺座標系中的緊湊包圍盒。 |
| `getDrawableOrder(drawableId)` | 可繪製物件在其所屬組內的索引。 |
| `setDrawableOrder(drawableId, order, group, isRelative?, min?)` | 重排可繪製物件（改變圖層順序）。 |

## 畫筆繪製

僅適用於用 `createPenSkin()` 建立的皮膚。

| 方法 | 說明 |
|:--|:--|
| `penClear(penSkinId)` | 擦除畫筆圖層。 |
| `penPoint(penSkinId, penAttributes, x, y)` | 畫一個點。 |
| `penLine(penSkinId, penAttributes, x0, y0, x1, y1)` | 畫一條線。`penAttributes` 是 `{ color4f: [r,g,b,a], diameter }`。 |

## 碰撞

| 方法 | 說明 |
|:--|:--|
| `isTouchingColor(drawableId, color3b, mask3b?)` | 可繪製物件是否與某個顏色重疊。`color3b` 是 `[r,g,b]`（0 到 255）。 |
| `isTouchingDrawables(drawableId, candidateIds?)` | 可繪製物件是否與給定的任一可繪製物件重疊。 |

## 舞臺與輸出

| 方法 | 說明 |
|:--|:--|
| `draw()` | 立即渲染一幀。 |
| `requestSnapshot(callback)` | 截取畫布；回呼會收到一個 data URL。 |
| `setBackgroundColor(r, g, b, a?)` | 舞臺背景顏色。各分量取 0 到 1。 |
| `resize(pixelsWide, pixelsTall)` | 設定畫布的物理像素尺寸。 |
| `setStageSize(xLeft, xRight, yBottom, yTop)` | 設定舞臺的邏輯邊界。 |
| `renderer.canvas` | `<canvas>` 元素。 |

## 座標

舞臺座標與 Scratch 一致：`(0, 0)` 是中心，x 向右增大，y 向上增大。在預設舞臺上 x 從 -240 到 240，y 從 -180 到 180，但[舞臺尺寸可以自訂](/advanced/custom-stage-size)，所以要讀取 `runtime.stageWidth` / `runtime.stageHeight`，不要假設。

## 另見

- [VM API](/building-extensions/apis/vm-api)
- [Scratch 物件 API](/building-extensions/apis/scratch-api)
