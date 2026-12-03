---
title: Building and Running
sidebar_position: 3
---

# Building and Running

This page walks through a local Bilup build. The examples use scratch-gui because that is where most development happens. The VM, desktop app, and docs site have their own steps at the end.

## Prerequisites

- [Git](https://git-scm.com/).
- [Node.js](https://nodejs.org/) 20. The editor CI uses Node 20.
- [pnpm](https://pnpm.io/) 10 for scratch-gui. The repository ships a `pnpm-lock.yaml` (lockfile version 9) and CI installs pnpm 10.
- Room on disk. The editor build and its dependencies take several gigabytes.

The first production build runs `scripts/prepublish.mjs`, which downloads library assets. Give it network access.

## Clone the editor

```bash
mkdir bilup
cd bilup
git clone https://github.com/Bilup/scratch-gui
cd scratch-gui
```

That is enough for UI work. `scratch-gui/package.json` resolves `scratch-vm`, `scratch-render`, `scratch-blocks`, and `scratch-paint` from GitHub branches such as `develop-builds`.

If you also need to change an engine package, clone it as a sibling with the exact directory name:

```bash
cd ..
git clone https://github.com/Bilup/scratch-vm
git clone https://github.com/Bilup/scratch-blocks
git clone https://github.com/Bilup/scratch-render
git clone https://github.com/Bilup/scratch-paint
```

## Install and link

From `scratch-gui`:

```bash
pnpm install
pnpm run link
```

`link` is optional. It replaces the downloaded copies with your local siblings. The script is:

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

Because the script shells out to npm, npm must be on your `PATH` even though the install uses pnpm. If GitHub dependencies fail during install with `Permission denied (publickey)`, configure git to use HTTPS for them, as CI does:

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

There is a `reinstall` script, but it is written for npm: it deletes `node_modules` and `package-lock.json`, then runs `npm i` and `npm run link`. In a pnpm checkout, remove `node_modules` yourself and run `pnpm install` again.

## Run the development server

```bash
pnpm start
```

This runs `webpack-dev-server` on port 8601 unless `PORT` is set. Open [http://localhost:8601/](http://localhost:8601/). The dev server serves the same pages as the production build:

| URL | Page |
| --- | --- |
| `/` or `/editor.html` | Editor |
| `/embed.html` | Embed player |
| `/player.html` | Player |
| `/addons.html` | Addon settings |

## Production build

```bash
pnpm run build
```

The script runs `prepublish`, cleans `build/` and `dist/`, and runs webpack with `NODE_ENV=production` already set. You do not need to prefix the command with `NODE_ENV=production`.

The output is:

- `build/` for the static site and its HTML entry points.
- `dist/scratch-gui.js` for the UMD library build, exported from `src/index.js`.

Deployment is covered in [Deploying](/contributing/deploying).

## Linting

```bash
pnpm run lint       # eslint .
pnpm run test:lint  # eslint . --ext .js,.jsx
```

There is no formatting script in `package.json`. Lint must pass before a pull request is merged.

## scratch-vm

The VM uses npm and its own tap suite:

```bash
cd scratch-vm
npm install
npm run lint
npm run tap            # all tests
npm run tap:unit       # unit tests only
npx tap test/unit/<file>.js
```

Changing a block usually needs a matching test fixture. See [Testing](/contributing/testing).

## Desktop app

The desktop repository has no lockfile. Its README uses npm; its CI installs Yarn. Follow the README for local work:

```bash
git clone --recursive https://github.com/Bilup/desktop
cd desktop
npm i
npm run fetch
npm run webpack:prod
npm run electron:package:dir
```

For development, run the renderer watcher and Electron in two terminals:

```bash
npm run webpack:watch
npm run electron:start
```

Installers are produced by `release-automation/build.mjs`.

## Docs site

This site is Docusaurus 3 and uses npm:

```bash
cd docs
npm install
npm start        # local dev server
npm run build    # production build
```

CI runs `npm ci` and `npm run build` on pull requests; see [Deploying](/contributing/deploying).

## Go services

`api` and `accounts-api` are Go services. They are documented by their own READMEs and are not built with the JavaScript toolchain. See [Contributing Overview](/contributing/overview) for links.

## See also

- [Project Structure](/contributing/project-structure)
- [Testing](/contributing/testing)
- [Deploying](/contributing/deploying)
