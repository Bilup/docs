---
title: Testing
sidebar_position: 4
---

# Testing

Bilup keeps Scratch's test setup: Jest in scratch-gui and tap in scratch-vm. This page lists the scripts that actually exist and what they run.

## scratch-gui

All commands run from `scratch-gui`. The scripts are defined in `package.json`:

| Script | Command it runs | What it covers |
| --- | --- | --- |
| `test` | `test:lint`, `test:unit`, `build`, `test:integration` | The full chain, including a production build |
| `test:lint` | `eslint . --ext .js,.jsx` | Lint only |
| `test:unit` | `jest test/unit/addons` | Addon unit tests only |
| `test:collab` | `jest --config jest.collab.config.js` | Collaboration engine |
| `test:smoke` | `jest --runInBand test/smoke` | Browser smoke tests |
| `test:integration` | `jest --maxWorkers=4 test/integration` | Selenium integration tests |

`pnpm test` is heavy: it lints, runs the addon suite, builds the editor, then starts a browser. During development, run the narrow script instead.

### Unit tests

`test/unit/` contains far more than the addon suite: there are directories for `components`, `containers`, `reducers`, `themes`, `git`, `lib`, `rotur`, and `collaboration`. Only two of those groups have a script: `test:unit` runs `test/unit/addons`, and `test:collab` runs `test/unit/collaboration` with its own config.

To run any other file or directory, call Jest directly:

```bash
npx jest test/unit/reducers
npx jest test/unit/themes
npx jest test/unit/addons/<file>.test.js
```

`test:collab` uses `jest.collab.config.js`, which skips the enzyme/jsdom setup and maps CSS imports to a stub. That is why it can run the pure-logic collaboration tests without a DOM.

### Integration tests

Integration tests drive a real build with Selenium and chromedriver. They need a build first:

```bash
pnpm run build
pnpm run test:integration
```

`chromedriver` is pinned in `devDependencies` (117.0.3). If it does not match your installed Chrome, install a matching version. To watch the browser, set `USE_HEADLESS=no`:

```bash
USE_HEADLESS=no npx jest --runInBand test/integration/blocks.test.js
```

`--runInBand` is useful when you run one file, because the suite starts real browser sessions.

## scratch-vm

The VM uses tap and npm:

```bash
npm run test             # lint + tap
npm run tap              # unit and integration tests
npm run tap:unit
npm run tap:integration
npx tap test/unit/<file>.js
```

`npm run coverage` writes an lcov report over `test/unit` and `test/integration`. The tap config in `package.json` sets a 300-second timeout and modest coverage thresholds.

The VM is where blocks and the compiler live, so this is the suite to run when you change runtime behaviour. When you add or change a block, add or update a fixture under `test/` so the behaviour is pinned.

## What to run for a change

| Change | Run |
| --- | --- |
| A React component or container | `npx jest test/unit/components` or the matching path |
| A reducer, selector, or action creator | `npx jest test/unit/reducers` |
| The theme engine | `npx jest test/unit/themes` |
| Live collaboration | `pnpm run test:collab` |
| An addon | `pnpm run test:unit` |
| A block, the compiler, or runtime options | `cd scratch-vm && npm run tap:unit` |
| Anything that needs a loaded project in a browser | `pnpm run build` then `pnpm run test:integration` |
| Docs | `npm run build` in `docs` |

At minimum, lint must pass and the editor must build before you open a pull request.

## See also

- [Building and Running](/contributing/building-running)
- [Contribution Guidelines](/contributing/guidelines)
- [Deploying](/contributing/deploying)
