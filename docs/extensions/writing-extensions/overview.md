---
title: Writing an extension for the gallery
sidebar_position: 1
---

# Writing an extension for the gallery

This series takes one extension from an empty file to a pull request in the [Bilup Extensions Gallery](https://extensions.bilup.org/). Each page adds one piece and ends with something you can try in the editor, so read them in order.

The extension is called **Time Kit**. It adds three blocks that report the date and time and answer simple questions about the time of day. It is small, but it uses the same parts as the larger gallery extensions: a file header, blocks with menus, translations, a cover image and the repository's automated checks.

The gallery is curated, so publishing is part of the job. [Submitting Extensions](/extensions/push-rules) summarises the rules, and the repository's `CONTRIBUTING.md` is authoritative; if the two disagree, follow the repository.

## Before you start

- **JavaScript.** You should be comfortable with functions, classes, objects and arrays, and you should know the difference between `"1"` (a string) and `1` (a number). This series does not teach the language.
- **Node.js 20 or newer and git.** The development server in the gallery repository runs on Node.js, and the submission process is a git pull request.
- **The editor and its console.** Open [the editor](https://com.bilup.org/editor) and learn to open the developer console; most problems with an extension only show up there.
- **A Scratch profile**, if you want the name in your file header to link somewhere. Links in the header must point at `scratch.mit.edu`.

## What you will build

By the last page you have these files in a copy of the [Bilup/extensions](https://github.com/Bilup/extensions) repository:

| File | Purpose |
| --- | --- |
| `extensions/<your-name>/timekit.js` | The extension itself |
| `images/<your-name>/timekit.svg` | Cover image for the gallery |
| `extensions/extensions.json` | One new line that registers the extension |
| `translations/extension-metadata.json` | Chinese name and description for the gallery |
| `translations/extension-runtime.json` | Chinese text for the blocks and menus |
| `docs/<your-name>/timekit.md` | Optional help page on the gallery website |

## The series

| Page | What it covers |
| --- | --- |
| [Setting up the development server](/extensions/writing-extensions/set-up) | Clone the repository, run it, load your extension into the editor |
| [The extension file](/extensions/writing-extensions/first-blocks) | Header, wrapper, `getInfo()` and the first block |
| [Arguments and menus](/extensions/writing-extensions/inputs-and-menus) | Inputs, dropdowns and the values blocks receive |
| [Translations](/extensions/writing-extensions/translations) | `Scratch.translate()` and the files the gallery reads |
| [The cover image](/extensions/writing-extensions/cover-image) | Size, format and attribution rules |
| [Registering and checking](/extensions/writing-extensions/checks) | `extensions.json`, validation, lint and formatting |
| [Opening the pull request](/extensions/writing-extensions/publishing) | Review, merge and what happens afterwards |

## One thing to know first

Extensions in the gallery run **unsandboxed**: the code shares a page with the editor instead of running in an isolated frame. That is what makes their blocks run at full speed, and it is also why the review is strict. Your blocks must not throw, must return valid values, and must never get stuck in a loop. [Unsandboxed extensions](/building-extensions/unsandboxed) explains the responsibilities in full.

If you only need blocks for your own projects, you do not have to publish anything. [Sharing your extension](/building-extensions/share) covers the other options, including the [Packager](/packager/overview).

## Next steps

Start with [setting up the development server](/extensions/writing-extensions/set-up).
