---
title: "take_own_parts"
description: "Takes the plugin's own game parts into the open game, as the person's Take in the Plugins list does: {parts = {\"talk\"}} takes those by id, and {} every one."
part: "plugins"
slug: "plugins/studio-calls/take-own-parts"
order: 42
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# take_own_parts

Takes the plugin's own game parts into the open game, as the person's Take in the Plugins list does: `{parts = {"talk"}}` takes those by id, and `{}` every one. They go in first in the run's one change, before its other edits, so the run's `apply_game_edits` may attach a behaviour part or point a screen at a module part it takes; reads during the run see the game without them. A part the game already has at this version is left as it is. Answers `{taking = {...}, already = {...}, ids = {...}}`. The lists give the plugin part ids and the `ids` table maps each part to its game id. A plugin that reads `ids` needs version 4: at version 3 the answer may leave it out.

Needs `reaches.changes_game`. Since version 3.
