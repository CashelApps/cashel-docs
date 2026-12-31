---
title: "run_game_tests"
description: "Runs selected saved test ids, or the whole suite when tests is omitted, played headless as playtest_game plays, with the sync check when asked."
part: "plugins"
slug: "plugins/studio-calls/run-game-tests"
order: 21
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# run_game_tests

Runs selected saved test ids, or the whole suite when tests is omitted, played headless as playtest_game plays, with the sync check when asked. Makes no model calls. Reports passed, failed or incomplete, preserved expectations, current game version and replay ids. Use read_game_test for full details, replay_game_moment and take_game_screenshot for a kept failure. A suite has a bounded time budget; unrun tests are explicitly incomplete. A test the person parked as a known failure still runs and says so.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `tests` (array or null): Test identifiers; omit to run all.

Answers `RunGameTestsAnswer` in each compiled helper:

- `text`: its words.
- `status`, text: `passed`, `failed` or `incomplete`.
- `passed`, true or false: Whether every test passed.
- `results`, a list of a test result: Each test's result.
  - `id`, text: The test's id.
  - `name`, text: Its name.
  - `status`, text: `passed`, `failed` or `incomplete`.
  - `passed`, true or false: Whether it passed.
  - `run`, text, not always: The run's id.
  - `seconds`, a number: How long it played.
  - `problems`, a list of text, not always: What went wrong, in words.
  - `notes`, a list of text, not always: What to know, in words.
  - `current`, true or false: Whether the result is for the game as it is.
- `game_version`, text: The game's version they played.
- `current`, true or false: Whether they played the game as it is.
