---
title: Opening the pull request
sidebar_position: 8
---

# Opening the pull request

Everything is in place, so the work becomes a pull request against [Bilup/extensions](https://github.com/Bilup/extensions). This is the normal route: the checks run automatically and the review is public.

## Commit and push

Check what you changed first. The pull request should contain your extension, its image, the registration line, the translation entries and, if you wrote one, the help page, and nothing else.

```bash
git status
git add extensions/your-name/timekit.js
git add images/your-name/timekit.svg
git add extensions/extensions.json
git add translations/extension-metadata.json
git add translations/extension-runtime.json
git commit -m "Add Time Kit extension"
git push -u origin add-timekit
```

If you cloned your own fork, `origin` is the fork and the push works directly; GitHub prints a link for opening the pull request. If you cloned the main repository without write access, push to your fork instead and open the request from there.

Run `npm run validate` and `npm run lint` once more after the last commit. It is cheaper than waiting for the automated checks to tell you the same thing.

## Write the description

A description that answers these questions gets reviewed faster:

- What the extension does, in one or two sentences, and which blocks it adds.
- Why it belongs in the gallery: what it does that the existing extensions do not.
- How you tested it, including the cases in the checklist on the previous page.

## The checks

The repository runs the same validation, lint and formatting checks on the pull request. When one fails, click the failing check to see the file and the message; the text is the same as the local command. Push a fix to the same branch and the checks run again.

A pull request merges when the checks pass and one reviewer approves it. [REVIEW_PROCESS.md](https://github.com/Bilup/extensions/blob/main/REVIEW_PROCESS.md) lists what a reviewer confirms: that the extension follows the guidelines, that the blocks are well designed, that each was tested, and that the code is maintainable by someone other than you. Reviewers are volunteers, so a polite reminder after a quiet week is fine.

## What happens after the merge

- The extension is served at `https://extensions.bilup.org/your-name/timekit.js`, and projects can load it from that address. Because the address is trusted, it runs unsandboxed.
- It appears on the gallery website and in the editor's extension library, with the header name and description, and with the Chinese strings from the metadata file.
- The path, the extension ID, the block opcodes and the argument names are now part of other people's projects. Renaming any of them breaks those projects; [Maintaining compatibility](/building-extensions/compatibility) explains the safe ways to change an extension later.
- The extension is maintained indefinitely, by you while you are around and by whoever takes over afterwards. A broken release breaks real projects, which is why the review asks about maintainability.

## If something is rejected

The gallery is curated, and [Submitting Extensions](/extensions/push-rules) lists the kinds of extensions that are turned away: duplicates of an existing extension, very niche tools, extensions whose main purpose is monetisation, and jokes.

Being turned down is not a judgement on your code. A niche extension is still useful to you: load it from your own server, or bundle it with the [Packager](/packager/overview).

## Other routes

A pull request is the recommended route, but not the only one. You can ask in the QQ group linked from [www.bilup.org](https://www.bilup.org/), mentioning the maintainers, or email support@bilup.org. Both are slower and skip the automated checks, so use them only when git is not practical.
