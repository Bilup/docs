---
title: Themes
sidebar_position: 18
---

Bilup themes change the interface, block colours, accent, menu bar, fonts, and workspace background. You manage them in the **Appearance** group of the [settings window](/editor/settings), and you can save a whole look as a custom theme.

## Interface themes

Open **Settings → Theme**. The page shows three interface themes:

| Theme | Look |
| --- | --- |
| **Light** | Light panels and a light workspace. |
| **Dark** | Dark panels and a dark workspace. |
| **Midnight** | A darker variant for low-light use. |

Selecting a card applies the theme immediately. The same page has **Menu bar colors**: **Use the accent color for the menu bar**, and **Menu bar text** set to Automatic, Light, or Dark.

High Contrast is not an interface theme in this list. It is a block-colour option on the **Blocks** page.

## Accent colours

The **Theme** page lists accent colours under **Accent**. The current palette is one **Colors** group:

Red, Orange, Yellow, Green, Pale Blue, Blue, Purple, Eggplant, and Pink.

The accent colours buttons, tabs, and highlights. To use it on the menu bar, turn on **Use the accent color for the menu bar**.

## Block colours

Open **Settings → Blocks**. The page offers three block palettes:

| Palette | Description |
| --- | --- |
| **Original** | The standard Scratch colours. |
| **High Contrast** | Stronger colours and outlines for readability. |
| **Dark (Beta)** | Darker block colours intended to match a dark interface. |

Below the palette cards, **Customize in Addon Settings** opens the block-colour addon, where you can set individual category colours. The same page has **Cat Hat Blocks**, which draws cat ears and a face on hat blocks, and **Cat eyes follow mouse cursor**. Both take effect after the blocks reload.

## Frosted Glass

**Settings → Frosted Glass** is a separate page for the translucent theme. Turn on **Enable Frosted Glass**, then choose a preset:

- **Light**
- **Standard**
- **Rich**

You can adjust **Blur Intensity**, **Opacity**, **Dark/Light Difference**, **Saturation**, and **Edge Highlight**. **Low Power Mode** uses a solid glass tint on large windows instead of a GPU blur; menus and popups keep the frosted effect.

**Apply To** chooses which surfaces get the effect: **Window**, **Alerts**, **Notification**, **Toast**, **Menu Bar Menus**, **Context Menu**, and **Popover / Panels**.

The page reads settings saved by the earlier Frosted Glass version, so an existing blur, opacity, and dark/light choice carries over.

## Custom themes

**Settings → Custom themes** keeps a library of complete looks. You can:

- **Save current look** — stores your accent, light or dark mode, block colours, wallpaper, and fonts under a name.
- **New gradient** — opens the gradient theme builder.
- **Import** — loads themes from a JSON file.
- **Export all** — downloads every theme in one file.

Each saved theme can be applied, edited, downloaded, or deleted. The library holds up to 50 themes, and imported themes show their author when the file includes one. Themes are stored in the browser, so export them to back up or move them.

### The gradient builder

A gradient theme uses a gradient for the accent and menu bar:

- **Colors** are colour stops on a bar. Drag a stop to move it, click it to change its colour, and add or remove stops.
- **Direction** sets the gradient angle.
- **Presets** start from Sunset, Ocean, Forest, Purple rain, Fire, Aurora, Space, or Cherry.
- **Accent color** is the solid colour used for buttons, tabs, and highlights.
- **Try it on** applies the theme everywhere while you edit it; turn it off to return to your previous look.

Give the theme a name, then **Save theme** or **Save changes**.

## Fonts

**Settings → Fonts** shows the selected font and a **Recently used** list. **Add Font** opens the font manager. Bilup detects Google Fonts by name and loads them when needed; other families are used as system fonts. Remove the selected font to return to the default.

## Wallpaper

**Settings → Wallpaper** sets a background image behind the workspace. Paste an **Image URL** or use **Upload Image**, then adjust **Opacity**, **Darkness**, and **Show Grid**. The page keeps a history of recently used images; select one to reuse it, or choose **None** to remove the wallpaper.

## Menu bar and window styles

Two further pages shape the frame around the editor:

- **Menu Bar** controls **Layout** (left or middle alignment, with separate left-menu and top-right zones) and **Menu Items** (menu labels, block count, costume count, sound count, complexity score, and media recorder).
- **Styles** controls **Tab Style** (MistWarp, TurboWarp, ScratchBox), **Tab Looks** (Default, Icon Only, Text Only), and **Window Style** (MistWarp, macOS, Windows 10). The desktop app cannot use custom window styling.

## Storing a theme in a project

A project can carry its own theme. In [Settings](/editor/settings), open **General**, tick **Store theme in project** under **Danger Zone**, then click **Store settings in project**. The current theme is saved with the project.

When someone opens that project in the editor, a dialog asks whether to apply the project theme or keep the current one, with a **Do not ask again** option. On the community project page, the stored theme is applied to the player and a notice offers **Use my theme**.

## See also

- [Settings](/editor/settings)
- [Addons](/editor/addons)
- [The interface](/editor/interface)
