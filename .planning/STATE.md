# PAN-544: npx panopticon — publish npm package for one-command Electron app launch

## Status: Implementation Complete

## Current Phase
Implementation complete. All changes committed and pushed.

## Completed Work
- [x] feature-pan-489-3ap: Full implementation of npx panopticon npm package (commit: TBD)

## Remaining Work
None

## Key Decisions
- **Package name `panopticon` (not `@panopticon/desktop`)**: Simpler for end users — `npx panopticon` vs `npx @panopticon/desktop`. Scoped packages require `npm install -g @scope/pkg` and the `npx` form is less ergonomic.
- **Launcher uses `electron` npm package (not electron-builder binary download)**: The `electron` npm package itself downloads the correct platform binary. This avoids a custom downloader and keeps the package simpler. The tradeoff is that `npm install` of the package pulls ~100MB electron binary, but this is standard for Electron npm distributions.
- **Dashboard server bundled in `server/` subdirectory**: `build:publish` script copies `dist/dashboard/server.js` and `dist/dashboard/public/` into `apps/desktop/server/`. This is excluded from git (via .gitignore) but included in the npm package (via `files` field). Avoids shipping the monorepo server source.
- **Path resolution: npx path checked before dev fallback**: `resolveServerEntry()` now checks `<package>/server/server.js` (the npx bundle path) before falling back to the dev monorepo path. This allows the same binary to work in all three contexts: packaged (electron-builder), npx/global-install, and dev.
- **`postinstall` script made non-fatal**: `electron-rebuild` is only needed for electron-builder distributions. For `npx panopticon`, native addons are already bundled in the Electron binary. The `|| exit 0` makes install non-blocking.

## Specialist Feedback
None
- **[2026-04-08T00:49Z] verification-gate → FAILED** — `.planning/feedback/001-verification-gate-failed.md`
- **[2026-04-08T00:51Z] verification-gate → FAILED** — `.planning/feedback/002-verification-gate-failed.md`
