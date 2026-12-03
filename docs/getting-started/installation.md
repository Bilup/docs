---
title: Installation
sidebar_position: 2
---

# Installation

Bilup is free and open source. There is nothing to buy, and the web version needs no installation. You can use Bilup three ways: in a browser, as a desktop app, or through the packager that builds a standalone version of one project.

## Use Bilup on the web

Open [com.bilup.org](https://com.bilup.org/) in a current browser. The site is the community app, and its editor is at [com.bilup.org/editor.html](https://com.bilup.org/editor.html). Both load the same build, so moving between building and browsing does not require a separate program.

No account is required to create or edit a project, open an `.sb3` from disk, save one back to disk, use the built-in extensions, or package a project.

## What needs an account

Bilup Accounts is the sign-in for the community side of the site. It is separate from a Scratch account.

| Task | Bilup Accounts account |
| --- | --- |
| Create and edit a project | Not required |
| Open and save `.sb3` files on your computer | Not required |
| Use the compiler, addons, themes, and built-in extensions | Not required |
| Package a project | Not required |
| Save a project to Bilup | Required |
| Publish and share a project | Required |
| Follow users, comment, and receive notifications | Required |
| Wallet, daily rewards, and cosmetics | Required |
| Sync settings across devices | Required |

Signing in also enables **Save to Bilup**; uploading a project there does not publish it. Sharing is a separate step on the project page. See [Project management](/editor/project-management).

## Desktop app

The desktop app runs the same editor in an Electron window. It adds native handling of `.sb3`, `.sb2`, and `.sb` files, multiple editor windows, a library and extensions bundled for offline use, the built-in packager, crash reporting, and an update checker.

The current version is **2.1.2**. Download it from [desktop.bilup.org](https://desktop.bilup.org/) or from [github.com/Bilup/desktop/releases](https://github.com/Bilup/desktop/releases).

| Platform | Packages |
| --- | --- |
| Windows 10 and later | NSIS installer, portable executable, Microsoft Store (AppX) |
| macOS | Universal DMG for Apple Silicon and Intel, Mac App Store |
| Linux | Debian package (`.deb`), AppImage, `tar.gz`, Snap |

The desktop app is optional. Every core editing feature is available on the web, and projects move between the two as ordinary `.sb3` files.

## Package a project

The [Bilup Packager](https://packager.bilup.org/) builds one project into something you can distribute: an HTML file or zip, or a desktop application for Windows, macOS, or Linux. It is a build tool for your projects, not an installer for Bilup itself.

Open the current project in the packager from **File**, then **Package project** (`Ctrl+P`), or upload an `.sb3` on the packager site. The packager has its own runtime options, including dynamic stage resizing, a custom loading screen, code protection, and a custom icon and name. See the [Packager overview](/packager/overview).

## Browser requirements

Bilup runs in current versions of Chrome, Edge, Firefox, and Safari. It needs JavaScript, WebGL for the stage renderer, and the Web Audio API for sound.

If the stage stays blank, or the editor reports that WebGL is unavailable, check that hardware acceleration and WebGL are enabled in the browser settings. Updating the graphics driver or trying another browser usually resolves it.

## Next steps

- [Quick start](/getting-started/quick-start): build your first project.
- [Editor tour](/getting-started/editor-tour): learn the interface.

## See also

- [Packager overview](/packager/overview)
- [Project management](/editor/project-management)
- [Settings](/editor/settings)
