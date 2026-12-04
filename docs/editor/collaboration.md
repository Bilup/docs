---
title: Live collaboration
sidebar_position: 23
---

Live collaboration lets several people edit the same project at once. The editor connects participants over WebRTC data channels using **PeerJS**, with a signalling server introducing peers to each other. Edits to blocks, sprites, costumes, and sounds are sent as operations and applied in each participant's editor.

:::warning
Live collaboration is alpha. The window says the feature is in early development and that projects may get corrupted or broken. Keep [restore points](/editor/restore-points) or a saved copy while you use it.
:::

## Opening the window

Choose **Tools → Live Collaboration**. The window shows the name you will appear as, then two options:

- **Join an Existing Room** — enter a Room ID and choose **Join Room**.
- **Create a New Room** — choose **Create New Room**; you become the host. The window proposes a room code and lets you confirm it.

A public room opens immediately. A private room waits for the host to approve each person who joins.

## Connection settings

Under **Connection settings** you can point the editor at a different PeerJS signalling server. The fields are **Host**, **Port**, **Key**, **Path**, and **Secure (HTTPS/WSS)**. **Save Settings** stores the values; **Cancel** discards them.

The default is a public PeerServer. A school, lab, or offline event can run its own signalling server with `desktop-extras`, the small CLI from the desktop project. It listens on port 8080 at path `/peerjs`, prints the LAN address, and accepts `--peerjs-port` (or `-p`) to change the port. Enter that host, port, and path in the window so every participant uses the same server.

The signalling server only introduces peers. Project data travels directly over the WebRTC data channels.

## Sharing a room

**Copy Room URL to Share** copies a link to the current editor with a `?room=` parameter. Opening the link joins that room. You can also send the Room ID and let people join from the window.

## During a session

The room header shows the room ID and how many people are connected. The **Connected Users** list shows each person's avatar, name, and a **Host** or **You** badge where it applies. Each row also shows an activity line describing what that person is doing, such as editing code or a costume.

In the workspace, participants see each other's **cursors** with names attached, so you can tell who is working where. The status area in the [menu bar](/editor/menu-bar) also shows collaboration presence.

Press `/` to open the in-session chat. The slash key is the default collaboration chat shortcut; it can be changed in the [shortcut manager](/editor/shortcuts). The window shows the current shortcut under the user list.

## Host controls

The host has extra controls:

- Set the room to **Public Room** (anyone with the code can join) or **Private Room** (people must request approval).
- In a private room, review **Pending Join Requests** and choose **Approve** or **Deny**.
- **Kick** a participant. Their connection closes and they leave the room.

A person waiting to join a private room sees **Waiting for Host Approval** and can cancel the request.

## Privacy

The host relays edits between participants. The window warns that the host can see the IP addresses of people who join. A person who joins can see the host's address, but not the addresses of other members. The notice appears before you host or join, so read it before inviting a class or a public audience.

## When to use git instead

Live collaboration is for editing at the same moment. If people work at different times, use [Git version control](/editor/git) instead: each person commits to a branch, then you merge the branches. Git keeps a history and does not require everyone to be online together.

## See also

- [Git version control](/editor/git)
- [Restore points](/editor/restore-points)
- [The block workspace](/editor/workspace)
- [Keyboard shortcuts](/editor/shortcuts)
