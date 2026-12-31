---
title: "Score (score)"
description: "Keeps a score, and gives an extra life every so many points if it has lives."
part: "game-files"
slug: "game-files/behaviours/score"
order: 477
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Score (score)

Keeps a score, and gives an extra life every so many points if it has lives.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `extra_life_every` | Extra life every | whole number, 0 to 999999 | `0` |  | Points needed for each extra life. 0 gives none. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `score.points` | keeps it; the object must carry it | its own object | Its points. |
| `score.lives_given` | keeps it; the object must carry it | its own object | Counts the extra lives given, so each is given once. |
| `lives.left` | changes it when carried | its own object | Adds the extra lives. |
