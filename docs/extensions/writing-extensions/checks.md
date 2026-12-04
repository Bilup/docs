---
title: Registering and checking
sidebar_position: 7
---

# Registering and checking

The extension runs in the editor, has a cover image and knows Chinese. Before it can be reviewed, it has to be registered in the repository and pass the same checks the pull request will run.

## Register the extension

Add its path to `extensions/extensions.json`, without the `extensions/` prefix and without `.js`:

```json
[
  // This file supports comments
  "your-name/timekit"
]
```

The list also sets the order of the gallery, so put your extension next to related ones rather than at the end of a long list. The file already contains other entries; add yours, do not replace the file.

Registration does two things. It puts the extension on the gallery website, and it switches on the header validation described below. An unregistered extension is still served by the development server, which is why you could test it before this point.

## Validation

```bash
npm run validate
```

Validation reads every registered extension and every image. It checks:

| Check | Fails with |
| --- | --- |
| Header present and complete | `Missing // ID:`, `Missing // Name:`, `Missing // Description:`, `Missing // License:` |
| Description ends with `.`, `!` or `?` | `Description is missing punctuation: ...` |
| Licence is a real SPDX identifier | `... is not a valid SPDX license` |
| `By` and `Original` links point at Scratch | `Link for Your Name does not point to a Scratch user` |
| Images are exactly 2:1 | `Aspect ratio must be exactly 2, but found ...` |
| SVGs contain no `<text>` element | `SVG must not contain <text> elements` |

The messages name the file, so a failing check is usually a one-line fix. Validation has to pass; it is not a warning.

## Lint

```bash
npm run lint
```

Lint catches JavaScript mistakes and the extension-specific rules that keep gallery extensions safe. The ones you are most likely to meet:

| Message | What to do |
| --- | --- |
| `All extension code must be within (function (Scratch) { ... })(Scratch);` | Move the declaration inside the wrapper |
| `Use Scratch.fetch() instead of fetch()` | Replace the call; unsandboxed extensions must ask permission for network access |
| `Use Scratch.fetch() instead of XMLHttpRequest` | Same, for the older API |
| `Use Scratch.vm instead of window.vm` | Both work, but the former is the supported route |
| `eval`, `new Function` and `javascript:` URLs | Not allowed at all; they execute untrusted code |
| `x ??= y syntax is too new` / `Object.hasOwn(...) is too new` | Use the older equivalent `x = x ?? y` and `Object.prototype.hasOwnProperty.call(...)` |
| `Async function has no 'await' expression` | Remove `async`; a returned Promise and a value behave very differently in blocks |

You may disable a lint rule with a comment when you have a reason, but reviewers will ask about it. Fixing the code is usually easier than justifying the exception.

## Formatting

```bash
npm run format
```

This runs Prettier over the repository, so your file matches the house style. Run it after your last code change, then run `npm run validate` and `npm run lint` again, because formatting can move code around. To format only your own file:

```bash
npx prettier --write extensions/your-name/timekit.js
```

## Optional: a help page

If the blocks need more explanation than their labels give, add a markdown page at `docs/your-name/timekit.md` and point `docsURI` in `getInfo()` at `https://extensions.bilup.org/your-name/timekit`. The gallery renders it with support for [scratchblocks](https://scratchblocks.github.io/). Most extensions do not need one; skip it if the blocks speak for themselves.

## Test it once more

Checks cannot tell whether the blocks behave well, so walk through this list with the built version loaded:

- Every block returns what its label promises, including at midnight and noon.
- A reporter can be dropped into each menu without breaking the block.
- The blocks work inside a `repeat` loop and do not slow the project down.
- Saving the project, reloading the page and opening it again keeps the blocks and their options.
- The console shows no errors.
- The Chinese labels appear when the editor language is Chinese, and nothing overflows the block.

## Next steps

Everything passes, so [open the pull request](/extensions/writing-extensions/publishing).
