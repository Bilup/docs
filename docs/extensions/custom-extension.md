---
title: Custom Extensions
sidebar_position: 4
---

# Custom Extensions

The **Custom Extension** library entry loads an extension that is not built in. You can point it at a URL, select local `.js` files, or paste JavaScript source.

Open **Add Extension** and choose **Custom Extension**. The dialog has three tabs: **URL**, **Files** and **Text**. Files can also be dragged onto the dialog.

## Loading from a URL

Paste the address of a `.js` file and press **Load**. Extensions published in [the gallery](https://extensions.bilup.org/) can be loaded this way, as can an extension you are developing on a local server.

The URL is saved with the project. When someone else opens the project, Bilup asks permission before fetching the same URL again, because the code is coming from a third party.

## Loading from a file or text

**Files** accepts one or more `.js` files from your computer; **Text** accepts pasted source. Both embed the code inside the project, so the extension travels with the `.sb3` and does not need a server. The trade-off is that the project file grows, and updating the extension means loading it again.

## Sandboxed or unsandboxed

When you load an extension yourself, Bilup decides how much access it gets.

| Mode | What the extension can reach | When it is used |
| --- | --- | --- |
| Sandboxed | A cross-origin iframe of its own, plus network requests. It cannot touch the project, the page, or the renderer directly | The default for URLs and for everything you do not explicitly trust |
| Unsandboxed | The full page: `Scratch.vm`, the renderer, project data, browser storage, and network | Files and pasted code when you tick **Run without sandbox**; URLs only from trusted gallery addresses |

Ticking **Run without sandbox** shows a warning in the dialog: unsandboxed extensions can corrupt the project, delete settings, phish for passwords, and do anything else the page can do. The dialog also states that extensions from untrusted URLs are always sandboxed for security, so the checkbox only appears where you are allowed to make that choice.

Most gallery extensions need unsandboxed access, because they use the VM, the renderer, or Bilup-only APIs that a sandbox cannot see. If an extension works sandboxed, keep it sandboxed. [Sandboxed](/building-extensions/sandbox) and [Unsandboxed](/building-extensions/unsandboxed) explain the developer side of the same split.

## What the security prompt means

:::warning
Loading a custom extension runs someone else's code. Only load extensions from people you trust.
:::

When a project you open contains a custom extension, Bilup shows an **Extension Security** dialog before anything runs. It names the source and the address, and offers **Don't run** and **Run extension**; when full access is permitted, a **Give it full access (advanced, not recommended)** checkbox changes the second button to **Run with full access**. The dialog spells out the difference:

- Sandboxed code "runs in a safe sandbox and can't touch your account, but it can still use the internet (which reveals things like your IP address)".
- Code with full access "can do anything you can: steal your login, take over your account, or change your projects and settings".

If you did not expect the prompt, or you do not recognise the source, choose **Don't run**. The rest of the project still opens; only the extension is skipped.

## Removing an extension {#removing-an-extension}

Open **Tools → Manage Extensions** (also **Ctrl+Shift+E**, or the *Extension Manager* entry in [Keyboard shortcuts](/editor/shortcuts)). The manager lists every loaded extension and its sandbox badge. Use the delete button on a row, or **Select Multiple** and then **Delete**, to unload one or several. Rows can be dragged to change the order of the categories in the palette.

Unloading removes the category and its blocks stop running. Blocks of that extension that are still in the project stay in place but cannot execute until you load the extension again, so save a copy first if the scripts matter. Removing a custom gallery you added is done from its tag in the library sidebar, not from the Extension Manager.

## See also

- [Extensions Overview](/extensions/overview)
- [Patching](/extensions/patching)
- [Introduction to custom extensions](/building-extensions/introduction)
- [Submitting Extensions](/extensions/push-rules)
