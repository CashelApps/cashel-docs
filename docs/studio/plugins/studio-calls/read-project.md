---
title: "read_project"
description: "Says which engine the open game is made with, which of the calls every engine shares it answers, with the reason for each it doesn't, and its saved tests and controls."
part: "plugins"
slug: "plugins/studio-calls/read-project"
order: 45
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_project

Says which engine the open game is made with, which of the calls every engine shares it answers, with the reason for each it doesn't, and its saved tests and controls. Ask it first when a tool can still do something useful without one of them. Works in every engine.

Needs `reaches.reads_game`. Since version 6.

Answers `ReadProjectAnswer` in each compiled helper:

- `text`: its words.
- `engine`, text: The engine the game is made with: `cashel`, or the connection's own id, such as `three` or `godot`.
- `name`, text: The game's name.
- `dimension`, a whole number, not always: 2 or 3, when the engine's connection can tell.
- `can`, a list of text: The shared calls this game answers.
- `cannot`, a list of a project limit: The shared calls it doesn't, with the reason for each.
  - `call`, text: The call's name.
  - `why`, text: Why not, in words for the person.
- `tests`, a list of text: The game's saved tests, for `run_saved_test`.
- `controls`, a list of text: The controls `try_play` can hold, when the engine's connection names them.
