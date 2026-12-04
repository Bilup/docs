---
title: 变量和列表
sidebar_position: 9
---

变量分类装两种存储：变量，每个保存一个值；列表，按顺序保存许多值。积木区的分类名是 **变量**；内部这些积木是 `data_` opcode。用分类顶部的 **建立一个变量（Make a Variable）** 和 **建立一个列表（Make a List）** 创建存储，或者在[变量管理器](/editor/variable-manager)里批量编辑。

变量或列表要么是**适用于所有角色**（全局，所有角色和舞台共享），要么是**仅适用于当前角色**（只属于一个角色，并复制到它的每个克隆体）。云变量总是全局的。

## 变量

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `(variable)` | 报告 | 当前值。在积木区勾选它的复选框，舞台上会显示监视器。 |
| `set (variable) to (0)` | 堆叠 | 存一个值。 |
| `change (variable) by (1)` | 堆叠 | 加一个数字，把当前值当作数字处理。 |
| `show variable (variable)` | 堆叠 | 显示舞台监视器。 |
| `hide variable (variable)` | 堆叠 | 隐藏舞台监视器。 |

## 列表

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `(list)` | 报告 | 所有项目连接成一个字符串：项目之间用空格，或者每个项目都是单字符时什么都不加。 |
| `add (thing) to (list)` | 堆叠 | 追加一项。 |
| `delete (1) of (list)` | 堆叠 | 按位置删除一项。菜单还提供 `last` 和 `all`。 |
| `delete all of (list)` | 堆叠 | 清空列表。 |
| `insert (thing) at (1) of (list)` | 堆叠 | 插在某个位置之前，后面的项往下移。 |
| `replace item (1) of (list) with (thing)` | 堆叠 | 覆盖一项。 |
| `item (1) of (list)` | 报告 | 读取一项。位置越界返回空字符串。 |
| `item # of (thing) in (list)` | 报告 | 第一个匹配的位置，或者 0。 |
| `length of (list)` | 报告 | 项目数。 |
| `(list) contains (thing)?` | 布尔 | 项目存在时为真。 |
| `show list (list)` / `hide list (list)` | 堆叠 | 显示或隐藏列表监视器。 |

列表下标从 1 开始。匹配默认宽松：`123` 和 `"123"` 算同一项。[设置](/editor/settings)里的 **区分大小写的列表（Case Sensitive Lists）** 会让 `contains` 和 `item # of` 改为比较精确文本。

## 示例

**分数和最高分。** 碰撞脚本里 `change (score) by (10)`，然后 `if <(score) > (high score)> then set (high score) to (score)`。两个变量都是全局的，所以游戏结束的角色也能读到它们。

**敌人队列。** `add (enemy type) to (queue)` 填充列表；`item (1) of (queue)` 读下一个，`delete (1) of (queue)` 删掉它。这样不用额外的变量就能实现先进先出。

**洗牌。** 用卡牌名称填满列表，然后用 `repeat (length of (cards))` 配合 `pick random (1) to (length of (cards))` 交换项目。在 `for each` 循环里用 `item (i) of (cards)` 读取，就按新的顺序发牌。

**云计数器。** 云变量每次被设置都会更新到服务器，所以 `change (global score) by (1)` 对连到同一个云服务器的每个玩家都可见。见[云变量](/advanced/cloud-variables)。

## 另请参阅

- [变量管理器](/editor/variable-manager)
- [云变量](/advanced/cloud-variables)
- [运算积木](/blocks/operators)，用于处理值
- [Bilup 额外积木](/blocks/bilup-extras)
