---
title: Project management
sidebar_position: 11
---

This page follows a project from a blank editor to a shared community page. You can edit and save without an account. An account adds the community features: saving to Bilup, publishing, comments, and your project list.

## New projects and local files

**File → New** replaces the workspace with a blank project. If the current project has unsaved changes, Bilup warns you first.

**File → Save now** (`Ctrl+S`) writes an `.sb3` file to your computer. Bilup always downloads a new file; it does not overwrite a previous download or a published project. **Save as a copy** (`Ctrl+Shift+S`) creates a separate copy of the project, leaving the original untouched.

**File → Load from computer** (`Ctrl+O`) opens an `.sb3` from disk. The format is a ZIP containing `project.json` plus every costume and sound, so the file is self-contained and works in Scratch, TurboWarp, and Bilup.

The desktop app also handles `.sb3`, `.sb2`, and `.sb` files through native file dialogs.

## Saving to Bilup

Saving to Bilup uses the **Save to Bilup** window. When you are signed in with [Bilup Accounts](/getting-started/introduction), the window shows the project title and thumbnail. You can use the current stage as the thumbnail or upload an image, then choose **Save**.

The window is explicit about the result: the project is saved to Bilup and stays private until you share it from its project page. Saving is an upload, not a publication.

You can also upload an existing file: **My Stuff → Upload .sb3** creates a project from the file. The same window is used when you remix someone else's project, where the button reads **Remix**.

Re-saving an existing project updates it in place. Bilup builds a sparse archive, so costumes and sounds the server already has are not uploaded again.

## Uploading, sharing, and visibility

These are separate states:

| State | Meaning |
| --- | --- |
| **Unshared (Draft)** | Saved to your account, not visible to others. |
| **Unlisted** | Reachable by link, but not listed in public browsing. |
| **Shared** | Published on the community site with a public project page. |

A project page has a player, the project title and thumbnail, the owner, statistics, and actions. The owner can edit the title, thumbnail, and instructions, and can turn comments on or off. The page also shows when the project was shared and whether it is public or private.

Publishing is the act of sharing. Uploading alone does not put the project in Explore or on your profile.

## Remixing

**File → Remix** creates an editable copy of the current project. **Remix to Bilup** does the same for a Bilup project you do not own: Bilup creates a remix under your account and credits the original.

On a project page, **Remixes** shows a remix tree: the original at the root and each remix branching from the project it came from. This records lineage even when a remix is several generations deep.

## Comments, hearts, and saved projects

A shared project page has a **Comments** tab. Signed-in users can comment and reply; the owner can turn comments off. Comments can be reacted to.

The heart button records a **heart** (a love) on the project. Hearts appear in the project statistics and on the **Leaderboard**. The opposite reaction is a broken heart.

**My Stuff** is your project dashboard. It lists your projects with their status and views, and includes:

- **My Library** — projects you saved or bought.
- **My Loved** — projects you hearted.

The dashboard also shows weekly and total views, hearts, credits earned, storage used, and your upload quota. Resetting the quota costs credits.

## Wallet, rewards, and cosmetics

**Wallet** shows your credit balance, money received and given in donations, and purchase history. **Claim daily** collects the daily credit reward; if you already claimed today, the page tells you how many hours remain.

Credits are used for paid projects, donations, quota resets, and gifts. Cosmetics and gifts arrive as notifications, and a gift notification names the cosmetic or item. Account permissions, tokens, and connected apps are managed on [accounts.bilup.org](https://accounts.bilup.org).

## Notifications, leaderboard, and credits

**Notifications** collects community activity: hearts, comments, replies, follows, mentions, remixes, purchases, donations, group invitations, moderation messages, announcements, and cosmetic or item gifts. Each entry links to the project, profile, or item it concerns.

**Leaderboard** ranks accounts by loves, views, or followers, depending on the selected board.

**Credits** is the attribution page. It lists the projects and people Bilup is built on: TurboWarp, Scratch and its contributors, addon authors, the extension gallery, documentation, and translators.

## Account permissions

Your Bilup account is the same identity across the editor, the community, and git hosting. Signing in enables presence in [live collaboration](/editor/collaboration), cloud settings and themes, and Bilup Accounts Git on `git.bilup.org`.

The account site controls which permissions an application receives and lets you review or revoke tokens.

## Safety nets

[Restore points](/editor/restore-points) snapshot the project in your browser, and **Autosave** can re-save a project on a timer. Neither replaces a deliberate save or an export you keep.

## See also

- [The menu bar](/editor/menu-bar)
- [Restore points and autosave](/editor/restore-points)
- [Git version control](/editor/git)
- [Packaging a project](/editor/packaging)
