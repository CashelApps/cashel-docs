---
title: "PathPoint"
description: "One place on a camera path."
part: "game-files"
slug: "game-files/types/pathpoint"
order: 320
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PathPoint

One place on a camera path.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `at` | 3 × number | yes | Where, `[x, y, z]` in metres; in a 2D game, the middle of the picture, `[x, y, 0]` in tiles. |
| `second` | number or null | no | When the camera is there, in seconds from the start of the shot. Give every point a time or none: with none they are spread evenly and the camera eases off at both ends. |
