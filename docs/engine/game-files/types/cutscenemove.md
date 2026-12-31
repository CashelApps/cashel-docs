---
title: "CutsceneMove"
description: "One character or thing drawn moving in a cutscene: it is drawn along the path while the move lasts and is back where the game has it once the cutscene is over."
part: "game-files"
slug: "game-files/types/cutscenemove"
order: 213
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CutsceneMove

One character or thing drawn moving in a cutscene: it is drawn along the path while the move lasts and is back where the game has it once the cutscene is over. One moved twice is drawn by the move begun last, so it walks one path and then the next.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `object` | `ObjectId` | yes | What moves, by id. |
| `path` | list of 3 × number | yes | Where it goes, `[x, y, z]` in metres (`[x, y, 0]` in tiles in 2D): 1 to 64 points, one keeping it standing there. It is drawn there from the cutscene's start until its last point, then stays. |
| `seconds` | number | yes | How long it takes along its path, seconds; more than 0. |
| `clip` | text or null | no | A clip of its model to play while it moves, by name: `walk`, `wave`, `talk`. |
| `face` | number or null | no | The way a 3D one faces, degrees about the up axis (0 faces -z, positive turns left); the way it walks if absent. A 2D one keeps its own turn. |
| `second` | number or null | no | When it starts, seconds into the cutscene; 0 if absent. |
