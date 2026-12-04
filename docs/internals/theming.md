---
title: Theming
sidebar_position: 6
---

# Theming

A Bilup theme is a set of colour choices that become CSS custom properties on the document, plus block colours for the workspace. This page describes how a theme is represented, where it is stored, how it is applied, and how Frosted Glass uses the same pipeline.

The engine lives in `src/lib/themes/`.

## What a theme is

A theme is an instance of the `Theme` class in `src/lib/themes/index.js`. Its constructor takes:

- `accent`: an accent name resolved through `ACCENT_MAP` (`src/lib/themes/accents.js`, with one file per accent in `accent/`).
- `gui`: one of `light`, `dark`, or `midnight`, resolved through `GUI_MAP` (`src/lib/themes/gui.js`, files in `gui/`).
- `blocks`: one of `three` (the default), `dark`, `high-contrast`, or `custom`, resolved through `BLOCKS_MAP`.
- `menuBarAlign`, `wallpaper`, `fonts`, and an `appearance` object for finer visual options.
- `name`, used to label custom themes.

`Theme` is immutable. `set(property, value)` and `setAppearance(changes)` return a new `Theme` rather than mutating the old one, which is what lets React compare themes by reference and re-apply only when something changed.

The class computes derived colours on demand:

```js
getGuiColors()   // accent + GUI + block colours, merged with defaultsDeep
getBlockColors() // block palette
isDark()         // getGuiColors()['color-scheme'] === 'dark'
```

`Theme.defaults` is created once per GUI theme (`light`, `dark`, `midnight`), so `Theme.defaults.dark` is a ready-made object.

## Detecting the starting theme

`src/lib/themes/themePersistance.js` decides which theme to use at boot. It reads `localStorage` key `tw:theme` and handles several cases:

- Legacy values `"light"` and `"dark"` are migrated to the matching default theme.
- `{isCustom: true, customThemeUuid}` restores a saved custom theme.
- `{inlineCustomTheme}` imports a theme that was embedded elsewhere.
- A plain object of `accent`, `gui`, `blocks`, `menuBarAlign`, `wallpaper`, `fonts`, and `appearance` is rebuilt into a `Theme`.

With nothing stored, it uses system preferences: `prefers-contrast: more` and `prefers-color-scheme: dark`. It also listens for `storage` events so a theme change in another tab is reapplied.

Only non-default values are written back. If everything matches the system theme, the key is removed.

## Applying a theme: CSS custom properties

`applyGuiColors(theme)` in `src/lib/themes/guiHelpers.js` writes onto `document.documentElement`:

1. Every light-theme colour as `--<name>-default`, so a missing value still has a fallback.
2. Every resolved GUI colour as `--<name>`, for example `--ui-primary`, `--looks-secondary`, `--text-primary`.
3. `--ui-primary-rgb` when `ui-primary` is a hex colour, for translucent overlays.
4. Block colours as `--editorTheme3-*`: `blockText`, `inputColor`, `inputColor-text`, and per category `primary`, `secondary`, `tertiary`, `field-background`. Workspace colours add `--editorTheme3-workspace-background`, `-toolbox-background`, `-toolbox-text`, `-flyout-background`, `-flyout-text`, `-scrollbar`, and `-grid-color`.
5. The menu-bar background, and a readable foreground chosen from its relative luminance. `--accent-foreground` is chosen the same way.
6. The `<meta name="theme-color">` tag, so browser chrome matches.
7. The wallpaper, theme fonts, and the `window.Recolor` object used by recolourable icons. Addons can register `AddonHooks.recolorCallbacks` to react.

Because the properties are set on `documentElement` with bare names, any component consumes them with `var(--text-primary)`. That is also why the community site prefixes its own properties with `--mw-`: an unprefixed name would collide with the editor's.

`TWThemeManagerHOC` (`src/containers/tw-theme-manager-hoc.jsx`) calls `applyTheme` when the theme object changes. The `theme` reducer (`src/reducers/theme.js`) applies the initial colours before React renders, so the first paint is already correct.

## Recoloring blocks

The interface restyles from CSS variables, but the workspace is drawn by scratch-blocks, which needs to be rebuilt for a new palette. `Theme#getBlocksThemeId()` returns `${blocks}-${blocksMediaFolder}`, and `src/components/gui/gui.jsx` uses it in the `Blocks` key:

```jsx
key={`${blocksId}/${theme.getBlocksThemeId()}`}
```

Changing block colours therefore remounts the workspace instead of mutating it. Not every palette should affect the stage: `getStageBlockColors()` returns the theme's own colours only when `BLOCKS_MAP[blocks].useForStage` is true. `dark` and `custom` fall back to the light palette.

The `custom` palette is filled at runtime by the `editor-theme3` addon.

## Custom themes

`src/lib/themes/custom-themes.js` defines `CustomTheme extends Theme` and `customThemeManager`. A custom theme gets a UUID and can be exported and imported as JSON. The library is stored under `tw:custom-themes`, with a limit of 50 themes. The manager can create, update, remove, list, import, and export themes, including gradient accents.

A project can carry a theme. The `mwProjectTheme` slice holds `visible`, `bilupTheme`, `promptKey`, and `dontAskAgain`, and `src/containers/mw-project-theme-modal.jsx` renders the prompt. Accepting it applies the theme without changing the user's saved default.

## Frosted Glass

Frosted Glass is a separate visual effect, not a `Theme` subclass. It lives in `src/lib/bl-frosted-glass.js` and stores its settings under `bl:frosted-glass`.

The implementation is a single `<style id="bl-frosted-glass">` node containing static rules that reference `--fg-*` variables. Changing a parameter rewrites the variable block, so the browser recomputes incrementally. There is no `MutationObserver`: the v2 engine relies on stable selectors, and the theme system calls `applyFrostedGlass` again whenever the theme changes. The older implementation is kept in `bl-frosted-glass-legacy.js`.

Settings are `enabled`, `blurRadius`, `opacity`, `themeBoost`, `saturation`, `edgeHighlight`, `lowPower`, and `targets`. `targets` is `null` for all, or a list drawn from seven ids: `window`, `alert`, `notification`, `toast`, `menu-bar-menu`, `context-menu`, and `popover`. Three presets (`light`, `standard`, `rich`) set a full parameter group. The settings UI is `src/components/tw-settings-modal/frosted-glass-page.jsx`.

The glass tint follows the theme: it reads `--color-scheme` from the document, then uses black for dark themes and white for light ones. Dark themes add `themeBoost` to the opacity. `applyGlassToDoc` injects the same rules into the addon settings iframe, which is a separate document and cannot inherit the editor's style node.

## See also

- [Architecture](/internals/architecture)
- [State Management](/internals/state)
- [The Addons System](/internals/addons-system)
- [Themes](/editor/themes)
