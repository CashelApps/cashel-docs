---
title: "ReactionRow"
description: "One row of a reaction table: a reacts behaviour's settings, each left out for the behaviour's default."
part: "game-files"
slug: "game-files/types/reactionrow"
order: 329
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ReactionRow

One row of a reaction table: a `reacts` behaviour's settings, each left out for the behaviour's default.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `when` | text | yes | What sets it off: a happening (`noticed`, `alerted`, `chasing`, `fleeing`, `following`, `lost`, `attacking`, `hurt`, `calling`, `calmed`, and from format 105 `bumped`, `passed`, `met`, `landed`, `missed`, `dodged` and `signed`), `heard` (a noise reached it), or the name of any event raised on it, such as `swing`, `fired`, `hit`, `empty` or `reloaded`. |
| `move` | text or null | no | A body word it does at whom it is about, such as `flinch` or `cower`. |
| `noise` | number or null | no | How far off others hear it as a noise, metres (tiles in 2D); 0 makes none. |
| `rest` | number or null | no | Seconds after it last reacted before this row goes again. |
| `say` | text or null | no | Lines it says, one picked each time on the game's own dice, separated by `\|`; `{name}` becomes whom it is about. |
| `sound` | `AssetId` or null | no | A sound it plays from where it stands, one of the game's sounds. |
| `sound_far` | number or null | no | How far off its sound is still heard, metres (tiles in 2D). |
| `volume` | number or null | no | How loud its sound plays, 0 to 1. |
| `within` | number or null | no | Only when whom it is about is this close, metres (tiles in 2D); 0 at any distance. |
