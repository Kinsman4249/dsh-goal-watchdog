# Changelog

## [Unreleased]

## [1.3.0] - 2026-12-31

### Changed

- Local package version now tracks release tags (1.2.7 for v1.2.7); release workflow validates and stamps npm plugin versions.

## [1.2.7] - 2026-12-29

### Changed

- Regression-tested on DSH 0.4.0-rc.2 macOS desktop on 2026-12-29 and added the rc.2 row to the README DSH compatibility table.

## [1.2.6] - 2026-12-28

## [1.2.5] - 2026-12-27

## [1.2.4] - 2026-12-27

### Changed

- Updated README.md compatibility and verification claims to personal testing only: DSH 0.4.0-rc.1 macOS desktop and 0.3.0-rc.5 Linux web; removed the unverified rc.4 claim from the table.
- Updated LICENSE copyright holder and package.json author to Kinsman4249/Ethan Antonio while preserving upstream attribution.

## [1.2.3] - 2026-12-27

### Changed

- Added a `## Pinning for cybersecurity` note to README.md explaining that upstream fork CilaWaller/dsh-goal-watchdog commit bb06b66 (package 1.0.1) is pinned for cybersecurity reasons and the automated tooling chain checks downloaded upstream code.
- Genericized README install directions with direct GitHub and local-clone options using `<profile>` and `<path-to-repo>` placeholders.

## [1.2.2] - 2026-12-27

### Changed

- Added upstream attribution link to README.md naming CilaWaller/dsh-goal-watchdog.

## [1.2.1] - 2026-12-27

### Added

- Added a `## DSH compatibility` table to README.md mapping tested DSH versions to release/branch and verification notes.

## [1.2.0] - 2026-12-27

### Added

- Added a "Changes in this fork" section to README.md highlighting the package rename, English-only rewrite, icon wiring, local fork changes, and release history.
- Added template scaffolding: `.github/workflows/release.yml` (bundles `.tar.gz` and `.zip` release assets), `lint-ascii.yml`, issue templates, PR template, `.gitattributes`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.

## [1.1.0] - 2026-12-27

### Changed

- Renamed the package to `@Kinsman4249/dsh-goal-watchdog`; updated the bundle row, client module id and package id, Typert package name, tests, package metadata, and README install and package references.
- Rewrote README.md in English-only direct voice.
- Wired the existing icon.svg into package.json icon metadata.

## [1.0.1] - 2026-12-27

### Changed

- Migrated the client lookup from `hostCtx.get('remote.goalWatchdog')` to
  `hostCtx.get('remote:goalWatchdog')` for DSH 0.4's associated-service colon
  syntax. `ctx.remote.$mount(MOUNT)` property access stays dotted, and the
  Host still provides plain `goalWatchdog` with `typertRemote` namespace
  `goalWatchdog`.
- Verified on DSH 0.4.0-rc.1: 17 tests pass; current `main` `engines.dsh` is
  narrowed to `^0.4.0-rc.1`.
- Legacy branch `linux-0.3` at commit `77630dd` keeps package 1.0.1 with the
  old dotted client lookup and `engines.dsh` `>=0.2.2-rc.5` for Linux web on
  DSH 0.3.0-rc.4/rc.5.

## [1.0.1-local.1] - 2026-12-25

### Added

- Created the Kinsman4249 fork at upstream commit `bb06b66`, package version
  1.0.1. No local code changes yet; the fork exists for future changes.
