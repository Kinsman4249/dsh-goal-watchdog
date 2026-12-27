# Changelog

## [Unreleased]

## [1.0.1-local.2] - 2026-12-27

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
