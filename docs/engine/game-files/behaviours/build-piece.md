---
title: "Building piece (build.piece)"
description: "A piece players build with: put it on an object kept out of play with template on, and a building tool places copies of it, snapped together."
part: "game-files"
slug: "game-files/behaviours/build-piece"
order: 428
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Building piece (build.piece)

A piece players build with: put it on an object kept out of play with `template` on, and a building tool places copies of it, snapped together.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `cost` | Cost | whole number, 0 to 9999 | `0` |  | What placing one takes from the builder: that many of its `cost_item` from their pack, or else of what their building tool pays with. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `cost_item` | Costs item | an object in the scene | none |  | An item whose `cost` of them placing one takes from its builder's pack, such as wood a survivor chopped for a log wall, or planks for a barricade: refused, saying how many more they need, when the pack carries fewer. Empty takes the cost from what the building tool pays with. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `health` | Health | whole number, 1 to 999 | `6` |  | How much wear it takes before it breaks. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `kind` | Kind | one of `foundation`, `floor`, `wall`, `doorway`, `roof`, `stairs`, `raft` | `"wall"` |  | What it is: a foundation holds everything up, a floor spans a cell, a wall or doorway stands on an edge, a roof tops walls, stairs climb a storey, and a raft deck floats. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `overhang` | Overhang strength | number, 0 to 10000000 | `5000.0` | yes | The most weight, in newtons, its joins to pieces beside it carry: how far a floor reaches past what holds it. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stays` | Stays after falling | number, 0 to 600 | `20.0` |  | Seconds a fallen piece lies before it is cleared away. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `strength` | Strength | number, 0 to 10000000 | `40000.0` | yes | The most weight, in newtons, its joins to what holds it up carry. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `weight` | Weight | number, 1 to 100000 | `200.0` |  | Kilograms. Heavier pieces strain what holds them up. Fixed while the game plays: others read it from the game itself, not from the one object. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `build.placed` | keeps it; the object must carry it | its own object | Tells the pieces placed in play from the one copied. |
| `build.owner` | keeps it; the object must carry it | its own object | Remembers who built it. |
| `build.across` | keeps it; the object must carry it | its own object | Remembers its cell across. |
| `build.along` | keeps it; the object must carry it | its own object | Remembers its cell along. |
| `build.storey` | keeps it; the object must carry it | its own object | Remembers its storey. |
| `build.place` | keeps it; the object must carry it | its own object | Remembers where in its cell it is. |
| `build.ground_mm` | keeps it; the object must carry it | its own object | Remembers its building's ground floor. |
| `build.support` | keeps it; the object must carry it | its own object | Shows how well it is held up. |
| `build.fallen` | keeps it; the object must carry it | its own object | Counts the time since it fell. |
| `build.raft` | keeps it; the object must carry it | its own object | Remembers the raft a deck is part of. |
| `build.preview_for` | keeps it; the object must carry it | its own object | Marks the see-through copy a builder aims with. |
| `build.unpaid` | keeps it; the object must carry it | its own object | Remembers what its builder still pays for it. |
| `health.points` | keeps it; the object must carry it | its own object | Its wear left: at 0 it breaks. |
