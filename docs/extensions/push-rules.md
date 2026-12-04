---
title: Submitting Extensions
hide_table_of_contents: true
---

# Submitting Extensions

[extensions.bilup.org](https://extensions.bilup.org/) is a curated gallery of unsandboxed extensions, maintained in the [Bilup/extensions](https://github.com/Bilup/extensions) repository. This page summarises the submission process. The repository's `CONTRIBUTING.md` is authoritative; if the two disagree, follow the repository.

New to extensions? Start with [Introduction to custom extensions](/building-extensions/introduction) and [Unsandboxed extensions](/building-extensions/unsandboxed). Gallery extensions run unsandboxed, so the rules on that page apply.

## Where the files go

Source lives in `extensions/`. Put new work in a folder of your own: `extensions/<your-name>/<extension>.js`. The folder is only for organisation, and others may still edit the file. `npm start` serves it at `http://localhost:8000/<your-name>/<extension>.js`, and port 8000 is trusted for unsandboxed loading, so you test the real path.

## The header

Every extension starts with line comments, before any code:

```js
// Name: ExtensionName
// ID: extensionid
// Description: ExtensionDescription
// By: YourName <https://scratch.mit.edu/users/yourname>
// Original: TheOriginalAuthor <https://scratch.mit.edu/users/author>
// License: MPL-2.0
```

Block comments (`/* */`) are not parsed. The fields:

| Field | Required | Rule |
| --- | --- | --- |
| `Name` | Yes | Shown in the gallery and library; close to the `name` from `getInfo()` |
| `ID` | Yes | Lowercase, and exactly the `id` returned by `getInfo()` |
| `Description` | Yes | Shown in the gallery and library; end with `.`, `!` or `?` |
| `By` | No | Credits you; may be repeated |
| `Original` | No | Credits the author of the work yours is based on; may be repeated |
| `License` | Yes | A valid SPDX identifier, case sensitive |

`By` and `Original` use `Name` or `Name <link>`, and the link must point at a Scratch profile; validation rejects other hosts.

## Cover image

Put an image at the same path as the extension, with an image extension: `extensions/<name>/<extension>.js` pairs with `images/<name>/<extension>.svg`. A top-level extension therefore uses `images/<name>.svg`.

- **SVG** preferred; **PNG** and **JPG** also accepted. Use 600×300.
- The aspect ratio must be exactly 2:1, or validation fails.
- Avoid text; it cannot be translated.
- Record attribution for every image in `images/README.md`; images are licensed GPL-3.0.

## Register it

Add the extension's path to `extensions/extensions.json`, without the `extensions/` prefix and without `.js`. The list order is the gallery order, so keep related extensions together. Comments are allowed in the file.

## Translations

Two files hold translations, both keyed by `<extensionID>@<translationsID>`:

- `translations/extension-metadata.json` — name and description.
- `translations/extension-runtime.json` — block text, menus and other runtime strings.

The gallery expects Chinese (`zh-cn`, `zh-tw`) and English. English is the `default` in code, so the JSON files carry the Chinese strings.

Wrap every translatable string:

```js
Scratch.translate({default: 'move [STEPS] steps', id: 'block.move'});
```

Use the bare `translationsID` as `id`; do **not** include the `extensionID@` prefix, because the build adds it. Group IDs by purpose (`block.move`, `menu.units`) and add a `description` when a translator needs context.

## Licence

Everything must be open source and GPLv3-compatible, because extensions ship inside Bilup Desktop.

- **MPL-2.0 is recommended** for new extensions; MIT was the historical default. Put the SPDX identifier in the header.
- Not allowed: Creative Commons BY-SA before 4.0, NoDerivs, and NonCommercial or "personal use only" licences.
- Samples are CC-BY-4.0; the site, development server and images are GPL-3.0.

## Checks and review

```bash
npm run validate
npm run lint
npm run format
```

Validation enforces the header, description punctuation, SPDX licence, Scratch-only author links and the 2:1 image ratio. Lint catches common JavaScript errors, including fetches that bypass `Scratch.fetch()`. Both must pass; run Prettier once.

A pull request merges when the checks pass and one reviewer approves. Reviewers check that the extension follows the guidelines, that blocks are well designed, that each was tested, and that the code is maintainable by someone other than you.

## What gets rejected

Strongly discouraged: extensions that duplicate an existing one, very niche extensions, extensions whose main purpose is monetisation, and joke extensions. Running project-supplied code through `eval()` or `new Function()` is not allowed. Extensions are maintained indefinitely, so a broken release breaks real projects; read [Maintaining compatibility](/building-extensions/compatibility) before renaming anything.

## AI policy

- No AI-generated images, under any condition.
- Say which tools you used and how much.
- Do not submit code that is entirely generated; a human must understand and test every change.
- Reviewers are volunteers and may weigh AI usage when deciding whether to review.

## Submitting

1. **Open a pull request** against [Bilup/extensions](https://github.com/Bilup/extensions). This is the normal path: checks run automatically and review is public.
2. **Ask in the QQ group** linked from [www.bilup.org](https://www.bilup.org/), mentioning the maintainers (`@maintainers`). Use this when git is not practical.
3. **Email support@bilup.org.** It works, but is not recommended: no automated checks, no public review, and the slowest route.

Whichever route you use, keep the extension ID and block opcodes stable after release.
