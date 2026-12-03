---
title: Migrating from Scratch
sidebar_position: 5
---

# Migrating from Scratch

Bilup is Scratch with more on top. The blocks, sprite model, paint editor, and stage all work the way you already know, so moving a project over is mostly a matter of opening it and noticing what is new.

## Bringing a project over

Bilup uses the same `.sb3` project format as Scratch.

1. In Scratch, use **File**, then **Save to your computer** to download the project as an `.sb3` file.
2. In Bilup, use **File**, then **Load from your computer** (`Ctrl+O`) and choose that file.

Sprites, costumes, sounds, variables, lists, and scripts come across. You can save from Bilup back to `.sb3` and open the file in Scratch again, provided the project does not use anything Scratch lacks.

## What stays identical

- The block categories and the behavior of standard blocks. See [Blocks overview](/blocks/overview).
- Sprites, backdrops, costumes, and sounds, including the standard Scratch libraries.
- The paint editor and the sound editor. See [Costumes](/editor/costumes) and [Sounds](/editor/sounds).
- The project format: an `.sb3` is still a zip holding `project.json` and the assets.
- Mouse, keyboard, and stage coordinates, so existing games play the same way.

## What changes

| Area | In Bilup |
| --- | --- |
| Speed | Scripts are compiled to JavaScript, so most projects run faster. A project that depended on exact interpreter timing may behave slightly differently. See [Disable compiler](/advanced/disable-compiler). |
| Frame rate | 30 FPS by default, with a 60 FPS option and a custom frame rate field. See [Custom FPS](/advanced/custom-fps). |
| Stage size | 480x360 by default, replaceable with a custom size. See [Custom stage size](/advanced/custom-stage-size). |
| Blocks | Extra blocks in the standard categories, plus extensions for pen, music, video and face sensing, text, translation, hardware, and more. See [Extensions overview](/extensions/overview). |
| Interface | Themes, addons, a find bar, bookmarks, and a variable manager. See [Themes](/editor/themes) and [Addons](/editor/addons). |
| Workflow | Restore points, autosave, git, and live collaboration. See [Restore points](/editor/restore-points), [Git](/editor/git), and [Collaboration](/editor/collaboration). |

## What will not run on scratch.mit.edu

Bilup can open and save Scratch projects, but the reverse only holds for projects that stay within Scratch's feature set. A project will not run correctly on scratch.mit.edu if it uses:

- **Bilup Blocks or Patching.** Both extensions are built in and marked incompatible with Scratch. A project that uses their blocks will not work on scratch.mit.edu. See [Bilup Blocks](/extensions/bilup-blocks) and [Patching](/extensions/patching).
- **Custom reporters.** Bilup lets a custom block return a value, using the **return** block. Scratch custom blocks are commands only, so the return block and the reporter definitions around it have no equivalent. See [Custom blocks](/editor/custom-blocks).
- **Custom stage dimensions or a custom frame rate.** Scratch uses a fixed 480x360 stage at 30 FPS; a project tuned for another size or rate will look or play differently.
- **Any other block Scratch does not have**, including community extensions from the gallery and the extra operators and control blocks listed in [Bilup extras](/blocks/bilup-extras).
- **Cloud variables on another server.** Scratch connects cloud variables to its own cloud service; Bilup uses a different server. See [Cloud variables](/advanced/cloud-variables).

If a project must also run on Scratch, keep to standard blocks and the extensions Scratch itself ships, and test it there before sharing.

## Accounts and sharing

Scratch accounts and Bilup Accounts are separate. Sign in with Bilup Accounts to publish to the Bilup community, follow people, and comment. You do not need an account to build, run, or save projects to your computer. See [Project management](/editor/project-management).

## A note on cloud variables

Bilup supports cloud variables, but they are not connected to Scratch's cloud. A project that used Scratch cloud variables still opens; the stored cloud data does not come with it, and the variables start empty. See [Cloud variables](/advanced/cloud-variables).

## See also

- [Quick start](/getting-started/quick-start)
- [Editor tour](/getting-started/editor-tour)
- [Migrating from TurboWarp](/getting-started/migrating-from-turbowarp)
