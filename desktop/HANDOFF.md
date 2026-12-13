<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# Handoff: ScanRuler desktop fork

State on 13 Dec 2026. The fork is github.com/GhVost/ScanRuler-standalone;
`upstream` is CNCKitchen/scanruler.

## Where things stand

- `main` holds upstream ScanRuler 0.15.0 plus the desktop wrapper (`desktop/`).
- Latest release: [desktop-v0.15.0-2](https://github.com/GhVost/ScanRuler-standalone/releases/tag/desktop-v0.15.0-2),
  with a portable exe, an installer and a Linux AppImage. The AppImage is
  built in CI but has not been run on a Linux machine yet.
- `0.15.0-2` is the desktop build number: the release workflow wants the tag
  to equal `desktop/package.json`'s version, and `desktop-v0.15.0` was
  already published. On the next upstream version go back to plain
  `<upstream version>`.

## Routine: take an upstream update

1. `git fetch upstream && git merge upstream/main`. Upstream rewrites its
   workflows now and then; in a conflict take theirs and put back
   `if: ${{ github.repository == 'CNCKitchen/scanruler' }}` on every job of
   `ci.yml`, so CI stays off on the fork.
2. `npm version <x.y.z> --no-git-tag-version` in `desktop/`.
3. `npm ci && npm test` in the root (about 4000 tests; 13 files skip for want
   of large scans, which is expected).
4. `env -u ELECTRON_RUN_AS_NODE npm run dist` in `desktop/`, start
   `release/win-unpacked/ScanRuler.exe` once.
5. Commit, `git tag desktop-v<x.y.z>`, push `main` and the tag. The
   [release workflow](../.github/workflows/desktop-release.yml) tests, builds
   Windows, makes the release, then adds the AppImage.

The release workflow runs vitest with `--testTimeout=120000`: upstream's 20 s
limit timed out a heavy kernel test (`reOffsetFaces`) on the 2-core runner.

## Changes of our own (beyond upstream)

- `desktop/`: the Electron wrapper (serves `dist/` over `app://`, asks before
  closing with unsaved changes).
- `desktop/main.cjs` drops the Origin header on loopback WebSocket requests,
  so the app can pair with `scanruler-mcp` (the server refuses `app://`).
  Pairing steps are in [README.md](README.md).
- `.github/workflows/desktop-release.yml`: Windows + Linux release on tag.

## Open: Switchyard drives the desktop app

Switchyard 3.2.1 (built by the "Switchyard and bench GUI redesign" session,
waiting for the owner to restart it) has an MCP client in its chat page. It
starts `node C:/Programming/ScanRuler/mcp/bin/scanruler-mcp.js --tools compact
--no-update --out C:/Users/AG/Documents/ScanRuler` from
`C:\Programming\Switchyard\data\tool-servers.json` when "ScanRuler" is picked
under Tools.

Still to do, by the owner:
1. Install 0.15.0-2.
2. `node C:/Programming/ScanRuler/mcp/bin/scanruler-mcp.js --pair`, then in
   the app Settings → Agents: port, token, switch on, accept the notice.
3. Restart Switchyard, pick ScanRuler under Tools, try a request.

Not yet tested end to end: no model has driven the desktop app through
Switchyard. The Electron side was tested (the socket opens with the fix and
is refused without it), and the server's tool list was checked (9 of 12
compact tools are read-only; `scanruler_open`, `scanruler_write` and
`scanruler_batch` ask first).

The stdio-to-HTTP bridge (supergateway) tried earlier is no longer needed
and is stopped.
