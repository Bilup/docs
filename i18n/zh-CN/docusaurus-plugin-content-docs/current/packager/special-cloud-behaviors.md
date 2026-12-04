---
title: 特殊云行为
sidebar_position: 5
slug: /packager/special-cloud-behaviors
---

# 特殊云行为

:::info
这是 [Bilup 打包器](/packager/overview) 的一个选项。
:::

特殊云行为给少数保留的[云变量](/advanced/cloud-variables)名称赋予项目之外的含义：它们读取页面、导航、设置用户名或运行代码。该功能与 HTMLifier 的思路相同。在打包器的云变量区域用 `cloudVariables.specialCloudBehaviors` 开启它。

要使用其中一个，就用表格中的确切名称创建一个普通云变量。`☁` 前缀是名称的一部分；对于 `☁ url`，变量名就是字面上的 `☁ url`。

启用该选项后，每个保留名称都会被路由到打包器的提供器，而不是网络和本地存储提供器。因此这些名称从不被同步或存储，也不计入普通云流量。

## 只读

| 名称 | 值 |
| --- | --- |
| `☁ url` | 页面 URL，在项目启动时写入一次。向它写入不会有任何效果。 |
| `☁ pasted` | 用户粘贴到页面上的文本（`paste` 事件）。 |

## 动作

| 名称 | 设置后的效果 |
| --- | --- |
| `☁ redirect` | 把当前标签页导航到该值 |
| `☁ open link` | 在新标签页中打开该值 |
| `☁ username` | 改变侦测「用户名」积木返回的名称 |
| `☁ set clipboard` | 把该值复制到剪贴板 |
| `☁ room id` | 改变用于云同步的项目 ID |

实际中重要的细节：

- 两个导航变量只接受 `http:`、`https:`、`data:`、`file:` 和 `mailto:` URL。其他一律忽略。`data:` URL 会在新标签页中打开，因为浏览器阻止顶层导航到 `data:`。`mailto:` URL 会在当前标签页中打开，因为在新标签页中打开会留下一个空标签页。
- `☁ open link` 使用 `window.open`，所以弹出窗口拦截器可能静默丢弃它。如果浏览器很严格，请从项目中的点击或按键触发它。
- `☁ set clipboard` 调用 `navigator.clipboard.writeText`。剪贴板写入需要权限和安全上下文；失败不会回报给项目。
- `☁ room id` 把新的同步 ID 构造成 `<original project id>-<value>`。把它设为空字符串会恢复原始 ID。只有得到相同结果的 ID 的玩家才能互相看到，这使它成为一个不需要额外变量的房间选择器。重新连接需要一点时间，本地存储的云值不受影响。

## 运行代码

### ☁ eval

:::warning
`☁ eval` 需要单独的 **unsafe** 选项（`cloudVariables.unsafeCloudBehaviors`）。不安全行为在项目沙盒之外运行任意 JavaScript。取决于环境，这会给项目对机器的完全控制权，包括安装恶意软件。除非你信任该项目并且需要该功能，否则请保持关闭。
:::

设置 `☁ eval` 会用 `eval` 把该值作为 JavaScript 运行。结果写入 `☁ eval output`；异常或拒绝写入 `☁ eval error`。非原始值会被转换成字符串。如果代码返回 Promise，最终的值或拒绝会在它完成时写入，所以输出可能不会在同一帧出现。

## 另请参阅

- [云变量](/advanced/cloud-variables)
- [打包器概览](/packager/overview)
