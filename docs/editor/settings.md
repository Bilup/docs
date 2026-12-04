---
title: Settings
sidebar_position: 16
---

The **Settings** button in the [menu bar](/editor/menu-bar) opens the settings window. It controls the editor's look, runtime behaviour, and tools.

The sidebar has a search box and pages grouped into **General**, **Appearance**, **Tools**, and **Advanced**. The desktop app adds a **Desktop** group. Most rows have a **?** button with an explanation.

## Finding a setting

Type in **Search settings** to filter the page list. The search matches page names and extra keywords, so `fps` finds General. If nothing matches, the sidebar shows **No settings match**. Press `Enter` to open the first result.

## General

### Featured

| Setting | What it does |
| --- | --- |
| **60 FPS (Custom FPS)** | Runs scripts 60 times per second instead of 30. Most projects do not behave correctly at 60 FPS. The help text links to a field for other framerates. |
| **Interpolation** | Smooths sprite motion. Avoid it for 3D, raytracers, pen-heavy, or slow projects. |
| **High Quality Pen** | Raises pen resolution and reduces coordinate rounding. |
| **Warp Timer** | Detects stuck loops and keeps the tab responsive. It is on by default in the editor only. |

### Remove Limits

| Setting | What it does |
| --- | --- |
| **Infinite Clones** | Removes the 300-clone limit. |
| **Remove Fencing** | Lets sprites leave the stage, resize freely, and touch offscreen. |
| **Remove Miscellaneous Limits** | Removes sound-effect and pen-size limits. |
| **Disable Compiler** | Turning it on makes scripts update immediately while editing. Normally leave it off. |
| **Disable Cloud Variables** | Keeps cloud variables but stops them connecting until turned off. |

### Cloud Service

**Cloud Variable Server** sets the server for cloud variables. The URL must start with `ws://` or `wss://`.

### Danger Zone

| Setting | What it does |
| --- | --- |
| **Custom Stage Size** | Replaces 480×360. Each side accepts 0 to 1024; 640×360 gives a widescreen stage. |
| **Store settings in project** | Applies the selected settings when the project loads. Warp Timer and Disable Compiler are not stored. |
| **Store theme in project** | Also saves the current theme with the project. |

## Editor

| Section | Settings |
| --- | --- |
| **Stage** | **Show Pause Button**, **Show Frame Step Button**, **Square Stage Corners**. `Alt+X` (`Option+X` on macOS) also pauses. |
| **Block Palette** | **Hide Extension Button**, **Hide Extendable Operator Arrows**, **Unclip Block Palette**, **Vanilla Compatible Blocks Only**. |
| **Interface** | **Hide Delete Button**, **Hide Backpack**. |

## Appearance

| Page | What it controls |
| --- | --- |
| **Theme** | Light, Dark, or Midnight, the accent colour, and menu bar colours. See [Themes](/editor/themes). |
| **Custom themes** | Saved looks and gradient themes, with import and export. |
| **Styles** | **Tab Style** (MistWarp, TurboWarp, ScratchBox), **Tab Looks** (Default, Icon Only, Text Only), **Window Style** (MistWarp, macOS, Windows 10). |
| **Menu Bar** | **Layout** sets left or middle alignment and the left/right zones. **Menu Items** toggles menu labels, block, costume and sound counts, complexity score, and media recorder. |
| **Blocks** | Block colours: Original, High Contrast, or Dark (Beta), plus Cat Hat Blocks and a link to block-colour addon settings. |
| **Wallpaper** | Background image, opacity, darkness, and grid. |
| **Fonts** | Editor font, including Google Fonts and recent fonts. |
| **Frosted Glass** | The translucent theme and its settings. |
| **Editor** | The Stage, Block Palette, and Interface switches above. |
| **Loading Screen** | Block animation, title, progress bar, details, GitHub link, and quotes. |

## Tools

| Page | Options |
| --- | --- |
| **Autosave** | **Enable autosave** (off by default), interval 1–60 minutes (default 5), notifications, and **Only autosave changed projects**. |
| **Debugger** | **Highlight running blocks**, **Clear logs on green flag**, **Log green flag clicks**, **Log clone creation**, **Log when the clone limit is exceeded**, **Log broadcasts**, and **Animated graphs**. See [The debugger](/editor/debugger). |
| **Version Control** | **Author name**, **Author email**, and **Default branch name** (default `main`). See [Git version control](/editor/git). |
| **Variable Manager** | Default view (All, Variables, Lists, Cloud), live update, update interval, and display limits. |

## Experimental

- **Real Layer Indexes** stores layer order without limiting layers to the number of drawables.
- **Case Sensitive Lists** treats `a` and `A` differently, which can speed up list-heavy projects.
- **Enable Stage Resize** lets you drag the stage panel to resize it.
- **Window Animation** adds fade and scale animations to windows.
- **Block Lazy Loading** renders only blocks near the visible workspace.
- **Embed Git Repository on Save** packs the Fractch tree and `.git` into the `.sb3`. Leave it off for a plain file.

## Language and desktop

**Language** changes the interface language. **Keyboard Shortcuts** opens the [shortcut manager](/editor/shortcuts). The desktop app's **Desktop** page adds update notifications, microphone and camera device choices, background behaviour, and more.

## Settings, themes, and projects

Most settings are stored in the browser. **Store settings in project** writes them into the project instead, so other people get the same runtime options. Addon settings are separate and live on the [Addons](/editor/addons) page.

## See also

- [Themes](/editor/themes) and [addons](/editor/addons)
- [The menu bar](/editor/menu-bar)
- [Custom FPS](/advanced/custom-fps), [custom stage size](/advanced/custom-stage-size), and [removing limits](/advanced/remove-limits)
