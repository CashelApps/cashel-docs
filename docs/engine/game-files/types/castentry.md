---
title: "CastEntry"
description: "One entry of a situation's cast: copies of one of the game's objects."
part: "game-files"
slug: "game-files/types/castentry"
order: 183
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CastEntry

One entry of a situation's cast: copies of one of the game's objects.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `copy` | `ObjectId` | yes | The object of the game it copies. |
| `count` | whole number from 1 | no | How many copies, 1 to 16 (1 unless set). |
| `needs` | text | no | What its places must be, as `game.find_spot`'s `needs`: words with spaces between, among `walkable` (on the walking map), `road` (on a road, facing along its lane), `off_road` (clear of every road, as on a pavement), `floats` (on water) and `lean` (tilted with the ground). None unless set. |
| `within` | number | no | How far from the situation's place its copies may stand, 0 to 200 tiles (metres in 3D), 10 unless set. The first entry's isn't read: its place is the situation's place. |
