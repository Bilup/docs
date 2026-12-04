---
title: 扩展概览
sidebar_position: 1
---

# 扩展概览

扩展添加不属于核心分类的积木。加载后，扩展作为自己的分类出现在积木区底部。有些扩展只添加积木；另一些会连接摄像头、蓝牙硬件或互联网上的服务器。

## 添加扩展

打开扩展库有三种方式：

- 点击**添加扩展**，即积木区下方的加号按钮。
- 按 **Ctrl+.**（该快捷键在[键盘快捷键](/editor/shortcuts)中列为*打开扩展库*）。
- 使用[菜单栏](/editor/menu-bar)中的**工具 → 添加扩展**。

库打开时先显示内置扩展，然后是一条分隔线，接着是 Bilup 扩展库卡片和来自该库的扩展。用搜索框和左侧的标签列表筛选。对勾表示你已经加载的扩展；再次点击它会切换到该分类，而不是重新加载。

如果你用**隐藏扩展按钮**设置隐藏了这个按钮，键盘快捷键和工具菜单仍然可用。

扩展保存在项目中，而不是你的浏览器里。保存的项目会记录扩展 ID，对于从 URL 加载的扩展还会记录这些 URL。只要扩展仍然可用，任何打开这个项目的人都会得到相同的分类。

## 内置、扩展库与自定义

| 类型 | 来源 | 沙箱 |
| --- | --- | --- |
| 内置 | 捆绑在编辑器中；可离线加载 | 作为受信任代码运行 |
| 扩展库 | 从 [extensions.bilup.org](https://extensions.bilup.org/) 实时列出；首次使用时下载 `.js` | 非沙箱，因为扩展库是受信任来源 |
| 自定义 | 你提供的 URL、`.js` 文件或粘贴的源码 | 由你选择，但有限制；见[自定义扩展](/extensions/custom-extension) |

库中的 **Bilup 扩展库**（Bilup Gallery）卡片会打开扩展库网站，你可以在那里浏览、搜索并阅读每个扩展的页面。同一个扩展库也能在编辑器内浏览，所以你不必离开项目。**自定义扩展库**（Custom Gallery）条目则不同：它通过指向一个 JSON 索引来添加整个扩展库，例如某个学校自己的收藏。

## 内置列表

| 库条目 | ID | 说明 |
| --- | --- | --- |
| [Bilup 积木](/extensions/bilup-blocks) | `tw` | 两个工具积木；与 Scratch 不兼容 |
| [补丁](/extensions/patching) | `patching` | 运行 JavaScript；与 Scratch 不兼容 |
| [自定义扩展](/extensions/custom-extension) | `custom_extension` | 从 URL、文件或源码加载扩展 |
| 自定义扩展库 | `custom_extension_gallery` | 通过 URL 或本地 JSON 文件添加一个扩展库 |
| [音乐](/extensions/music) | `music` | 乐器、鼓、速度 |
| [画笔](/extensions/pen) | `pen` | 绘制、盖图章、打印文本 |
| [视频侦测](/extensions/video-sensing) | `videoSensing` | 摄像头运动 |
| [人脸感知](/extensions/face-sensing) | `faceSensing` | 从扩展库下载；摄像头人脸跟踪 |
| [文字朗读](/extensions/text-to-speech) | `text2speech` | 需要互联网 |
| [翻译](/extensions/translate) | `translate` | 需要互联网 |
| [Makey Makey](/extensions/makey-makey) | `makeymakey` | 键盘式输入 |
| [micro:bit](/extensions/micro-bit) | `microbit` | 蓝牙和 Scratch Link |
| [LEGO MINDSTORMS EV3](/extensions/ev3) | `ev3` | 蓝牙和 Scratch Link |
| [LEGO BOOST](/extensions/boost) | `boost` | 蓝牙和 Scratch Link |
| [LEGO Education WeDo 2.0](/extensions/wedo2) | `wedo2` | 蓝牙和 Scratch Link |
| [Go Direct 力和加速度](/extensions/force-and-acceleration) | `gdxfor` | 蓝牙和 Scratch Link |

## 权限与硬件

硬件扩展在你加载时会打开连接对话框，并在自己的分类里保留一个状态按钮，方便你以后重新连接或断开。它们需要三样东西：兼容的浏览器、已开启的蓝牙、以及已安装并正在运行的 Scratch Link 助手。如果缺少 Scratch Link 或蓝牙已关闭，对话框会直接说明，而不是去扫描。WeDo 2.0 和 BOOST 会自动扫描；其他设备需要你从列表中选择。

摄像头扩展会向你的浏览器请求摄像头权限。浏览器按站点记住答案，所以被阻止的摄像头会一直失败，直到你修改该站点的权限。视频侦测在脚本打开视频时打开摄像头，人脸感知使用同一条摄像头管线。

文字朗读和翻译每次使用都会调用在线服务。它们无需网络连接即可加载，但离线时不产生语音或翻译。

## 与 Scratch 的兼容性

Bilup 积木、补丁、扩展库中的扩展和自定义扩展被标记为与 Scratch 不兼容。在启用其中任何一个之前，Bilup 会让你确认，因为使用它的项目无法上传到 Scratch 网站。

内置列表中的其他所有扩展都使用与 Scratch 相同的扩展 ID、积木 opcode 和参数名，所以使用它们的项目仍能在 Scratch 中打开。如果你需要这个保证，也请避开[画笔](/extensions/pen)页面上介绍的 Bilup 专有画笔积木。

## 编写你自己的扩展

扩展用 JavaScript 编写。先从[自定义扩展简介](/building-extensions/introduction)开始，再读[沙箱](/building-extensions/sandbox)和[非沙箱](/building-extensions/unsandboxed)，然后决定你的扩展该怎么加载。想跟着一个从空文件做到合并拉取请求的完整例子走一遍，请看[为扩展库编写扩展](/extensions/writing-extensions/overview)。要在扩展库中发布扩展，请遵循[提交扩展](/extensions/push-rules)。
