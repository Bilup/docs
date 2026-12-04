---
title: Contributing Overview
sidebar_position: 1
---

# Contributing to Bilup

Bilup is a Scratch modification built on top of TurboWarp, which is itself built on Scratch. Most of the code you will read is regular Scratch and TurboWarp code, and the Bilup-specific pieces sit on top of it. If you have contributed to Scratch or TurboWarp before, you already know most of what you need.

This section is for people who work on Bilup itself: fixing bugs in the editor, changing the VM, writing addons, or running a build. If you only want to write a custom extension for your projects, read [Building Extensions](/building-extensions/introduction) instead; that does not require checking out the editor.

## The repositories

Bilup is not one repository. It is a set of checkouts that sit side by side:

| Repository | Stack | Build tool | Role |
| --- | --- | --- | --- |
| `scratch-gui` | JavaScript, React, Redux | pnpm, webpack | Editor, addons, themes, community SPA |
| `scratch-vm` | JavaScript | npm, webpack, tap | Runtime, blocks, compiler |
| `scratch-render` | JavaScript, WebGL | npm | Stage renderer |
| `scratch-paint` | JavaScript, React | npm | Costume editor |
| `scratch-blocks` | JavaScript, Blockly fork | npm, Closure | Block workspace |
| `desktop` | Electron | npm (see its README) | Desktop application |
| `packager` | JavaScript | npm | Standalone project packager |
| `extensions` | JavaScript | npm | Extension gallery |
| `api` | Go | Go toolchain | Community backend |
| `accounts-api` | Go | Go toolchain | Bilup Accounts backend |
| `docs` | Markdown, Docusaurus | npm | This site |

Each repository has its own `README.md`, scripts, and release process. The [Project Structure](/contributing/project-structure) page describes what each one owns.

## Before you start

- You need [Git](https://git-scm.com/) and a recent [Node.js](https://nodejs.org/). The editor and docs CI use Node 20; the desktop README asks for Node 18 or newer.
- `scratch-gui` uses pnpm. Its `pnpm-lock.yaml` is version 9, and CI installs pnpm 10. `scratch-vm` and `docs` ship `package-lock.json` and use npm.
- The desktop repository has no lockfile. Its README uses npm, while its CI installs Yarn. Use the README for local work.
- Building the editor takes several gigabytes of disk and memory, and the first build downloads library assets.

## Layout expectations

There is no `pnpm-workspace.yaml`. The editor does not require sibling checkouts: `scratch-gui/package.json` resolves `scratch-vm`, `scratch-render`, `scratch-blocks`, and `scratch-paint` from GitHub branches. That is enough for UI work.

When you need to change one of those packages too, clone it next to `scratch-gui` and link it. The [Building and Running](/contributing/building-running) page covers install, linking, the dev server, and builds for each package.

## How to read this section

1. [Project Structure](/contributing/project-structure) explains the repository layout and the editor's source directories.
2. [Building and Running](/contributing/building-running) is the practical setup: install, link, run, build.
3. [Testing](/contributing/testing) covers the real test scripts in scratch-gui and scratch-vm.
4. [Contribution Guidelines](/contributing/guidelines) covers style checks, commits, pull requests, and docs changes.
5. [Deploying](/contributing/deploying) explains how the editor and this site are built and published.

If you want to understand the editor before changing it, the [Internals](/internals/overview) section is the companion to this one.

## Internal-only services

`api` and `accounts-api` are Go services with their own setup, environment variables, and deployment. Do not follow the JavaScript build steps for them. Read:

- [github.com/Bilup/api](https://github.com/Bilup/api) for the community API (flat JSON storage, Cloudflare R2 blobs, Gitea at `git.bilup.org`).
- [github.com/Bilup/accounts-api](https://github.com/Bilup/accounts-api) for Bilup Accounts (profiles, tokens, permissions, rewards).

You do not need either service running to work on the editor. They matter when you work on the community site or on account features.

## See also

- [Internals Overview](/internals/overview)
- [Building Extensions](/building-extensions/introduction)
- [Testing](/contributing/testing)
