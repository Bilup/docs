---
title: 运动积木
sidebar_position: 2
---

运动积木移动和旋转角色。它们对舞台没有作用，所以选中舞台时，积木区显示的是「已选中舞台：没有运动积木」的提示，而不是这些积木。坐标沿用 Scratch 的约定：x 从左（负）到右（正），y 从下（负）到上（正），0,0 是舞台中心。

## 积木

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `move (10) steps` | 堆叠 | 朝当前方向前进。负值后退。 |
| `turn right (15) degrees` | 堆叠 | 顺时针旋转。 |
| `turn left (15) degrees` | 堆叠 | 逆时针旋转。 |
| `go to (mouse-pointer)` | 堆叠 | 菜单：`mouse-pointer`、`random position` 或任意角色。 |
| `go to x: (0) y: (0)` | 堆叠 | 跳到精确位置。 |
| `glide (1) secs to (mouse-pointer)` | 堆叠 | 菜单和 `go to` 相同，但在时间里插值。 |
| `glide (1) secs to x: (0) y: (0)` | 堆叠 | 插值到某个位置。时长为 0 时瞬间跳过去。 |
| `point in direction (90)` | 堆叠 | 90 是右，0 是上，-90 是左，180 是下。 |
| `point towards (mouse-pointer)` | 堆叠 | 菜单：`mouse-pointer`、`random direction` 或任意角色。 |
| `point towards x: (0) y: (0)` | 堆叠 | 朝向一个坐标而不是某个目标。仅 Bilup。 |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | 堆叠 | 从一个坐标朝向另一个坐标。仅 Bilup。 |
| `change x by (10)` / `set x to (0)` | 堆叠 | 调整或设置水平位置。 |
| `change y by (10)` / `set y to (0)` | 堆叠 | 调整或设置垂直位置。 |
| `if on edge, bounce` | 堆叠 | 角色碰到舞台边缘时反转方向。 |
| `set rotation style (left-right)` | 堆叠 | 菜单：`left-right`、`don't rotate`、`all around`。 |
| `x position` / `y position` | 报告 | 当前坐标。 |
| `direction` | 报告 | 当前方向，单位为度。 |

`go to`、`glide to` 和 `point towards` 会按名字列出其他所有角色，所以角色可以跟随目标而不必知道它的坐标。

## 示例

**方向键移动。** 在 `forever` 循环里放四个 `if <key ... pressed?>` 判断，每个运行 `change x by (5)` 或 `change y by (5)`。这样两个轴都能移动，而不改变角色的方向。

**平滑的摄像机跟随。** 在 `forever` 循环里，`glide (0.2) secs to (Player)` 让摄像机角色跟在移动目标附近，同时把突然的跳动抹平。

**没有目标的瞄准。** `point towards x: (MouseX) y: (MouseY)` 接收两个侦测报告积木，所以炮塔可以瞄准指针，即使指针不是角色。带 `from` 的变体让一个角色朝向另一个角色的坐标，而不必改变脚本属于哪个角色。

## 另请参阅

- [舞台](/editor/stage)，了解舞台尺寸和坐标
- [角色](/editor/sprites)
- [侦测积木](/blocks/sensing)，用于读取其他角色的位置
- [Bilup 额外积木](/blocks/bilup-extras)
