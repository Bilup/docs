---
title: 未共享项目
sidebar_position: 5
---

# 未共享项目

Scratch 上未共享的项目无法在 Bilup 里通过 ID 打开。运行时向 Scratch 请求项目数据，Scratch 拒绝，于是 Bilup 报告说该项目大概未共享。这是 Scratch 的限制，不是 Bilup 的设置。

:::warning
除了 scratch.mit.edu 以外的任何网站，只要向你索要 Scratch 密码，都是诈骗，即使它承诺能打开你的未共享项目。没有正当的例外。在那里输入密码等于把账号交出去。
:::

查找失败时，编辑器也会显示这条消息：

> 未共享的项目已不再可见。

它还补充：*"如果项目是最近共享的，这条消息可能会在几分钟内错误地出现。"* 如果你刚共享了项目，先等一会儿，再断定它坏了。

## 为什么会这样

对于没有 **project token** 的匿名请求，Scratch 不提供项目数据。对于已共享的项目，Bilup 可以查询项目的元数据并从中读出令牌，然后用该令牌加载项目文件。对于未共享的项目，元数据查询失败，所以既没有令牌也没有数据。

在同一个浏览器里登录 Scratch 也没有帮助。Bilup 运行在 `com.bilup.org` 上，而不是 `scratch.mit.edu`；它拿不到你的 Scratch Cookie，也不会索要你的密码。唯一能为未共享项目取得令牌的一方是 Scratch 自己，而且是给项目所有者的。

这是刻意的。在令牌出现之前，未共享的项目实际上对所有知道它 ID 的人都是公开的，这泄漏了大量未完成的和私人的作品。

## 那该怎么办

**打开你自己的文件。** 在 Scratch 编辑器里用**文件 → 保存到你的电脑（File → Save to your computer）**下载 `.sb3`，然后在 Bilup 里用**文件 → 从你的电脑中上传（File → Load from your computer）**打开它。在 Bilup 里工作，准备好后再把结果上传回 Scratch。保留一份文件副本；浏览器标签页不是备份。

**共享项目。** 分享未完成的作品是允许的。一旦共享，正常的 ID 查询就能工作，项目也能在 Bilup 中打开。

**不用 Scratch 也能协作。** Bilup 内置[实时协作](/editor/collaboration)，它不依赖 Scratch 账号或项目 ID。它仍是 alpha，所以要保留还原点。

**嵌入或打包。** 先共享项目，或者下载 `.sb3` 并用 [Packager](/packager/overview)构建一个[可以嵌入](/packager/embedding)的独立文件。未共享的项目无法按 ID 嵌入，因为嵌入播放器用的是同一套查询。

## 唯一的例外：你已经拥有的令牌

Bilup 接受 URL 中的项目令牌：

```
https://com.bilup.org/123456789?token=abcdef
```

如果你持有该项目的有效令牌，这就是提供它的方式。Bilup 无法替你为未共享的项目取得令牌，也不会向 Scratch 索要你的凭据。不要把令牌粘进你要分享的链接；在有效期内它会授予对项目的访问权。

## 给工具开发者

Bilup 按 ID 加载项目时使用的顺序是：

1. 通过公开镜像查询该 ID 的元数据。Bilup 先试 `https://trampoline.turbowarp.org/api/projects/<id>`，失败时回退到 `https://trampoline.turbowarp.xyz/api/projects/<id>`。
2. 从响应中读取 `project_token`。
3. 带上该令牌从项目主机抓取项目数据，例如 `https://projects.scratch.mit.edu/<id>?token=<token>`。

如果第 1 步返回 404，Bilup 把该项目视为未共享并停止。它不会退回到未认证的下载，因为没有什么可下载的。

浏览器工具必须能读取这两个响应。如果镜像或主机不允许跨源读取，即使服务器应答了，浏览器也会拦住响应；那是 [CORS](/advanced/cors)，与共享是两回事。服务端工具不受 CORS 约束，可以直接调用这些端点。

## 另请参阅

- [协作](/editor/collaboration)
- [嵌入](/advanced/embedding)
- [Bilup Packager](/packager/overview)
- [CORS](/advanced/cors)
