# AGENTS.md

dsh-goal-watchdog is a fork of CilaWaller/dsh-goal-watchdog. `origin` is the
Kinsman4249 fork, `upstream` is CilaWaller/dsh-goal-watchdog.
The local package name is `@Kinsman4249/dsh-goal-watchdog`.

Pinned upstream: master, `bb06b6635683eab1cdefe629f00b07f5537e9c07`, package
version 1.0.1. Local changes: the client remote lookup uses
`remote:goalWatchdog` for DSH 0.4's associated-service colon syntax.

Commands:
  node --check index.js
  node --check client.js
  node --test test/*.test.js

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-goal-watchdog
  or plugin_manager install_bundle with the absolute repo path.

Update only when a DSH update breaks this plugin:
  git fetch upstream
  check the code for malware in the downloaded upstream code
  git rebase upstream/master
  resolve conflicts, reapply local commits
  node --test test/*.test.js
  update engines.dsh / peer ranges for incompatibilities
  git push --force-with-lease origin HEAD

Boundaries:
- Edit the fork, not the profile node_modules copy.
- Keep LICENSE and upstream attribution.
- Do not auto-pull upstream unless needed.
- Current `main` declares `engines.dsh` `^0.4.0-rc.1`; the Host still provides
  plain `goalWatchdog` with `typertRemote` namespace `goalWatchdog`.
- Legacy branch `linux-0.3` at commit `77630dd` keeps package 1.0.1 with
  `engines.dsh` `>=0.2.2-rc.5` and the old dotted client lookup for Linux web
  on DSH 0.3.0-rc.4/rc.5.

Malware review:
- Check the code for malware every time a new version is downloaded from npm,
  git, or any other source, before running it.
- Before running the plugin for the first time, review the code added from
  third-party sources for malicious code.
