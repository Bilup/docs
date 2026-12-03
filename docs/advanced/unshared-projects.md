---
title: Unshared Projects
sidebar_position: 5
---

# Unshared Projects

An unshared project on Scratch cannot be opened by ID in Bilup. The runtime asks Scratch for the project data, Scratch refuses, and Bilup reports that the project is probably unshared. This is a Scratch restriction, not a Bilup setting.

:::warning
Any website other than scratch.mit.edu that asks for your Scratch password is a scam, even if it promises to open your unshared projects. There is no legitimate exception. Entering your password there gives the account away.
:::

The editor also shows this message when a lookup fails:

> Unshared projects are no longer visible.

It adds: *"If the project was shared recently, this message may appear incorrectly for a few minutes."* If you just shared a project, wait a little before assuming it is broken.

## Why it happens

Scratch does not serve project data to anonymous requests without a **project token**. For a shared project, Bilup can look up the project's metadata and read the token from it, then load the project file with that token. For an unshared project the metadata lookup fails, so there is no token and no data.

Being signed in to Scratch in the same browser does not help. Bilup runs on `com.bilup.org`, not `scratch.mit.edu`; it has no access to your Scratch cookies, and it does not ask for your password. The only party that can obtain a token for an unshared project is Scratch itself, for its owner.

This is deliberate. Before tokens, an unshared project was effectively public to anyone who knew its ID, which leaked a lot of unfinished and personal work.

## What to do instead

**Open your own file.** In the Scratch editor, use **File → Save to your computer** to download the `.sb3`, then open it in Bilup with **File → Load from your computer**. Work in Bilup and upload the result back to Scratch when you are ready. Keep a copy of the file; a browser tab is not a backup.

**Share the project.** Sharing unfinished work is allowed. Once shared, the normal ID lookup works and the project opens in Bilup.

**Collaborate without Scratch.** Bilup has built-in [live collaboration](/editor/collaboration) that does not depend on Scratch accounts or project IDs. It is still alpha, so keep restore points.

**Embed or package.** Share the project first, or download the `.sb3` and use the [Packager](/packager/overview) to build a standalone file you [can embed](/packager/embedding). An unshared project cannot be embedded by ID, because the embed player uses the same lookup.

## The one exception: a token you already have

Bilup accepts a project token in the URL:

```
https://com.bilup.org/123456789?token=abcdef
```

If you have a valid token for that project, this is how you supply it. Bilup cannot obtain one for an unshared project on your behalf, and it will not ask Scratch for your credentials. Do not paste a token into a link you share; it grants access to the project while it is valid.

## For tool developers

The sequence Bilup uses for a project loaded by ID is:

1. Look up metadata for the ID through a public mirror. Bilup tries `https://trampoline.turbowarp.org/api/projects/<id>` and falls back to `https://trampoline.turbowarp.xyz/api/projects/<id>`.
2. Read `project_token` from the response.
3. Fetch the project data from the project host with that token appended, for example `https://projects.scratch.mit.edu/<id>?token=<token>`.

If step 1 returns 404, Bilup treats the project as unshared and stops. It does not fall back to an unauthenticated download, because there is nothing to download.

A browser tool has to be able to read both responses. If a mirror or host does not allow cross-origin reads, the browser blocks the response even though the server answered; that is [CORS](/advanced/cors), and it is a separate problem from sharing. A server-side tool is not subject to CORS and can call the endpoints directly.

## See also

- [Collaboration](/editor/collaboration)
- [Embedding](/advanced/embedding)
- [Bilup Packager](/packager/overview)
- [CORS](/advanced/cors)
