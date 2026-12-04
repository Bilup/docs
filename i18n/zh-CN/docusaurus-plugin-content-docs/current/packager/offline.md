---
title: 离线打包器
sidebar_position: 6
slug: /packager/offline
---

# 离线打包器

[Bilup 打包器](/packager/overview) 完全在你的浏览器中运行，也有几种方式可以在没有网络连接的情况下运行它，这在网络封锁 `com.bilup.org` 或你离线时很有用。

大型运行时资源（用于原生构建的 Electron、NW.js 和 WKWebView 可执行文件）**不会**捆绑进打包器。某个输出格式需要它们时会单独下载，打包器在首次下载后缓存它们，所以你只会获取每个一次。即使在 `com.bilup.org` 被封锁的地方，这些下载通常仍能工作。

## 独立 HTML 构建

要完全离线使用，请下载打包器本身的独立副本：

1. 前往 [github.com/Bilup/packager/releases](https://github.com/Bilup/packager/releases)。
2. 在最新版本的 Assets 下，下载独立 HTML 文件（文件名包含 `standalone`）。
3. 在浏览器中打开那个 HTML 文件。

这个文件没有更新检查器，所以想要更新时请自己查看更新的版本。

## 可安装的 Web 应用

[packager.bilup.org](https://packager.bilup.org/) 是一个 Web 应用，在你加载一次之后会尽量继续离线工作。这是实验性的，所以不要为重要的事情依赖它；要保证离线可用，请优先使用独立 HTML 构建。

## 另请参阅

- [打包器概览](/packager/overview)
