---
title: "apply_game_edits"
description: "Changes the open game: {edits = {...}}, the Game document's edits (version 1 of its grammar, as the assistant's apply_game_edits takes them)."
part: "plugins"
slug: "plugins/studio-calls/apply-game-edits"
order: 19
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# apply_game_edits

Changes the open game: `{edits = {...}}`, the Game document's edits (version 1 of its grammar, as the assistant's `apply_game_edits` takes them). They are held, and when the run finishes every edit it sent is checked and applied as one change, named `<plugin name>: <tool label>`, which one Undo takes back. A run that fails or asks the person applies none. Answers `{held = <how many>}`; reads during the run see the game as it was when the run started, or, after a play (which lets the person carry on with the game while it plays), as it is then.

Needs `reaches.changes_game`. Since version 1.

Takes:

- `edits` (array, required): Game edits v1, in order, all or none, such as {"edit":"set_setting","target":{"on":"object","object":"hero","key":"position"},"value":{"vector3":[0,1,0]}}.
- `experiment` (boolean): True marks a change you will take back (the `many chats` guide).
- `reason` (string, required): Why, in plain words, for the change feed.
- `reveal` (boolean): It finishes something worth showing in Watch mode, which gives it a slower, showier shot.
- `step` (integer or null): One-based plan step.
- `suggest`
- `unused_only` (boolean): Keep the removals from query_game's unused list in one checked change.
