---
title: "Workbench (workbench)"
description: "Makes recipes from the things lying on it, with no menu and no pack: a table, an anvil, a furnace or a kiln."
part: "game-files"
slug: "game-files/behaviours/workbench"
order: 494
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Workbench (workbench)

Makes recipes from the things lying on it, with no menu and no pack: a table, an anvil, a furnace or a kiln. It matches the items lying within its reach against the recipes that name it as their workbench and are made by `bench`, makes the one that takes the most, and lays the made thing by it. Players find recipes by putting things on it.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `craft` | Craft control | an input action's id | `"craft"` |  | The control a player standing by it presses to make what is ready. A player stands near enough within the recipe's own reach. (Needed control when `starts` is `"control"`.) |
| `hint` | Shows what is ready | yes or no | `true` |  | Whether the things lying on it that make something now are highlighted, so players see a recipe without a list. 3D only. |
| `out` | Made at | x, y and z, each -100 to 100 | `vec3(0.0, 1.0, 0.0)` |  | Where the made thing appears, from the workbench's own place and turned as it is turned, in tiles (metres in 3D): a table's top, or a furnace's mouth. A flat game uses x and y. |
| `reach` | Reach | number, 0.1 to 100 | `1.5` |  | How near it a thing must lie to count, in tiles (metres in 3D). A thing in reach of two workbenches counts for the nearer of those with a recipe that takes it. |
| `starts` | Starts | one of `control`, `itself` | `"control"` |  | What starts a making: a player standing by it presses the craft control, or it starts by itself as soon as everything a recipe needs lies there, as a furnace does. A recipe's time then runs, and taking a thing it needs away stops it. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `crafting.making` | keeps it; the object must carry it | its own object | The item it is making, for recipes that take time. |
| `crafting.ticks` | keeps it; the object must carry it | its own object | How long it has been making it. |
| `workbench.ready` | keeps it; the object must carry it | its own object | The item it can make now from what lies on it, for a script or a screen to show, such as a recipe book. |
