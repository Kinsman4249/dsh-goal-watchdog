# AGENTS.md

dsh-goal-watchdog is a fork of CilaWaller/dsh-goal-watchdog. `origin` is the
Kinsman4249 fork, `upstream` is CilaWaller/dsh-goal-watchdog.

Pinned upstream: master, `bb06b6635683eab1cdefe629f00b07f5537e9c07`, package
version 1.0.1. Local changes: none yet.

Commands:
  node --check index.js
  node --check client.js
  node --test test/*.test.js

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-goal-watchdog
  or plugin_manager install_bundle with the absolute repo path.

Update only when a DSH update breaks this plugin:
  git fetch upstream
  git rebase upstream/master
  resolve conflicts, reapply local commits
  node --test test/*.test.js
  update engines.dsh / peer ranges for incompatibilities
  git push --force-with-lease origin HEAD

Boundaries:
- Edit the fork, not the profile node_modules copy.
- Keep LICENSE and upstream attribution.
- Do not auto-pull upstream unless needed.
