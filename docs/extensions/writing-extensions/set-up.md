---
title: Setting up the development server
sidebar_position: 2
---

# Setting up the development server

Develop with the same repository you will submit to, so the paths, headers and checks are the real ones from the start.

## Get the repository

You need Node.js 20 or newer and git. Then:

```bash
git clone https://github.com/Bilup/extensions.git
cd extensions
npm install
```

`npm install` downloads the development server and the type definitions used for autocomplete. If you cannot push to the main repository, fork it on GitHub first and clone your own fork; everything else is the same.

## Start the server

```bash
npm start
```

The terminal prints `Development server is ready on http://localhost:8000/`. Keep it running while you work. It watches `extensions/`, `images/`, `translations/` and the other content folders, rebuilds when a file changes, and sends no-cache headers, so a normal reload is enough to see your edit.

## Create your extension file

Extensions live in `extensions/`. Put new work in a folder of your own, usually your GitHub or Scratch username:

```
extensions/
  your-name/
    timekit.js
```

The folder is only for organisation; other people are still allowed to edit the file, and the name is hard to change later, so pick something you are happy with.

At this point the file can be empty. The development server publishes every `.js` file under `extensions/` at the matching path, whether or not it is registered anywhere yet, so open [http://localhost:8000/your-name/timekit.js](http://localhost:8000/your-name/timekit.js) in a browser. You should get the file back; an empty file shows a blank page. A 404 means the folder or file name does not match the URL.

## Why port 8000 matters

Bilup only runs an extension unsandboxed, without asking, from a short list of trusted addresses. Two of them are:

- `https://extensions.bilup.org/`
- `http://localhost:8000/`

The port has to be exactly `localhost:8000`. `127.0.0.1` and other ports are not trusted, and an extension loaded from there runs [sandboxed](/building-extensions/sandbox), which behaves differently. Testing on port 8000 means you test what the gallery will actually run.

## Load it in the editor

In [the editor](https://com.bilup.org/editor), open **Add Extension**, scroll to the bottom and choose **Custom Extension**, then paste the URL:

```
http://localhost:8000/your-name/timekit.js
```

A faster loop is the `?extension` URL parameter, which loads the extension as soon as the editor opens:

```
https://com.bilup.org/editor?extension=http://localhost:8000/your-name/timekit.js
```

Because the address is trusted, there is no security prompt and no checkbox to tick; the extension gets full access. That is convenient, and it is the same access it has after it is published.

If the category does not appear at the bottom of the block palette, the extension failed to load. Open the developer console: a syntax error, an exception while loading, an empty or unreachable URL and an ad blocker blocking `localhost` all show up there.

## Work on a branch

Keep `main` clean and do the work on a branch, so the pull request is one tidy set of changes:

```bash
git checkout -b add-timekit
```

## Next steps

Now [write the extension file](/extensions/writing-extensions/first-blocks).
