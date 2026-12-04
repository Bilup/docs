---
title: Editor tour
sidebar_position: 4
---

# Editor tour

This is a map of the Bilup editor. Each region links to its reference page. For how the regions fit together, see [Editor interface](/editor/interface).

The window is built around a menu bar, three editing tabs, and a stage column on the right.

## Menu bar

The bar across the top holds the **File**, **Edit**, **Mode**, **Tools**, and **Bookmarks** menus, plus a **Settings** button and the project title. The **Mode** menu appears only during the April Fools period, offering normal and Caturday modes. On the right are save status, a collaboration presence indicator, and your account or a sign-in prompt.

- Menus and their items: [Menu bar](/editor/menu-bar)
- Editor preferences: [Settings](/editor/settings)

## The three editing tabs

At the top left of the editing area, three tabs switch what the panel shows:

- **Code**: the [blocks palette](/editor/blocks-palette) and the [workspace](/editor/workspace).
- **Costumes**, labelled **Backdrops** when the stage is selected: the paint editor. See [Costumes](/editor/costumes).
- **Sounds**: the sound editor. See [Sounds](/editor/sounds).

The stage, sprite pane, and menu bar stay in place while you switch tabs.

## Block palette

The palette lists blocks by category, from top to bottom: **Motion**, **Looks**, **Sound**, **Events**, **Control**, **Sensing**, **Operators**, **Strings**, **Variables**, and **My Blocks**. Extension categories are added at the bottom once loaded, for example **Bilup Blocks**, **Addons**, or the category of a gallery extension.

- The palette and its search: [Blocks palette](/editor/blocks-palette)
- What each category does: [Blocks overview](/blocks/overview)
- Adding extension blocks: [Extensions overview](/extensions/overview)

## Workspace

The center area is where scripts are assembled. Blocks snap together, comments attach to blocks, and right-click menus offer duplicate and delete. Bilup adds a find bar for jumping to blocks and variables, workspace bookmarks for saving camera positions, and custom reporters for blocks that return a value.

- The workspace itself: [Workspace](/editor/workspace)
- Jump to any block or variable: [Find bar](/editor/find-bar)
- Save and jump to locations in a large project: [Bookmarks](/editor/bookmarks)
- Define your own blocks: [Custom blocks](/editor/custom-blocks)

## Stage

The stage is on the right, with its controls above it:

- **Green flag** starts the project; **stop** halts every script.
- **Pause** and **frame step** buttons can be shown beside them. Both are enabled in [settings](/editor/settings), and frame step advances one frame while the project is paused.
- Stage-size buttons switch between hidden, small, large, and full layouts, and the fullscreen button plays the project without the editor around it.

- The stage and its controls: [Stage](/editor/stage)
- Changing the stage dimensions: [Custom stage size](/advanced/custom-stage-size)
- Changing the frame rate: [Custom FPS](/advanced/custom-fps)

## Sprite pane

Below the stage is the sprite list, with the selected sprite's name, position, size, direction, and visibility above it. The round add-sprite button at the bottom right of the pane opens the sprite library, surprise, paint, and upload options.

- Managing sprites: [Sprites](/editor/sprites)

## Backpack

The backpack is a collapsible bar along the bottom of the editor. Open it to drag sprites, costumes, sounds, and scripts between projects. It is tied to your account rather than to a single project, so its items stay available across sessions.

- Reusing assets across projects: [Backpack](/editor/backpack)

## Bottom-right controls

Two small control groups sit at the bottom right. In the workspace, the zoom controls zoom in, zoom out, and reset the view. In the sprite pane, the add-sprite button opens the add-sprite menu. Both are covered by [Workspace](/editor/workspace) and [Sprites](/editor/sprites).

## Tools menu

The **Tools** menu collects Bilup's larger tools:

- **Git**: version control, including repositories on git.bilup.org. See [Git](/editor/git).
- **Terminal**: an advanced, experimental terminal.
- **Live Collaboration**: host or join a shared editing room. See [Collaboration](/editor/collaboration).
- **Debugger** and **Variable Manager**: inspect execution and bulk-edit variables. See [Debugger](/editor/debugger) and [Variable manager](/editor/variable-manager).
- **Project Assets Manager**, **Simple Project Analyzer**, **Performance Profiler**, and **ToDo**: inspect assets, check a project for problems, profile performance, and keep a task list. These are addons; see [Addons](/editor/addons).
- **Add Extension** and **Manage Extensions**: load, import, and review extensions. See [Extensions overview](/extensions/overview).

## See also

- [Editor interface](/editor/interface)
- [Quick start](/getting-started/quick-start)
- [Themes](/editor/themes) and [Shortcuts](/editor/shortcuts)
- [Project management](/editor/project-management)
