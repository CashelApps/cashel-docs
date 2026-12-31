---
title: "ReactionTable"
description: "One reaction table: its rows, in order."
part: "game-files"
slug: "game-files/types/reactiontable"
order: 330
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ReactionTable

One reaction table: its rows, in order.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `rows` | list of `ReactionRow` | yes | The rows, 1 to 16, each a `reacts` behaviour's settings. |
| `description` | text | no | What the rows are for, in one line for people, such as "A guard dog: barks at strangers, yelps when hurt". |
| `from` | `PluginId` or null | no | The plugin it was copied in from, when one was. |
