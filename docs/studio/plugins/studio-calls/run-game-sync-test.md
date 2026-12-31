---
title: "run_game_sync_test"
description: "Replays a playtest run to check the game stays identical for every player: a second copy, rollbacks and a late joiner."
part: "plugins"
slug: "plugins/studio-calls/run-game-sync-test"
order: 24
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# run_game_sync_test

Replays a playtest run to check the game stays identical for every player: a second copy, rollbacks and a late joiner. Needed after any change to behaviours, scripts, rules, AI characters, shared state or the world's online settings before the request can be shown; every playtest's answer says whether it is still needed, and finish_game_request then runs it itself on your last playtest's run, so run it yourself only to look into one that failed. When it isn't (nothing it guards changed since it last passed, such as after a change only to the look), it answers at once that it isn't needed and replays nothing. Reports logs and work from one forward replay, so the rollbacks it checks add nothing to the totals. With `look_only` it always runs and keeps no check, as in playtest_game. For a game whose world sets online_preset, `online` also plays the run online, each seat on its own copy over an emulated line (near, average, bad or bursty), and reports whether every copy stayed in step: such a game can't finish without it (the `online play` guide).

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `look_only` (boolean): Only looking into a problem: the run keeps none of its checks and proves nothing for showing the request.
- `online`: Also plays the run online, every seat on its own copy over an emulated line, and reports whether the copies stayed in step.
- `run` (string or null): The playtest run to replay; the latest if absent.

Answers `RunGameSyncTestAnswer` in each compiled helper:

- `text`: its words.
- `status`, text, not always: `not_needed` when the game needs no sync test.
- `run`, text, not always: The run's id.
- `passed`, true or false, not always: Whether it passed.
- `checks`, a list of any JSON, not always: The checks it made.
- `advice`, a list of any JSON, not always: What to change.
- `not_covered`, a list of text, not always: What it couldn't check.
