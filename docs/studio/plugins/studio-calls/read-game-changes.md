---
title: "read_game_changes"
description: "Lists the latest changes to the game, newest last: each change's id, who made it, why, what it did and whether it has been undone."
part: "plugins"
slug: "plugins/studio-calls/read-game-changes"
order: 9
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_game_changes

Lists the latest changes to the game, newest last: each change's id, who made it, why, what it did and whether it has been undone. `skip` reads further back, `object` keeps only the changes that touched one object and `since` only those made after one change (what changed since a version players have, whose change the message's Marketplace line names), so every change in the game's history can be found. Each change gives its first lines, cut short, and names a few of the objects it touched and how many more; `objects` lists them all, and read_game_change_steps every line.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `limit` (integer or null): At most this many of the latest changes; 10 if absent, at most 100.
- `object` (string or null): Only changes that touched this object (its id).
- `objects` (boolean): List every object each change touched; otherwise a few and how many more.
- `since` (string or null): Only the changes made after this one (a change's id), such as the change a version players have was built from: what changed since it.
- `skip` (integer or null): Leave out this many of the newest changes first, to read further back: 10 reads the 10 before the latest 10.

Answers `ReadGameChangesAnswer` in each compiled helper:

- `text`: its words.
- `changes`, a list of a game change: The changes, newest last.
  - `group`, text: Its id, as read_game_change_steps takes it.
  - `origin`, text: Who made it.
  - `objects`, a list of text: The objects it changed.
  - `more_objects`, a whole number, not always: How many more objects it changed than are listed.
  - `undone`, true or false: Whether it has been undone.
  - `undoes`, text, not always: The change it undoes.
  - `restores`, text, not always: The change it puts back.
  - `checkpoint`, text, not always: The checkpoint it is.
- `total`, a whole number: How many changes the game has.
- `matching`, a whole number: How many match what was asked.
- `older`, a whole number: How many matching changes are older than this page.
