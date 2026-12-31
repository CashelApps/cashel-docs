---
title: "Gather (gather)"
description: "Gives items to a player who works it: logs from a tree, stone from a rock, berries from a bush, meat from a carcass."
part: "game-files"
slug: "game-files/behaviours/gather"
order: 447
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Gather (gather)

Gives items to a player who works it: logs from a tree, stone from a rock, berries from a bush, meat from a carcass. Worked by pressing the gather control near it, or, for something breakable, by breaking it: its items are left lying where it broke.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `amount` | How many | whole number, 1 to 100000 | `1` |  | How many it gives each time. |
| `control` | Gather control | an input action's id | `"use"` |  | The control a player presses near it to work it. (Needed control when `when` is `"worked"`.) |
| `item` | Gives | an object in the scene | none |  | The item it gives. Give that object the item behaviour. |
| `presses` | Presses | whole number, 1 to 1000 | `1` | yes | How many presses it takes for each time it gives: the blows to fell a tree. |
| `reach` | Reach | number, 0.1 to 100 | `2.5` |  | How near a player must be, in tiles (metres in 3D). |
| `regrows` | Grows back after | number, 0 to 86400 | `0.0` |  | How long a used-up one takes to grow back, in seconds, as a picked bush fruits again. 0 leaves play once used up. |
| `times` | Times | whole number, 0 to 100000 | `0` |  | How many times it gives before it is used up. 0 never runs out. |
| `tool` | Tool | an object in the scene | none |  | An item a player must carry to work it, in an ordinary slot or whole in either hand or stowed, such as an axe or a pickaxe. It wears by one use each time it gives, only when the output fits. Empty needs bare hands. |
| `when` | Gives when | one of `worked`, `broken` | `"worked"` |  | When a player presses the gather control near it, or when it breaks (its pieces fall and the items lie where it stood). |

| Shared state | Use | On | What for |
|---|---|---|---|
| `gather.work` | keeps it; the object must carry it | its own object | The presses made towards the next time it gives. |
| `gather.taken` | keeps it; the object must carry it | its own object | The times it has given since it last grew back. |
| `gather.regrow` | keeps it; the object must carry it | its own object | The time until it grows back. |
