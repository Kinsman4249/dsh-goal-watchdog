# dsh-goal-watchdog

A DeepSeek Harness bundle that makes Goal-bearing sessions finish what they started: it adds **Settings → Goal 自动续跑 / Goal Watchdog**, lists Goal-bearing sessions (live and cold summaries), and lets you enable per-session protection. The choice is persisted in the active profile through `configEditor`.

Why it is safe to leave on: it resumes with the latest Goal revision (CAS), never touches a completed, already-armed or budget-exhausted Goal, runs on Agent lifecycle events instead of polling, generates no prompts, and exposes no agent mutation tool.

For a protected live Agent, an `agent/status` idle transition schedules one fresh `ctx.goals.resume(agent, { id, revision })` after 600 ms. The watchdog reads the latest Goal revision before resuming (CAS), so stale state does not overwrite a later pause/edit/complete.

## Behavior

- **Resumes:** protected session becomes idle while Goal is `active` or `paused` or `blocked`, not armed, and `roundsStarted < maxGoalRounds`.
- **Does not resume:** completed Goals, already-armed Goals, missing Goals, or exhausted round budgets.
- **Paused/blocked are resumed by design.** Disable protection first when you want a protected session to stay stopped.
- **Cold sessions:** protection can be saved for a cold Goal session; resume happens only when a live Agent exists (the watchdog schedules on `agent/created`).
- **No polling / no prompt generation.** It listens to Agent lifecycle events; the built-in Goal round driver owns subsequent rounds.
- **No agent mutation tool.** Protection is a user setting only.

## Install

Install this directory through **Plugins → Add plugin**, or via DSH plugin manager bundle installation. No package dependencies or install scripts are required.

## Development

```sh
node --check index.js
node --check client.js
node --test test/*.test.js
```

The test suite covers stopped-Goal resume, completion/armed/budget exclusions, paused and blocked states, fresh CAS revisions, unprotected sessions, disposal, and Settings/Remote registration.

## Local fork

This repo is the Kinsman4249 fork of `CilaWaller/dsh-goal-watchdog`.
`origin` is the fork and `upstream` is the base repo. The fork is pinned at
upstream commit `bb06b66`, package version 1.0.1. Local changes: the client
remote lookup uses `remote:goalWatchdog` for DSH 0.4's colon syntax, and
`engines.dsh` is narrowed to `^0.4.0-rc.1`.

Install it as a local DSH bundle:

```bash
dsh plugin --profile <profile> add ~/github/dsh-goal-watchdog
```

Refresh only when a DSH update causes an incompatibility; see `AGENTS.md`.
