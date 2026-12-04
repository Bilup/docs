---
title: LEGO BOOST
sidebar_position: 14
---

# LEGO BOOST

**LEGO BOOST**扩展控制 LEGO BOOST 移动集线器：它的马达、颜色传感器、倾斜传感器和内置灯。这个扩展捆绑在编辑器中，保持与 Scratch 相同的 ID 和积木文字。

从**添加扩展**加载它并选择 **LEGO BOOST**。

## 要求

集线器通过蓝牙连接，由 Scratch Link 助手桥接。你需要：

- 一台已开启蓝牙的电脑，以及支持蓝牙的浏览器。
- 已安装并正在运行的 **Scratch Link**。
- 一个已充电、并接好马达、颜色传感器和倾斜传感器的 BOOST 移动集线器。

加载扩展会打开连接对话框。BOOST 会自动扫描：打开集线器、按它的按钮，找到后它就会出现在对话框里。如果没有检测到集线器，对话框提供**重试**和**更新我的设备**。

## 马达

马达积木使用一个马达菜单，包含 **A**、**B**、**C**、**D**，外加两个组合选项：**AB**（两个驱动马达一起）和 **ABCD**（所有端口）。位置报告积木只接受单个端口。

| 积木 | 作用 |
| --- | --- |
| `turn motor [MOTOR] for [TIME] seconds` | 让马达运行一段时长 |
| `turn motor [MOTOR] for [ROTATIONS] rotations` | 让马达转指定的圈数 |
| `turn motor [MOTOR] on` | 启动马达并让它一直转 |
| `turn motor [MOTOR] off` | 停住马达 |
| `set motor [MOTOR] speed to [POWER] %` | 设置速度，0–100 |
| `set motor [MOTOR] direction [DIRECTION]` | **this way**、**that way** 或 **reverse** |
| `motor [MOTOR] position` | 单个马达的旋转位置 |

## 传感器与灯光

| 积木 | 类型 | 作用 |
| --- | --- | --- |
| `when [COLOR] brick seen` | 帽子积木 | 颜色传感器看到某色积木时运行 |
| `seeing [COLOR] brick?` | 布尔积木 | 那个颜色在视野中时为真 |
| `when tilted [DIRECTION]` | 帽子积木 | 集线器朝 **up**、**down**、**left**、**right** 或 **any** 倾斜时运行 |
| `tilt angle [DIRECTION]` | 报告积木 | 某个方向的倾斜角 |
| `set light color to [HUE]` | 命令积木 | 设置集线器灯的颜色，0–360 |

颜色菜单包含 **red**、**blue**、**green**、**yellow**、**white**、**black** 和 **any color**。光线条件会影响传感器：阴影里的彩色积木可能读成黑色，明亮的反光可能读成白色。

## 提示

- 方向会一直保持到你改变它；*turn motor on* 积木使用的是最后设置的方向和速度。
- 在地毯或斜坡上，按圈数的积木比按时长的积木更可重复，因为它在固定的圈数后停下。
- 驱动用 **AB**，手臂和附件用单个端口。
- 集线器的灯由色相控制。设置色相改变的是颜色，不是亮度。
- 用完从状态按钮断开，否则集线器会一直连着那个编辑器标签页。

## 安全使用

这个扩展只与已配对的集线器交换命令和传感器读数。它不读取文件或屏幕。蓝牙配对由 Scratch Link 和操作系统处理。运行驱动脚本前，把模型放在地板或桌面上，并留出移动空间。

## 另请参阅

- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [扩展概览](/extensions/overview)
