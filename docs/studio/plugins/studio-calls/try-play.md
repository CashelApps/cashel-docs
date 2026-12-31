---
title: "try_play"
description: "Plays the game from its start for up to 10 seconds, holding controls, and checks named facts at the end: {seconds = 2, hold = {{control = \"right\", from = 0, to = 1.5}}, check = {{fact = \"runner.x\", at_least = 3}}}."
part: "plugins"
slug: "plugins/studio-calls/try-play"
order: 48
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# try_play

Plays the game from its start for up to 10 seconds, holding controls, and checks named facts at the end: `{seconds = 2, hold = {{control = "right", from = 0, to = 1.5}}, check = {{fact = "runner.x", at_least = 3}}}`. A fact is `<object>.x`, `.y` or `.z`, or a value: `<object>.<value>` as `read_scene` names it. Give `equals`, with `tolerance` for a number, or `at_least` and `at_most`. Changes the run holds aren't in the play. Works in every engine whose connection plays by steps.

Needs `reaches.plays_tests`. Since version 6.

Takes:

- `check` (array): Facts to check at the end.
- `hold` (array): Controls to hold, and when.
- `seconds` (number, required): How long to play, in seconds of the game, up to 10.

Answers `TryPlayAnswer` in each compiled helper:

- `text`: its words.
- `passed`, true or false: Whether the game played on with no error and every check held.
- `checks`, a list of a played fact: Each check, in the order given.
  - `fact`, text: The fact.
  - `passed`, true or false: Whether it held.
  - `says`, text, not always: What happened, in words.
- `problems`, a list of text: What went wrong, in words.
- `facts`, any JSON, not always: What the game reported at the end, by name, when its engine's connection lists facts.
