---
title: "list_game_tests"
description: "Lists this game's saved gameplay tests and compact last results."
part: "plugins"
slug: "plugins/studio-calls/list-game-tests"
order: 12
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# list_game_tests

Lists this game's saved gameplay tests and compact last results. Current says whether a result tested the game as it is now; replay_available says whether its recorded run is still kept. read_game_test gives full checks.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `affected` (boolean): Also name the saved tests your request's changes reach.

Answers `ListGameTestsAnswer` in each compiled helper:

- `text`: its words.
- `tests`, a list of a game test: The game's saved tests.
  - `id`, text, not always: Its id, as read_game_test and run_game_tests take it.
  - `name`, text, not always: Its name.
  - `description`, text, not always: What it checks.
  - `scene`, text, not always: The scene it plays.
  - `seconds`, a number, not always: How long it plays.
  - `current`, true or false, not always: Whether its last result is for the game as it is.
  - `last_result`, any JSON, not always: Its last result.
- `game_version`, text: The game's version.
- `tests_cut`, true or false, not always: Whether each test was cut to its id and result to fit.
