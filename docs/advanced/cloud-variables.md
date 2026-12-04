---
title: Cloud Variables
sidebar_position: 1
---

# Cloud Variables

A cloud variable is a variable whose value is held by a server and shared with everyone running the same project. Projects use them for leaderboards, counters, and simple multiplayer.

Scratch keeps cloud variables on its own servers and only for projects on scratch.mit.edu. Bilup uses a separate server, so a Bilup cloud variable is **not** the same variable as a Scratch one, even for the same project. Bilup warns under any project that uses them: *"Bilup's cloud variables are not connected to Scratch's. Anyone can change their username to anything, so beware of impersonation."*

## Creating a cloud variable

1. Open **Variables** and choose **Make a Variable**.
2. Enter a name and tick **Cloud variable (stored on server)**. This forces the variable to be global, because only the stage owns cloud data.
3. Confirm. The name gets the cloud prefix (`☁`).

Cloud variables are numbers. Bilup sends the value without converting it, and `change variable by` converts both sides before sending. Encode text as digits and decode it in the receiving project.

## When the connection is made

The editor does not connect just because a variable exists. All of these must be true:

- The project has an ID. A local `.sb3` or a new unsaved project has none and cannot connect; the variable still works locally.
- A username is set. Change it from **Edit → Change Username**, or pass [`username`](/advanced/url-parameters#accounts-and-cloud) in the URL. In an embed, a random name is generated unless you set one.
- **Disable Cloud Variables** is off. This switch is in Settings under **General → Remove Limits**, and in the **Edit** menu.
- The project actually contains cloud data, and you are not editing someone else's project without save permission.

If cloud variables are unavailable, the **Make a Variable** dialog says: *"Although you can create cloud variables, they won't work unless this project is uploaded to Scratch or converted using a tool like the Packager."* Saving the project to Bilup gives it an ID and clears the problem.

Bilup does not impose Scratch's limit of 10 cloud variables. The runtime limit is set to `Infinity`, though the dialog still warns when a new variable would take the project past 10, because a project uploaded to Scratch would lose the extra variables.

## Choosing a server

The default server is `wss://clouddata.turbowarp.org`. Change it in Settings under **General → Cloud Service → Cloud Variable Server**. The value must start with `ws://` or `wss://`; anything else is rejected and the field keeps its old value. The same setting can be passed as the [`cloud_host`](/advanced/url-parameters#accounts-and-cloud) URL parameter, and Bilup writes that parameter into the address bar when you change the setting.

Under a project that uses cloud variables, Bilup shows a small cloud badge with two hosts to pick from:

| Label | Host |
| --- | --- |
| US East (TurboWarp) | `wss://clouddata.turbowarp.org` |
| EU (9gr) | `wss://clouddata-eu.turbowarp.org` |

A custom host is shown as "Using a custom cloud variable server". The badge only appears when the project has an ID.

## The protocol

Bilup talks to the server over a WebSocket. Each message is one JSON object followed by a newline, sent at most once every 50 ms. The methods are:

| Method | Fields | Meaning |
| --- | --- | --- |
| `handshake` | `user`, `project_id` | Sent as soon as the socket opens. |
| `create` | `name`, `value` | Registers a cloud variable with the server. |
| `set` | `name`, `value` | Updates a value. |
| `rename` | `name`, `new_name` | Renames a variable. |
| `delete` | `name` | Removes a variable. |

A `set` from the client looks like this:

```json
{"method":"set","user":"alice","project_id":"123456789","name":"☁ score","value":42}
```

The server broadcasts changes in the same shape, and Bilup applies a received `set` to the matching variable. Matching is by name, so renaming is a server operation, not a local edit.

The server can close the socket with a code that changes what Bilup does next:

| Code | Meaning | Reconnect? |
| --- | --- | --- |
| `4002` | Username error | No. Bilup opens the username dialog. |
| `4003` | Server full | No. |
| `4004` | Project unavailable | No. |
| Anything else | Temporary failure | Yes, with exponential backoff and jitter. |

## Caveats

- **Identity is a name, not an account.** The protocol has no password or token, so anyone can claim any username and write to the same variables. Never store anything private.
- **Cloud data is shared per project ID.** Two projects with the same ID write to the same variable names.
- **Do not treat it as storage.** Values live on the server; Bilup keeps only the local copy it is showing.
- **A local file will not sync.** If a cloud variable "does nothing", check first that the project has an ID.

## Verifying it works

Open the project in two tabs, set different usernames, and change the variable in one. The other should update within a fraction of a second. If it does not, check the badge, the username, and the **Cloud Variable Server** field in that order.

## See also

- [URL Parameters](/advanced/url-parameters#accounts-and-cloud) for `cloud_host` and `username`
- [Editor settings](/editor/settings)
- [Packager: special cloud behaviours](/packager/special-cloud-behaviors)
