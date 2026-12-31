---
title: "run_saved_test"
description: "Runs one of the game's saved tests: {test = \"reaches-the-door\"}, by a name in read_project's tests."
part: "plugins"
slug: "plugins/studio-calls/run-saved-test"
order: 49
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# run_saved_test

Runs one of the game's saved tests: `{test = "reaches-the-door"}`, by a name in `read_project`'s `tests`. Works in every engine whose connection plays by steps.

Needs `reaches.plays_tests`. Since version 6.

Takes:

- `test` (string, required): The saved test's name, from `read_project`.

Answers `RunSavedTestAnswer` in each compiled helper:

- `text`: its words.
- `test`, text: The test it ran.
- `passed`, true or false: Whether it passed.
- `problems`, a list of text: What went wrong, in words.
