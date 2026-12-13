# ScanRuler desktop (Windows, Linux)

An Electron wrapper that runs the ScanRuler web app as a standalone Windows
program (and a Linux AppImage), fully offline. It serves the Vite build from `../dist` over an
`app://` scheme so the workers and WebAssembly modules load as on the web.

## Build

```sh
npm ci            # in the repo root, once
cd desktop
npm ci
npm run dist      # builds the web app, then the exes
```

Output in `desktop/release/`:

- `ScanRuler <version>.exe` — portable, no install
- `ScanRuler Setup <version>.exe` — installer

On Linux, `npm run dist:linux` builds `ScanRuler-<version>.AppImage`
instead (an AppImage cannot be built on Windows).

`npm start` runs the app from `../dist` without packaging.

If `ELECTRON_RUN_AS_NODE` is set in your environment, unset it first, or
Electron starts as plain Node.

## Release

CI runs only for releases. Set `version` in `desktop/package.json` (keep it
the same as the root `package.json`), commit, then tag and push:

```sh
git tag desktop-v0.9.2
git push origin desktop-v0.9.2
```

The [Desktop release](../.github/workflows/desktop-release.yml) workflow
runs the tests, builds both exes on Windows and attaches them to a GitHub
release of that tag, then builds the AppImage on Linux and adds it.

## Upstream updates

`upstream` is CNC Kitchen's repo. To take a new version:

```sh
git pull upstream main
```

then bump `desktop/package.json` to the new version, rebuild and test.

## Driving it from an agent

The app pairs with `scanruler-mcp` (`../mcp`) like a browser tab, except that
the pairing link opens the website, so enter the pairing by hand once:

1. `node ../mcp/bin/scanruler-mcp.js --pair` prints the port (7317) and the
   token. Both stay the same between runs.
2. In the app: Settings → Agents, enter them, switch on "Local agent
   connection" and accept the notice.

From then on the app connects whenever an agent has the server running, and
tries again every few seconds while none does. `main.cjs` drops the Origin
header on loopback WebSocket requests: the server refuses an `app://` page,
and admits a connection without an Origin by the token alone.

## Differences from scanruler.com

- Short links (`/s/<name>`) need the website and do not open here.
- The exes are not code-signed; Windows SmartScreen warns on first run.

ScanRuler is AGPL-3.0; see [../LICENSE](../LICENSE).
