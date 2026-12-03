---
title: 运算积木
sidebar_position: 8
---

运算积木做数学、比较值、组合逻辑。它们全是报告积木或布尔积木，所以插进其他积木的槽位而不是单独存在。文本处理放在单独的 **字符串（Strings）** 分类里（青色，`#00A6A6`），它的积木也列在下面。

## 数学

| 积木 | 说明 |
| --- | --- |
| `( ) + ( )`, `-`, `*`, `/` | 基本算术。点击积木上的箭头可以增加输入；最多允许 20 个。 |
| `min` / `max` | 返回最小或最大的输入。可扩展，所以接受两个或更多输入。 |
| `clamp (50) between (0) and (100)` | 把值限制在一个范围内。仅 Bilup。 |
| `pick random (1) to (10)` | 范围内的随机值。输入是整数时结果也是整数。 |
| `( ) mod ( )` | 用向下取整除法的余数，所以结果与除数同号。可扩展。 |
| `round ( )` | 四舍五入到最近的整数。 |
| `(abs) of ( )` | 菜单：`abs`、`floor`、`ceiling`、`sqrt`、`sin`、`cos`、`tan`、`asin`、`acos`、`atan`、`ln`、`log`、`e ^`、`10 ^`。三角函数按角度计算。 |
| `pi` | 报告 3.14159... |

除法从不报错：除以零得到 `Infinity` 或 `NaN`。

## 比较与逻辑

| 积木 | 说明 |
| --- | --- |
| `( ) < ( )`, `( ) = ( )`, `( ) > ( )` | 比较两个值。文本比较不区分大小写；数字字符串按数字比较。 |
| `( ) and ( )`, `( ) or ( )` | 组合布尔值。两者都能扩展到两个以上输入。 |
| `not ( )` | 反转布尔值。 |

## 字符串

| 积木 | 说明 |
| --- | --- |
| `join (apple) (banana)` | 连接值。可扩展到两个以上输入。 |
| `letter (1) of (apple)` | 按位置取一个字符。位置越界返回空字符串。 |
| `length of (apple)` | 字符数。 |
| `(apple) contains (a)?` | 第二个值出现在第一个值里时为真。不区分大小写。 |
| `letters (2) to (4) of (Hello world!)` | 两个位置之间的子串，含两端。仅 Bilup。 |
| `index of (a) in (apple)` | 第一个匹配的位置，或者 0。不区分大小写。仅 Bilup。 |
| `replace (world) in (Hello world!) with (fellow Scratchers)` | 替换每一处匹配。不区分大小写。仅 Bilup。 |
| `repeat (apple) (3) times` | 把文本重复若干次。仅 Bilup。 |
| `convert (apple) to (UPPERCASE)` | 菜单：`lowercase`、`UPPERCASE`。仅 Bilup。 |
| `trim (  apple  )` | 去掉前导和尾随空白。仅 Bilup。 |
| `newline` | 报告一个换行字符，用于拼接多行文本。仅 Bilup。 |

只属于 Bilup 的字符串积木在打开 **仅限原版兼容积木（Vanilla Compatible Blocks Only）** 时隐藏。`join`、`letter of`、`length` 和 `contains` 会保留，因为 Scratch 有对应的积木。

## 示例

**限制血量。** `set (health) to (clamp ((health) - (damage)) between (0) and (100))` 用一块积木把值保持在范围内，而不是两个嵌套的 `if` 判断。

**格式化分数。** `join (Score: ) (score)` 为 `say` 积木拼出标签。给 `join` 加第三个输入，文本就能变长，不用第二块积木。

**到中心的距离。** `(sqrt) of (((x position) * (x position)) + ((y position) * (y position)))` 给出到 0,0 的直线距离，适合径向菜单和接近效果。

**检查词语。** `if <(answer) contains (yes)> then` 能接受 `yes`、`Yes` 和 `YES`，因为 `contains` 忽略大小写。

## 另请参阅

- [变量和列表](/blocks/variables)
- [侦测积木](/blocks/sensing)
- [Bilup 额外积木](/blocks/bilup-extras)
