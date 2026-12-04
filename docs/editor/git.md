---
title: Git version control
sidebar_position: 22
---

Bilup has Git version control inside the editor. It commits snapshots of your project, keeps a readable history, supports branches and merges, and can push to a remote repository. The implementation runs in the browser: **isomorphic-git** performs the Git operations and **lightning-fs** provides the filesystem. Nothing is installed.

The repository holds a text representation of the project, its commit history, and an optional `README.md`. It lives in browser storage and can travel inside the `.sb3` file.

## Opening version control

Open **Tools → Git**. The **Version Control** window has a sidebar with these views:

| View | Purpose |
| --- | --- |
| **Changes** | Stage files, choose a commit type, write a message, commit, or undo the last commit. |
| **History** | Browse commits and their branch graph, restore a commit, or download it as an `.sb3`. |
| **Branches** | Create, switch, and delete branches; preview and apply a merge. |
| **Diff** | Read the changes in the working tree against the last commit. |
| **Remote** | Add remotes, push, pull, fetch, clone another repository, and import or export repository config. |
| **Readme** | Edit the README stored in the repository. |

If the project has no repository, the window offers **Initialize repository**, or a field to clone an existing project by URL.

The **Remote** view is hidden in the desktop app.

## Committing changes

The **Changes** view lists the working tree. Files can be staged and unstaged individually, or all at once. Above the message box, **Commit type** offers New feature, Bug fix, Documentation, Code style, Refactor, Performance, Tests, Build system, Continuous integration, Chore, and Revert. Write a message and choose **Commit**.

**Undo last commit** reverses the most recent commit. The **Danger zone** at the bottom of the view can delete the repository entirely.

## History and diffs

**History** lists commits with their messages and a branch graph. Selecting a commit shows its author, committer, date, parents, branches, and changed files. From there you can **Restore this commit** or **Download as .sb3**.

**Diff** compares the working tree with the last commit. Bilup diffs a text representation of the project (the Fractch tree) rather than raw JSON, so a change to a script appears as readable added and removed lines.

## Branches and merging

**Branches** shows the current branch, local branches, and fetched remote branches. You can create a branch and switch or delete an existing one. Remote branches are read-only until you pull or push.

To combine work, choose a branch under **Merge from…** and click **Preview**. If the merge has conflicts, the window lists each conflicting file and asks you to choose **Ours** or **Theirs**, then **Apply merge**. For a conflict that needs hand editing, **Resolve in editor** opens the files with conflict markers.

## Remotes

**Remote** manages ordinary Git remotes. Add a name and URL, choose a service (GitHub, GitLab, Gitee, or Other), and provide a **Personal access token (PAT)** when the remote needs authentication. The author name from [Version Control settings](/editor/settings) is used as the username for private repositories; if it is empty, Bilup uses the GitHub-style `x-access-token` placeholder.

From the same view you can:

- **Push** a branch and set it as upstream.
- **Pull** into the current branch.
- **Fetch** remote branches and tags without changing the project.
- **Clone another repository** into the editor, replacing the current project.
- **Export config** or **Import config** to reuse remotes, author, and default branch between repositories.

### Bilup Accounts Git

Bilup Accounts Git is the hosted option. Repositories live on **git.bilup.org**, a Gitea instance operated for Bilup. Sign in with [Bilup Accounts](/getting-started/introduction) to create repositories, push the current project, and clone public or private repositories. The same account supplies your identity, so you do not need a separate GitHub token for this host.

Use the repository URL from git.bilup.org in the **Remote** view. For private repositories, keep your author name set, because Bilup uses it as the HTTP username when authenticating.

## The README

**Readme** edits `README.md`, which is committed with the repository. It clones and travels with the project when the repository is embedded.

## Repository inside the project

The repository is kept in the browser while you work. To carry it inside the `.sb3`, turn on **Embed Git Repository on Save** in **Settings → Experimental**. Bilup then packs the Fractch tree and `.git` into a `.bilup-git/` folder inside the archive.

With the option off, saving writes a normal project file. The saved file has no repository, and saving can stream directly to disk instead of building the whole archive in memory.

## Git instead of live editing

Git is the right tool for asynchronous work: people edit separately, commit, and merge branches later. For editing the same project at the same moment, use [live collaboration](/editor/collaboration).

## See also

- [Project management](/editor/project-management)
- [Restore points](/editor/restore-points)
- [Live collaboration](/editor/collaboration)
- [Settings](/editor/settings)
