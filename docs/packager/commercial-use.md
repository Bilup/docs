---
title: Commercial Use
sidebar_position: 3
slug: /packager/commercial-use
---

# Can I sell projects made with the packager?

:::note
This page is a summary of the licences involved, not legal advice. If money or a contract is
involved, ask a lawyer.
:::

Short answer: you can sell a build of a project you have the rights to. What you cannot do is sell
Scratch's trademarks or other people's assets as if they were yours.

## Your project

A project you made — its scripts, costumes, sounds, and artwork — belongs to you. Packaging it does
not transfer ownership to Bilup, and the packager does not add a licence to your content. You
decide how the build is distributed.

If the project contains work by other people, you need their permission. Most projects shared on
the Scratch website are published under
[CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), which allows resale but requires
attribution and carries a share-alike condition. Some creators add their own terms or grant extra
permissions; check the project's notes.

## The code in the build

A package contains the Bilup runtime scaffolding plus parts of Scratch. The relevant licences, as
shipped in the generated file's copyright header:

| Component | Licence |
| --- | --- |
| `@bilup/packager` and its runtime scaffolding | Mozilla Public License 2.0 (MPL-2.0) |
| Scratch engine code | BSD 3-Clause |
| Electron (desktop targets) | MIT |

BSD and MIT are permissive: you may use, modify, and redistribute the code, including in a
commercial product, provided you keep the copyright notice. MPL-2.0 is a file-level copyleft: if
you modify the MPL-licensed source files themselves, you must make those modified files available
under MPL-2.0. Merely packaging a project does not modify them, and your own project files are not
covered by MPL-2.0.

Bilup's own modifications to the editor and runtime are published under GPL-3.0, as stated in the
project repositories. That governs distributing the editor itself — not the project data you
author in it.

## Scratch trademarks and assets

The Scratch name, the Scratch logo, the Scratch cat, Gobo, Pico, and the other characters are
trademarks of the Scratch Team. The content licence for Scratch projects explicitly excludes
trademarks, so a packaged build should not imply that it is made or endorsed by the Scratch Team.

If you use sprites, sounds, or backdrops from the Scratch library, treat them as Scratch's
material, not as yours. Do not present them as original work, and do not build branding around
them. For Scratch's own wording, see the answers to "May I use / remix Scratch support
materials..." and "Can I sell my Scratch projects?" in the [Scratch FAQ](https://scratch.mit.edu/faq).

## Extensions

An extension is a separate piece of software with its own licence. If you package a project that
loads a custom extension from a URL, that extension's licence applies to it — the packager does not
relicense it. Extensions in the [Bilup Extension Gallery](https://extensions.bilup.org/) carry a
`License` header; check it before selling.

Packaging with custom extensions also changes the trust model: the packager runs custom extensions
unsandboxed, so a build can do whatever the extension can do on the player's computer.

## Practical checklist

- You own or have permission for every costume, sound, script, and extension in the project.
- The build does not use Scratch branding as its own.
- Required copyright notices are intact; do not strip the header from the generated HTML or
  `script.js`.
- You keep a copy of the exact options used, so you can rebuild the same artefact later.

## See also

- [Packager overview](/packager/overview)
- [Offline](/packager/offline)
- [Licensing and commercial use](/editor/packaging#licensing-and-commercial-use)
