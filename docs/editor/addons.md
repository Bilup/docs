---
title: Addons
sidebar_position: 17
---

Addons are optional extensions to the editor. They change how the editor looks or behaves: adding menu items, improving the block palette, adding tools, or adjusting the paint editor. Each addon can be turned on or off, and many have their own settings. They affect your editor, not the project's runtime.

Bilup ships 98 addon entries. Some features that began as addons are now also built into the editor.

## Opening addon settings

Choose **Edit → Addons**. The addon window is separate from the main [settings window](/editor/settings). It opens with the search box focused.

You can also press `Ctrl+F` to focus search, or start typing a letter while the window is open.

## Finding and enabling addons

The list shows every addon with its name, description, tags, credits, and a checkbox. Turn the checkbox on or off to enable or disable it. Changes apply immediately to the editor; some addons ask you to reload the blocks or the page.

The search box matches addon names, descriptions, settings, and tags. **Filter by tags** narrows the list using the tags in each addon's manifest, such as **recommended**, **new**, **theme**, **editor**, or **ui**. The tag buttons combine as filters; **Clear filters** removes them.

Each addon expands to show its own controls. These can be checkboxes, dropdowns, colour pickers, sliders, or text fields. A **Reset** button on a setting restores its default. Some addons provide **Presets** that apply several settings at once.

At the bottom of the window:

- **Reset all** restores every addon and setting to its defaults.
- **Export** downloads your addon configuration as JSON.
- **Import** loads a configuration file.

There is also an import for custom plugins. Bilup warns you before loading one; only import code you trust.

## Where addon settings are stored

Addon settings are stored per user in the browser, under the `tw:addons` key. They are not saved inside the project. If you move to another browser, export the configuration and import it there.

A few addons store their own working data in the project instead. The **To-Do** addon, for example, keeps its list in a comment on the stage, so the list travels with the `.sb3`. Project runtime options such as frame rate or stage size belong to the main settings window's **Store settings in project** action, not to addon settings.

## Notable addons

| Addon | What it adds |
| --- | --- |
| **Performance Profiler** | Runs a 30-second profile and reports hot blocks, memory growth, blocked threads, and clone statistics. |
| **Simple Project Analyzer** | Analyses the project and shows statistics, including Dr. Scratch scoring and block distribution. |
| **To-Do** | Keeps a project to-do list in a stage comment. |
| **Developer tools** | Adds editor menu options such as copy/paste blocks and improved block clean-up. |
| **Variable manager** | A searchable variable and list manager with live values. The Tools menu also has a native Variable Manager. |
| **Block palette icons** | Adds icons to block palette categories. |
| **Block pins** | Pins frequently used blocks to the top of the palette. |
| **Custom zoom** | Sets the workspace zoom beyond the built-in levels. |
| **Folders** | Adds folders to the sprite pane and the costume and sound lists. |
| **Workspace Bookmarks** | The earlier bookmark addon, with categories, search, and import/export. The native Bookmarks menu is built in. |
| **Paint Snap** | Snaps shapes and points in the paint editor. |
| **Paint Skew** | Skews shapes in the vector paint editor. |
| **2D Colour Picker** | Replaces the colour picker with a 2D picker. |
| **Media Recorder** | Records the stage or project audio. |
| **Gamepad** | Adds gamepad support. |
| **Mute Project** | Mutes project audio without changing the volume variable. |
| **Clone counter** | Shows the live clone count. |
| **Cat Blocks** | Draws cat faces on hat blocks, as in the April Fools version of Scratch. |

The exact set and behaviour of addons can change between releases. The list in the window is the source of truth for your build.

## Addons versus built-in tools

Several tools are part of the editor rather than optional addons:

- **Find bar** — the native search bar in the tab row. See [The find bar](/editor/find-bar).
- **Debugger** — the Tools-menu debugger. See [The debugger](/editor/debugger).
- **Variable Manager** — the Tools-menu variable and list inspector.
- **Project Assets Manager** — lists every costume, sound, and other asset in the project. It is a Tools window, not an addon.
- **Performance Profiler** and **Simple Project Analyzer** — also available from the Tools menu; the addons provide the same tools inside the addon framework.

If a feature exists in both places, use the built-in version unless you need the addon's extra settings.

## See also

- [Settings](/editor/settings)
- [Themes](/editor/themes)
- [The addon system](/internals/addons-system)
