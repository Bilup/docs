---
title: Deploying
sidebar_position: 6
---

# Deploying

The editor is a static site. A production build is a folder of HTML, JavaScript, and assets that can be served by any static host. This page covers how that folder is produced, how Bilup publishes it, and how this docs site is built. It matters if you run your own instance; contributing to the code does not require it.

## Build output

From `scratch-gui`:

```bash
pnpm run build
```

The build is already production mode. It writes:

- `build/` with `editor.html`, `index.html`, `player.html`, `fullscreen.html`, `embed.html`, and `addons.html`, plus chunks and assets.
- `dist/scratch-gui.js`, the UMD library build.

Everything under `build/` is static. The only external dependencies are the APIs the frontend calls.

## The official pipeline

Deployment is wired in `scratch-gui/.github/workflows/CI.yml`. It runs on pushes and pull requests, excluding the `sync-mw`, `web`, and `sync-mw-web` branches.

The build job:

1. Installs pnpm 10 and Node 20.
2. Configures git to use HTTPS for GitHub dependencies.
3. Runs `pnpm install` and `pnpm run build`.
4. Uploads `static/microbit`, `src/generated`, and `build` as artifacts.

On a push to `develop`, a deploy job runs next:

- It commits the built artifacts to a `develop-builds` branch.
- It checks out the `web` branch (or creates an orphan), clears it, copies the contents of `build/` to the root, restores old JS chunks so in-flight page loads do not break, copies `functions/` to the root, and force-pushes.

The comment in the workflow states that the `web` branch is what `com.bilup.org` is served from, via Cloudflare Pages. That is why `functions/` has to sit at the repository root there: `functions/_middleware.js` and `functions/api` only run from that location.

## The manual deploy script

`scratch-gui` also has a local `deploy` script:

```bash
pnpm run deploy
```

It builds, adds `build/.nojekyll`, copies `functions/` into the build, and uses the `gh-pages` package to push `build/` to a `gh-pages` branch. This is a separate path from CI. Do not expect it to update the `web` branch.

## Routing you must reproduce

One build serves several apps from one set of files. If you host it yourself, keep these rules:

| Request | Serve |
| --- | --- |
| `/` | `index.html` (the community bundle redirects to the editor) |
| `/editor`, `/editor.html` | `editor.html` |
| `/embed`, `/embed.html` | `embed.html` |
| `/<id>/embed` | Embed player, or `index.html` which redirects |
| Client routes such as `/explore`, `/project/:id` | `index.html` |

The dev server applies these rewrites through `historyApiFallback`. The deployed Cloudflare setup uses `functions/_middleware.js`. On another host, configure equivalent rewrites or deep links will 404 on reload.

`functions/_middleware.js` uses `HTMLRewriter`, so it is Cloudflare-specific. The `functions/api` directory holds API proxy handlers for the same environment.

## Hosting the build yourself

Any static host works: a web server, object storage with static hosting, or a CDN. Two details:

- Serve `build/` as the site root, not a subdirectory, unless you also set `ROOT` at build time.
- Reproduce the routing above. A plain file server needs a fallback to `index.html` for client routes and explicit rules for the HTML entry points.

The editor does not need the community backend to load a project from a file, but sign-in, publishing, comments, and account features call `https://api.bilup.org/api` and `https://api.accounts.bilup.org`. Those services are separate Go deployments; see [Project Structure](/contributing/project-structure).

## This documentation site

The docs site is Docusaurus 3:

```bash
cd docs
npm ci
npm run build
```

The output is `docs/build/`. `package.json` also has `npm run deploy`, which runs `docusaurus deploy`.

GitHub Actions in `docs/.github/workflows/` does not publish the site. It contains:

- `validate.yml`, which runs `npm ci` and `npm run build` on every pull request.
- `package.yml`, a scheduled job that regenerates `package-lock.json` and commits it.

So a docs pull request is checked by a real build, and the lockfile is refreshed monthly. Publication itself is not defined in this repository's workflows.

## See also

- [Building and Running](/contributing/building-running)
- [Project Structure](/contributing/project-structure)
- [Contribution Guidelines](/contributing/guidelines)
