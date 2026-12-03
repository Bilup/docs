---
title: Git 版本控制
sidebar_position: 22
---

Bilup 在编辑器内提供 Git 版本控制。它提交项目的快照、保留可读的历史、支持分支和合并，并可以推送到远程仓库。该实现在浏览器中运行：**isomorphic-git** 执行 Git 操作，**lightning-fs** 提供文件系统。无需安装任何东西。

仓库保存项目的文本表示、其提交历史和一个可选的 `README.md`。它存在于浏览器存储中，并可以随 `.sb3` 文件一起移动。

## 打开版本控制

打开 **工具（Tools）→ Git**。**版本控制（Version Control）** 窗口有一个侧边栏，包含这些视图：

| 视图 | 用途 |
| --- | --- |
| **更改（Changes）** | 暂存文件、选择提交类型、写消息、提交，或撤销上一次提交。 |
| **历史（History）** | 浏览提交及其分支图、还原某个提交，或把它下载为 `.sb3`。 |
| **分支（Branches）** | 创建、切换和删除分支；预览并应用合并。 |
| **差异（Diff）** | 对照上一次提交读取工作树中的更改。 |
| **远程（Remote）** | 添加远程、推送、拉取、抓取、克隆另一个仓库，以及导入或导出仓库配置。 |
| **自述文件（Readme）** | 编辑存储在仓库中的 README。 |

如果项目没有仓库，窗口会提供 **初始化仓库（Initialize repository）**，或一个按 URL 克隆现有项目的字段。

**远程** 视图在桌面应用中隐藏。

## 提交更改

**更改** 视图列出工作树。文件可以单独或一次性全部暂存和取消暂存。在消息框上方，**提交类型（Commit type）** 提供新功能（New feature）、错误修复（Bug fix）、文档（Documentation）、代码风格（Code style）、重构（Refactor）、性能（Performance）、测试（Tests）、构建系统（Build system）、持续集成（Continuous integration）、杂项（Chore）和还原（Revert）。写一条消息并选择 **提交（Commit）**。

**撤销上一次提交（Undo last commit）** 反转最近的提交。视图底部的 **危险区域（Danger zone）** 可以完全删除仓库。

## 历史和差异

**历史** 列出提交及其消息和分支图。选择某个提交会显示其作者、提交者、日期、父提交、分支和更改的文件。从那里你可以 **还原此提交（Restore this commit）** 或 **下载为 .sb3（Download as .sb3）**。

**差异** 把工作树与上一次提交对比。Bilup 对比的是项目的文本表示（Fractch 树）而不是原始 JSON，因此脚本的更改会以可读的新增和删除行显示。

## 分支和合并

**分支** 显示当前分支、本地分支和已抓取的远程分支。你可以创建分支，并切换或删除现有分支。在你拉取或推送之前，远程分支是只读的。

要合并工作，在 **合并来源…（Merge from…）** 下选择一个分支并点击 **预览（Preview）**。如果合并有冲突，窗口会列出每个冲突文件并要求你选择 **我方（Ours）** 或 **对方（Theirs）**，然后 **应用合并（Apply merge）**。对于需要手工编辑的冲突，**在编辑器中解决（Resolve in editor）** 会带着冲突标记打开文件。

## 远程

**远程** 管理普通的 Git 远程。添加名称和 URL，选择一个服务（GitHub、GitLab、Gitee 或其他（Other）），并在远程需要认证时提供 **个人访问令牌（Personal access token (PAT)）**。来自[版本控制设置](/editor/settings)的作者名称被用作私有仓库的用户名；如果为空，Bilup 使用 GitHub 风格的 `x-access-token` 占位符。

从同一个视图你可以：

- **推送（Push）** 一个分支并将其设为上游。
- **拉取（Pull）** 到当前分支。
- **抓取（Fetch）** 远程分支和标签而不更改项目。
- **克隆另一个仓库（Clone another repository）** 到编辑器中，替换当前项目。
- **导出配置（Export config）** 或 **导入配置（Import config）**，以便在仓库之间重用远程、作者和默认分支。

### Bilup 账户 Git

Bilup 账户 Git（Bilup Accounts Git）是托管选项。仓库位于 **git.bilup.org**，一个为 Bilup 运营的 Gitea 实例。使用 [Bilup 账户](/getting-started/introduction)登录以创建仓库、推送当前项目，并克隆公共或私有仓库。同一个账户提供你的身份，因此你不需要为这个主机单独准备 GitHub 令牌。

在 **远程** 视图中使用来自 git.bilup.org 的仓库 URL。对于私有仓库，请保持设置作者名称，因为 Bilup 在认证时把它用作 HTTP 用户名。

## README

**自述文件** 编辑 `README.md`，它与仓库一起提交。当仓库被嵌入时，它会随项目一起克隆和移动。

## 项目内的仓库

仓库在你工作时保存在浏览器中。要把它带进 `.sb3`，请在 **设置（Settings）→ 实验性（Experimental）** 中打开 **保存时嵌入 Git 仓库（Embed Git Repository on Save）**。然后 Bilup 把 Fractch 树和 `.git` 打包到归档内的 `.bilup-git/` 文件夹中。

关闭该选项时，保存会写入普通项目文件。保存的文件没有仓库，保存可以直接流式写入磁盘，而不必在内存中构建整个归档。

## 用 Git 代替实时编辑

Git 是异步工作的正确工具：人们分别编辑、提交，之后再合并分支。要在同一时刻编辑同一个项目，请使用[实时协作](/editor/collaboration)。

## 另请参阅

- [项目管理](/editor/project-management)
- [还原点](/editor/restore-points)
- [实时协作](/editor/collaboration)
- [设置](/editor/settings)
