---
title: "read_game_change_steps"
description: "Numbers the steps of one change: each thing it did that can be undone on its own (an object made or deleted, one setting, behaviour, script, scene and so on), with the steps each needs undone with it and whether something has changed it again since, naming the later changes that touched it."
part: "plugins"
slug: "plugins/studio-calls/read-game-change-steps"
order: 10
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_change_steps

Numbers the steps of one change: each thing it did that can be undone on its own (an object made or deleted, one setting, behaviour, script, scene and so on), with the steps each needs undone with it and whether something has changed it again since, naming the later changes that touched it. The person can add a change to the chat from the Changes list; read it with this before doing anything with it.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `change` (string, required): The change's id, as read_game_changes or the person's message gives it.
- `from` (integer or null): The first step to list; 1 if absent.
- `limit` (integer or null): At most this many steps; 100 if absent, at most 200.

Answers `ReadGameChangeStepsAnswer` in each compiled helper:

- `text`: its words.
- `change`, text: The change's id.
- `undoes`, text, not always: The change it undoes.
- `restores`, text, not always: The change it puts back.
- `undone_by`, text, not always: The change that undid it.
- `position`, a whole number: Where it is among the game's changes, newest 0.
- `later`, a whole number: How many changes came after it.
- `total_steps`, a whole number: How many steps it has.
- `from`, a whole number: The first step listed.
- `steps`, a list of a change step: Its steps from `from`.
  - `step`, a whole number: Its number.
  - `objects`, a list of text, not always: The objects it changed.
  - `more_objects`, a whole number, not always: How many more objects it changed than are listed.
  - `needs`, a list of a whole number, not always: The steps it needs.
  - `can_take_back`, true or false, not always: False when it can't be taken back on its own.
