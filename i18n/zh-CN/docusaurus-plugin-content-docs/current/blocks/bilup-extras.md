---
title: Bilup 额外积木
sidebar_position: 11
---

Bilup 建在 TurboWarp 上，TurboWarp 建在 Scratch 上；两者都加过原版 Scratch 没有的积木。本页按分类把它们收集在一起。Pen、Music 这类扩展积木在[扩展](/extensions/overview)下介绍。

## 这些积木在积木区里怎么出现

- 大多数默认就在积木区里，和它们的 Scratch 邻居在同一个分类。
- [设置](/editor/settings)里的 **仅限原版兼容积木（Vanilla Compatible Blocks Only）** 会移除 **素材** 和 **Bilup** 分类，并隐藏下面标记为 *仅 Bilup* 的积木。
- 有些只存在于运行时；见[兼容积木](#compatibility-blocks)。

## Bilup 积木（`tw`）

**Bilup** 积木区分类，扩展 id `tw`，标记为与 Scratch 不兼容。

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `last key pressed` | 报告 | 最近按下的键的名字，比如 `space` 或 `a`。 |
| `(0) mouse button down?` | 布尔 | 菜单：`(0) primary`、`(1) middle`、`(2) secondary`。接受报告积木。 |

## 运动

| 积木 | 说明 |
| --- | --- |
| `point towards x: (0) y: (0)` | 朝向一个坐标而不是菜单里的目标。仅 Bilup。 |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | 从一个坐标朝向另一个坐标。仅 Bilup。 |

## 外观

| 积木 | 说明 |
| --- | --- |
| `costumes` | 把所有造型名称报告为 JSON 数组字符串。仅 Bilup。 |

## 控制

| 积木 | 说明 |
| --- | --- |
| `for each (i) in (10)` | 每个值运行一次堆叠，把变量设为 1、2、3 等。 |
| `switch (value)` | 开始一个 switch 结构。仅 Bilup。 |
| `case (value)` | 值匹配且之前没有 case 匹配时运行。仅 Bilup。 |
| `case (value)` (fall-through) | 继续进入下一个 case 而不是停止。仅 Bilup。 |
| `default` | 没有 case 匹配时运行。仅 Bilup。 |
| `break` | 离开最近的循环或 switch。仅 Bilup。 |

### 兼容积木 {#compatibility-blocks}

为从 Scratch 2 导入的项目保留。它们不在积木区里。

| 积木 | 行为 |
| --- | --- |
| `while <condition>` | 布尔值保持为真时重复它的堆叠。 |
| `all at once` | 像 `if <true>` 一样运行它的堆叠；它不移除屏幕刷新。 |
| `counter` | 报告共享的计数器值。 |
| `increment counter` | 给计数器加一。 |
| `clear counter` | 把计数器设回 0。 |

## 运算与字符串

| 积木 | 说明 |
| --- | --- |
| `letters (1) to (3) of (apple)` | 两个位置之间的子串。仅 Bilup。 |
| `index of (a) in (apple)` | 第一个匹配的位置，或者 0。不区分大小写。仅 Bilup。 |
| `replace (a) in (apple) with (b)` | 替换每一处匹配。不区分大小写。仅 Bilup。 |
| `repeat (ab) (3) times` | 重复文本。仅 Bilup。 |
| `convert (apple) to (UPPERCASE)` | 菜单：`lowercase`、`UPPERCASE`。仅 Bilup。 |
| `trim (  apple  )` | 去掉前导和尾随空白。仅 Bilup。 |
| `newline` | 报告一个换行字符。仅 Bilup。 |
| `min` / `max` | 最小或最大的输入，可扩展到两个以上输入。仅 Bilup。 |
| `clamp (50) between (0) and (100)` | 把值限制在一个范围内。仅 Bilup。 |
| `pi` | 报告 3.14159... |

## 侦测

| 积木 | 说明 |
| --- | --- |
| `online?` | 设备报告有网络连接（`navigator.onLine`）时为真。 |
| `stage width` / `stage height` | 舞台尺寸，单位为像素，遵循[自定义舞台大小](/advanced/custom-stage-size)。仅 Bilup。 |

## 变量与列表

运行时实现了一个 `data_listjson` opcode，把列表报告为 JSON 数组，但编辑器没有为它定义积木，所以在 Bilup 里做的项目用不了它。

## 自定义积木

| 积木 | 说明 |
| --- | --- |
| `return (value)` | 结束自定义积木并把值交回调用者。仅 Bilup。 |
| `is compiled?` | 编译器正在运行项目时为真。 |
| `is Bilup?` | 在 Bilup 里始终为真。 |

`is compiled?` 和 `is Bilup?` 是参数报告积木，而不是独立的积木区积木；两者都在 Bilup 分类的顶部。

## 素材

**素材** 分类（`#6E7A8A`）与项目自定义的素材库配合，并添加一个 **管理素材（Manage assets）** 按钮。原版模式下隐藏。

- `load asset (name) as (costume)`、`unload asset (name)`、`unload all assets`
- `(text) of asset (name)`、`byte (1) of asset (name)`、`asset (name) (exists)?`
- `set asset (name) to (Hello!) as (text)`、`delete asset (name)`、`all asset names`、`assets in folder (folder)`

属性菜单提供 `text`、`data URI`、`base64`、`URL`、`size`、`format` 和 `folder`；写入积木接受 `text`、`base64` 或 `URL`。

## 示例

**右键菜单。** 在 `when this sprite clicked` 里用 `if <(2) mouse button down?> then` 打开上下文菜单，这是 `mouse down?` 单独做不到的。

**按键显示。** 在 `forever` 循环里用 `join (Last key: ) (last key pressed)` 显示玩家最近碰的键，不用逐个检查每个键。

## 另请参阅

- [积木概览](/blocks/overview)
- [Bilup 积木扩展](/extensions/bilup-blocks)
- [扩展概览](/extensions/overview)
- [禁用编译器](/advanced/disable-compiler)
