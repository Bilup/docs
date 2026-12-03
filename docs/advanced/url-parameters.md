---
title: URL Parameters
sidebar_position: 3
---

# URL Parameters

Bilup reads options from the query string when a page loads. A parameter can switch a feature on or set a value, which makes a link reproducible and lets an embed carry the right options.

The syntax is standard: `?` starts the query, `name=value` pairs are joined with `&`, and a switch has no value.

```
https://com.bilup.org/123456789?turbo&fps=60&username=alice
```

The parameters work in the editor at `/editor.html`, the player, and the embed player, except where noted. They are applied once at startup; changing a setting later can rewrite the URL, so a link copied from the address bar reflects the current state.

## Loading a project

| Parameter | Effect | Example |
| --- | --- | --- |
| Project ID (path) | Loads a project by numeric ID. | `https://com.bilup.org/123456789` |
| `project_url` | Loads a `.sb3` or `project.json` from a direct URL. The host must allow [CORS](/advanced/cors); `https://` is assumed if you omit the protocol. | `?project_url=https://example.com/project.sb3` |
| `clone` | Clones a project from a git repository before opening it. | `?clone=https://git.bilup.org/user/repo.git` |
| `token` | Supplies a Scratch project token when loading by ID, instead of asking the metadata service for one. | `?token=abc123` |

`project_url` and a project ID are alternatives. With both `project_url` and `platform_project`, the embed treats them as one project: the ID names it and the URL supplies the data.

## Runtime

| Parameter | Effect | Example |
| --- | --- | --- |
| `fps` | Sets the [frame rate](/advanced/custom-fps). Accepts `0` or a positive number; a negative value is rejected with an alert. | `?fps=60` |
| `60fps` | Old switch for 60 FPS. Ignored when `fps` is present. Bilup removes it when it updates the URL itself. | `?60fps` |
| `turbo` | Turns on turbo mode. | `?turbo` |
| `interpolate` | Turns on [interpolation](/advanced/interpolation). | `?interpolate` |
| `hqpen` | Turns on [High Quality Pen](/advanced/high-quality-pen). | `?hqpen` |
| `nocompile` | [Disables the compiler](/advanced/disable-compiler). | `?nocompile` |
| `stuck` | Turns on the [Warp Timer](/advanced/warp-timer). `warp_timer` is accepted as an alias. | `?stuck` |
| `clones` | Sets the maximum number of clones. Must be a number of 0 or more; anything else shows an alert and is ignored. | `?clones=1000` |
| `offscreen` | [Removes fencing](/advanced/remove-fencing) so sprites can leave the stage. | `?offscreen` |
| `limitless` | [Removes miscellaneous limits](/advanced/remove-limits). | `?limitless` |

`fps=0` follows the display's refresh rate: the runtime steps once per animation frame, and stepping and drawing stop while the tab is hidden. Settings rejects 0, so the URL is the only way to set it.

## Display

| Parameter | Effect | Example |
| --- | --- | --- |
| `size` | Sets a [custom stage size](/advanced/custom-stage-size) as `WIDTHxHEIGHT`. Read once at startup. | `?size=640x360` |
| `scale` | In fullscreen, caps the stage width at `scale` times the stage's own width. `scale=1` keeps it at native size. | `?scale=1` |
| `fullscreen-background` | Sets the colour behind the stage in fullscreen. The value is CSS, so escape `#` as `%23`. | `?fullscreen-background=%23111` |
| `startFullscreen` | Enters fullscreen once, then removes itself from the URL so a later refresh does not force it again. | `?startFullscreen` |

`size` is clamped to between 1 and 4096 pixels on each side. The Settings fields are labelled 0–1024, but they use the same 4096 ceiling, so both paths accept the same range.

## Accounts and cloud {#accounts-and-cloud}

| Parameter | Effect | Example |
| --- | --- | --- |
| `username` | Sets the name used by the `username` block and by [cloud variables](/advanced/cloud-variables). It is not written to local storage. | `?username=alice` |
| `cloud_host` | Points cloud variables at another WebSocket server. The editor writes this parameter when you change **Cloud Variable Server**. | `?cloud_host=wss://clouddata.turbowarp.org` |

The default cloud host is `wss://clouddata.turbowarp.org`. Cloud variables only connect when the project has an ID, so a project opened from a local file will not sync even with a username and host set.

## Collaboration

| Parameter | Effect | Example |
| --- | --- | --- |
| `room` | Joins a [live collaboration](/editor/collaboration) room once a username exists. Bilup removes `room` and `username` from the URL after reading them. | `?room=ABCD12` |

## Extensions {#extension}

| Parameter | Effect | Example |
| --- | --- | --- |
| `extension` | Loads an extension from a URL. Repeat it to load several. Each one goes through the usual extension security prompt unless it is already trusted. | `?extension=https://example.com/a.js` |

```
https://com.bilup.org/?extension=https://example.com/a.js&extension=https://example.com/b.js
```

## Embed-only parameters

These are read by the [embed player](/advanced/embedding) only.

| Parameter | Effect | Example |
| --- | --- | --- |
| `autoplay` | Starts the project and presses the green flag after it loads. | `?autoplay` |
| `addons` | Starts the addon system inside the embed. It is a switch, not a list. | `?addons` |
| `settings-button` | Adds an **Open settings** button to the embed's stage header. | `?settings-button` |

Sound still cannot start before the viewer interacts with the page, so `autoplay` starts the scripts but does not bypass the browser's audio policy.

## See also

- [Embedding](/advanced/embedding)
- [Cloud Variables](/advanced/cloud-variables)
- [CORS](/advanced/cors)
- [Editor settings](/editor/settings)
