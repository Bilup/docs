---
title: 声音积木
sidebar_position: 4
---

声音积木播放挂在角色或舞台上的声音，并控制音量和音频效果。在[声音标签页](/editor/sounds)里添加和编辑声音。播放音符、鼓点和速度是另一组积木，位于 [Music 扩展](/extensions/music)。

## 积木

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `play sound (Meow) until done` | 堆叠 | 等声音播完，下一块积木才运行。 |
| `start sound (Meow)` | 堆叠 | 启动声音并立即继续。 |
| `stop all sounds` | 堆叠 | 停止项目里每个角色和舞台上的所有声音。 |
| `change (pitch) effect by (10)` | 堆叠 | 菜单：`pitch`、`pan left/right`。 |
| `set (pitch) effect to (100)` | 堆叠 | 把效果设为绝对值。 |
| `clear sound effects` | 堆叠 | 把音调和左右平衡重置为 0。 |
| `change volume by (-10)` | 堆叠 | 调整这个目标的音量。 |
| `set volume to (100) %` | 堆叠 | 设置音量，限制在 0-100。 |
| `volume` | 报告 | 当前音量，以百分比表示。 |

声音菜单按名字列出目标自己的声音；输入编号则按它在列表中的位置播放。音调默认限制在 -360 到 360，左右平衡限制在 -100 到 100。打开 **移除杂项限制（Remove Miscellaneous Limits）** 后，音调可以达到 -1000 到 1000。

声音效果属于目标，所以克隆体开始时会复制父级的音调和左右平衡，之后各自独立变化。项目停止时音量和效果会重置，按下停止标志也会停掉所有还在播放的声音。

## 示例

**点击反馈。** 在 `when this sprite clicked` 脚本开头放 `play sound (Pop) until done`，在脚本其余部分运行前给出听得见的确认。`start sound (Pop)` 做同样的事但不等待，适合快速连点。

**音乐淡出。** `repeat (10)` 里放 `change volume by (-10)` 和 `wait (0.1) seconds`，音量会一步步降下来；后面接 `stop all sounds` 干净收尾。

**左右扫过。** `set (pan left/right) effect to (-100)` 之后，在 `repeat (20)` 里放 `change (pan left/right) effect by (10)` 和 `wait (0.05) seconds`，能让循环播放的声音扫过立体声声场。

## 另请参阅

- [声音标签页](/editor/sounds)
- [Music 扩展](/extensions/music)
- [移除杂项限制](/advanced/remove-limits)，了解更大的效果范围
