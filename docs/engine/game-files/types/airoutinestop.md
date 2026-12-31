---
title: "AiRoutineStop"
description: "One authored place to visit and how long to stay after actually arriving."
part: "game-files"
slug: "game-files/types/airoutinestop"
order: 159
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiRoutineStop

One authored place to visit and how long to stay after actually arriving. A stop off walkable ground is reached at the nearest place the character can walk to. If the character can't get nearer, the stop counts as reached after a short wait, so a routine never stalls.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `position_mm` | 3 × whole number | yes | World coordinates in millimetres, bounded to +/- 100 km on each axis. |
| `dwell_ticks` | whole number from 0 | no | Wait at this stop for 0 through 5,184,000 game ticks (one day at 60 Hz). |
