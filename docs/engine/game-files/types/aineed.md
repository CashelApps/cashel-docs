---
title: "AiNeed"
description: "One need: where it starts, how fast it falls and how much it counts."
part: "game-files"
slug: "game-files/types/aineed"
order: 147
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiNeed

One need: where it starts, how fast it falls and how much it counts.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `per_hour` | whole number from 0 | no | How much it falls in an hour of the world's day, out of 100, 0 through 100. Default 5. |
| `rest` | whole number from 0 | no | Where it settles, out of 100: only with `settles_per_minute`. Default 0. |
| `settles_per_minute` | whole number from 0 | no | How much it moves towards its `rest` in a minute of play, out of 100, 0 through 6,000, beside its fall: a need that settles as a feeling does. Default 0: it only falls. |
| `start` | whole number from 0 | no | Where it starts, out of 100. Default 80. |
| `weight` | whole number from 0 | no | How much it counts against its other needs, in percent, 0 through 1,000. Default 100. |
