---
title: Special Cloud Behaviors
sidebar_position: 5
slug: /packager/special-cloud-behaviors
---

# Special cloud behaviors

:::info
This is a [Bilup Packager](/packager/overview) option.
:::

Special cloud behaviors give a few reserved [cloud variable](/advanced/cloud-variables) names a
meaning outside the project: they read the page, navigate, set the username, or run code. The
feature follows the same idea as HTMLifier. Turn it on with
`cloudVariables.specialCloudBehaviors` in the packager's Cloud variables section.

To use one, create a normal cloud variable with the exact name in the table. The `☁` prefix is part
of the name; for `☁ url`, the variable is literally named `☁ url`.

Enabling the option routes each reserved name to the packager's provider instead of the network and
local-storage providers. Those names are therefore never synced or stored, and they do not count
as normal cloud traffic.

## Read-only

| Name | Value |
| --- | --- |
| `☁ url` | The page URL, written once when the project starts. Writing to it does nothing. |
| `☁ pasted` | Text the user pastes onto the page (`paste` event). |

## Actions

| Name | Effect when set |
| --- | --- |
| `☁ redirect` | Navigate the current tab to the value |
| `☁ open link` | Open the value in a new tab |
| `☁ username` | Change the name returned by the Sensing `username` block |
| `☁ set clipboard` | Copy the value to the clipboard |
| `☁ room id` | Change the project ID used for cloud sync |

Details that matter in practice:

- Both navigation variables accept only `http:`, `https:`, `data:`, `file:`, and `mailto:` URLs.
  Anything else is ignored. A `data:` URL opens in a new tab, because browsers block top-level
  navigation to `data:`. A `mailto:` URL opens in the current tab, because opening it in a new tab
  leaves an empty tab behind.
- `☁ open link` uses `window.open`, so a popup blocker can silently drop it. Trigger it from a
  click or key press in the project if the browser is strict.
- `☁ set clipboard` calls `navigator.clipboard.writeText`. Clipboard writes need permission and a
  secure context; failures are not reported back to the project.
- `☁ room id` builds the new sync ID as `<original project id>-<value>`. Setting it to an empty
  string restores the original ID. Only players with the same resulting ID see each other, which
  makes it a room selector without extra variables. Reconnecting takes a moment, and locally stored
  cloud values are unaffected.

## Running code

### ☁ eval

:::warning
`☁ eval` requires the separate **unsafe** option
(`cloudVariables.unsafeCloudBehaviors`). Unsafe behaviors run arbitrary JavaScript outside the
project sandbox. Depending on the environment, that gives a project full control of the machine,
including installing malware. Leave it off unless you trust the project and need the feature.
:::

Setting `☁ eval` runs the value as JavaScript with `eval`. The result is written to `☁ eval output`;
an exception or rejection is written to `☁ eval error`. Non-primitive results are converted to a
string. If the code returns a Promise, the settled value or rejection is written when it settles, so
the output may not appear on the same frame.

## See also

- [Cloud variables](/advanced/cloud-variables)
- [Packager overview](/packager/overview)
