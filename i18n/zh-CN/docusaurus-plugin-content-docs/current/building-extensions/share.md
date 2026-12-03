---
title: 分享你的扩展
sidebar_position: 13
---

# 分享你的扩展

要分享一个扩展，你得有个地方托管它。

如果你只想在自己的项目里用自己写的扩展，并且通过[打包器](/packager/overview)分发出去，那你不需要托管或提交任何东西。打包器总会在导出的项目里以非沙箱方式捆绑并运行扩展。

## 沙箱扩展

[沙箱扩展](/building-extensions/sandbox)可以托管在任何通过 HTTPS 提供静态文件的地方。[GitHub Pages](https://pages.github.com/) 就是个常见选择。注意 GitHub 的 `raw.githubusercontent.com` 链接**不能**当作扩展 URL；请改用 GitHub Pages（或其他静态主机）。

它到了公开的 HTTPS URL 之后，在编辑器里用“添加扩展”、“自定义扩展”加上那个 URL 来加载，或者用 `?extension=<url>` 自动加载。

## 非沙箱扩展

[非沙箱扩展](/building-extensions/unsandboxed)只有在受信任的源上才会自动以非沙箱方式运行（信任前缀见[非沙箱那一页](/building-extensions/unsandboxed)）。既然那些扩展库域名不归你管，实际可行的选择是：

- **自己托管，让用户主动选择信任。** 像上面那样把它放在任何公开的 HTTPS URL 上。有人加载那个 URL 时，Bilup 会以沙箱方式加载它，除非他们明确选择信任，所以要把这一步写进给你的用户的说明里。
- **把它放进 Bilup 扩展库。** 扩展库在 [extensions.bilup.org](https://extensions.bilup.org)，从这个源提供的扩展会自动以非沙箱方式运行。扩展库的仓库（Bilup 源码树里的 `extensions/`）包含站点本身、`extensions/extensions.json` 注册表以及必需的文件头；规则和提交方式见[提交扩展](/extensions/push-rules)。

## 下一步

[收尾](/building-extensions/wrapping-up)。
