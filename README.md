# Goal Watchdog

Upstream source: [CilaWaller/dsh-goal-watchdog](https://github.com/CilaWaller/dsh-goal-watchdog).

Goal Watchdog keeps Goal-bearing sessions moving. It adds a Settings section that lists sessions with Goals (live and cold summaries) and lets you turn protection on per session. The choice is saved in the active profile through `configEditor`.

Why it's safe to leave on: it resumes with the latest Goal revision (CAS), never touches a completed, already-armed or budget-exhausted Goal, runs on Agent lifecycle events instead of polling, generates no prompts, and exposes no agent mutation tool.

For a protected live Agent, an `agent/status` idle transition schedules one fresh `ctx.goals.resume(agent, { id, revision })` after 600 ms. The watchdog reads the latest Goal revision before resuming, so stale state doesn't overwrite a later pause, edit or complete.

## Changes in this fork

- Package renamed to `@Kinsman4249/dsh-goal-watchdog`; bundle row, client module id and package id, Typert package name, tests, metadata, and README references updated.
- README rewritten English-only in direct practical voice.
- Existing icon.svg wired through package.json icon metadata.
- Local fork changes: client remote lookup uses `remote:goalWatchdog` for DSH 0.4's colon syntax; `engines.dsh` narrowed to `^0.4.0-rc.1`.
- Release history and tags are in [CHANGELOG.md](CHANGELOG.md); legacy `linux-0.3` keeps old dot lookup for DSH 0.3.

## Pinning for cybersecurity

This repo pins upstream fork [CilaWaller/dsh-goal-watchdog](https://github.com/CilaWaller/dsh-goal-watchdog) at commit `bb06b66` (upstream package version `1.0.1`) for cybersecurity reasons. The automated tooling chain checks downloaded upstream code to prevent upstream attacks, and the local repo keeps the reviewed upstream version fixed. Local fork changes on top of the pinned upstream are listed under Changes in this fork.

## DSH compatibility

Tested DeepSeek Harness versions and the release/branch to use for each:

| DSH version | Release/branch to use | Verification notes |
|---|---|---|
| `0.4.0-rc.2` | `master`, release `v1.2.7` (package `1.2.7`) | macOS desktop 2026-12-29: 17 tests pass; Settings `dsh-goal-watchdog` section occupant active; row active |
| `0.4.0-rc.1` | `master`, release `v1.2.5` (package `1.0.1`) | macOS desktop: 17 tests pass; active on desktop profile |
| `0.3.0-rc.5` | `linux-0.3` branch, package `1.0.1` (commit `77630dd`, for DSH 0.3 line) | Linux web: 17 tests pass; live `goalWatchdog/list` and `setProtected` verified; old dot lookup |

## Behavior

- Resumes: a protected session goes idle while the Goal is `active`, `paused` or `blocked`, not armed, and `roundsStarted < maxGoalRounds`.
- Does not resume: completed Goals, already-armed Goals, missing Goals, or exhausted round budgets.
- Paused and blocked Goals resume by design. Turn protection off first if you want a protected session to stay stopped.
- Cold sessions: protection can be saved for a cold Goal session, but resume only happens when a live Agent exists (the watchdog schedules on `agent/created`).
- No polling, no prompt generation. It listens to Agent lifecycle events; the built-in Goal round driver owns later rounds.
- No agent mutation tool. Protection is a user setting only.

## Install

### Direct from GitHub (no clone needed)

- DSH UI: Plugins -> Add plugin -> Git repository, paste `https://github.com/Kinsman4249/dsh-goal-watchdog.git`.
- CLI: `dsh plugin --profile <profile> add git+https://github.com/Kinsman4249/dsh-goal-watchdog.git`.

### From a local clone

```bash
git clone https://github.com/Kinsman4249/dsh-goal-watchdog.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

You can also install the local path through `plugin_manager` `install_bundle`. There are no package dependencies or install scripts.

## Development

```sh
node --check index.js
node --check client.js
node --test test/*.test.js
```

The tests cover stopped-Goal resume, completion/armed/budget exclusions, paused and blocked states, fresh CAS revisions, unprotected sessions, disposal, and Settings/Remote registration.

## Local fork

This repo is the Kinsman4249 fork of `CilaWaller/dsh-goal-watchdog`. `origin` is the fork and `upstream` is the base repo. The fork is pinned at upstream commit `bb06b66`, upstream package version 1.0.1. Local changes: the client remote lookup uses `remote:goalWatchdog` for DSH 0.4's colon syntax, and `engines.dsh` is narrowed to `^0.4.0-rc.1`.

The fork package name is `@Kinsman4249/dsh-goal-watchdog`; the upstream package name is `dsh-goal-watchdog`.

Install it as a local DSH bundle:

```bash
git clone https://github.com/Kinsman4249/dsh-goal-watchdog.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

Refresh only when a DSH update causes an incompatibility; see `AGENTS.md`.
