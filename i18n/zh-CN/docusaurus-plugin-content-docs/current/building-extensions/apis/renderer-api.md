---
title: Renderer API
sidebar_position: 5
---

# Renderer API

渲染器（scratch-render）用 WebGL 绘制舞台。[非沙箱扩展](/building-extensions/unsandboxed)通过 `Scratch.renderer` 访问它（等价于 `util.runtime.renderer`）。

大多数扩展从不接触渲染器；角色会替你绘制。只有要在舞台上绘制自己的图形时才需要它。模型有两层：

- **皮肤**持有纹理（位图、SVG、画笔画布或文本）。
- **可绘制对象**是引用某个皮肤的已定位实例。你给可绘制对象指定皮肤，然后设置它的位置、缩放、特效和图层。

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

这些是内部 API。它们可能随 Bilup 版本变化，所以要为代码做防护，并清理你创建的皮肤和可绘制对象。

## 皮肤

| 方法 | 说明 |
|:--|:--|
| `createBitmapSkin(bitmapData, resolution, rotationCenter?)` | 从 `ImageData`、画布或图像创建皮肤。`resolution` 通常是 `1` 或 `2`。返回皮肤 id。 |
| `createSVGSkin(svgData, rotationCenter?)` | 从 SVG 字符串创建皮肤。返回皮肤 id。 |
| `createPenSkin()` | 一个空皮肤，你用画笔方法在其上绘制。返回皮肤 id。 |
| `createTextSkin(type, text, pointsLeft)` | 对话/思考气泡皮肤。 |
| `updateBitmapSkin(skinId, imgData, resolution, rotationCenter?)` | 替换位图皮肤的内容。 |
| `updateSVGSkin(skinId, svgData, rotationCenter?)` | 替换 SVG 皮肤的内容。 |
| `destroySkin(skinId)` | 释放皮肤。用完后就做这一步。 |
| `getSkinSize(skinId)` | 皮肤的 `[width, height]`。 |
| `getSkinRotationCenter(skinId)` | 旋转中心 `[x, y]`。 |

## 可绘制对象

| 方法 | 说明 |
|:--|:--|
| `createDrawable(group)` | 在图层组（例如 `'pen'`）中创建可绘制对象。返回可绘制对象 id。 |
| `destroyDrawable(drawableId, group)` | 移除可绘制对象。 |
| `updateDrawableSkinId(drawableId, skinId)` | 让可绘制对象指向某个皮肤。 |
| `updateDrawableProperties(drawableId, properties)` | 设置 `position` `[x,y]`、`direction`、`scale` `[sx,sy]`、`visible`、`ghost` 等特效，以及 `skinId`。 |
| `getCurrentSkinSize(drawableId)` | 可绘制对象当前皮肤的 `[width, height]`。 |
| `getBounds(drawableId)` | 舞台坐标系中的紧凑包围盒。 |
| `getDrawableOrder(drawableId)` | 可绘制对象在其所属组内的索引。 |
| `setDrawableOrder(drawableId, order, group, isRelative?, min?)` | 重排可绘制对象（改变图层顺序）。 |

## 画笔绘制

仅适用于用 `createPenSkin()` 创建的皮肤。

| 方法 | 说明 |
|:--|:--|
| `penClear(penSkinId)` | 擦除画笔图层。 |
| `penPoint(penSkinId, penAttributes, x, y)` | 画一个点。 |
| `penLine(penSkinId, penAttributes, x0, y0, x1, y1)` | 画一条线。`penAttributes` 是 `{ color4f: [r,g,b,a], diameter }`。 |

## 碰撞

| 方法 | 说明 |
|:--|:--|
| `isTouchingColor(drawableId, color3b, mask3b?)` | 可绘制对象是否与某个颜色重叠。`color3b` 是 `[r,g,b]`（0 到 255）。 |
| `isTouchingDrawables(drawableId, candidateIds?)` | 可绘制对象是否与给定的任一可绘制对象重叠。 |

## 舞台与输出

| 方法 | 说明 |
|:--|:--|
| `draw()` | 立即渲染一帧。 |
| `requestSnapshot(callback)` | 截取画布；回调会收到一个 data URL。 |
| `setBackgroundColor(r, g, b, a?)` | 舞台背景颜色。各分量取 0 到 1。 |
| `resize(pixelsWide, pixelsTall)` | 设置画布的物理像素尺寸。 |
| `setStageSize(xLeft, xRight, yBottom, yTop)` | 设置舞台的逻辑边界。 |
| `renderer.canvas` | `<canvas>` 元素。 |

## 坐标

舞台坐标与 Scratch 一致：`(0, 0)` 是中心，x 向右增大，y 向上增大。在默认舞台上 x 从 -240 到 240，y 从 -180 到 180，但[舞台尺寸可以自定义](/advanced/custom-stage-size)，所以要读取 `runtime.stageWidth` / `runtime.stageHeight`，不要假设。

## 另见

- [VM API](/building-extensions/apis/vm-api)
- [Scratch 对象 API](/building-extensions/apis/scratch-api)
