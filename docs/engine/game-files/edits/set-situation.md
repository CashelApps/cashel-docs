---
title: "set_situation"
description: "Create or replace one of the game's situations (from format 164): a group of its own things that a director behaviour, or game.stage, puts near a player out of sight and takes away when it is over."
part: "game-files"
slug: "game-files/edits/set-situation"
order: 102
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_situation

Create or replace one of the game's situations (from format 164): a group of its own things that a `director` behaviour, or `game.stage`, puts near a player out of sight and takes away when it is over. Kept as `situations/<situation>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `Situation` | yes | The whole situation. |
| `situation` | `SituationId` | yes | The situation. |
