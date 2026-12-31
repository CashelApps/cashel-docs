---
title: "set_reaction_table"
description: "Create or replace one of the game's reaction tables (from format 92): rows of what things do when something happens to them."
part: "game-files"
slug: "game-files/edits/set-reaction-table"
order: 95
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_reaction_table

Create or replace one of the game's reaction tables (from format 92): rows of what things do when something happens to them. Each row is a `reacts` behaviour's settings, which an object's `reacts` behaviour plays with its `table` setting. Kept as `reactions/<table>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `ReactionTable` | yes | The whole table. |
| `table` | `ReactionTableId` | yes | The table. |
