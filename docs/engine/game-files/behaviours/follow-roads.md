---
title: "Follow roads (follow_roads)"
description: "Walks along a 2D game's pavements and paths, or drives along its lanes, taking its own way at every junction: a villager on the paths, traffic in a town, a rival car round a track."
part: "game-files"
slug: "game-files/behaviours/follow-roads"
order: 446
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Follow roads (follow_roads)

Walks along a 2D game's pavements and paths, or drives along its lanes, taking its own way at every junction: a villager on the paths, traffic in a town, a rival car round a track. It first goes to the nearest road it can follow.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `follows` | Follows | one of `walkers`, `cars`, `buses`, `bikes`, `trams` | `"walkers"` |  | What it is: walkers keep to pavements and paths, and cars, buses, bikes and trams to the lanes that take them. |
| `gap` | Keeps back | number, 0 to 100 | `1.5` |  | A driver stays this far behind whatever follows the lanes ahead of it on its way, in tiles, slowing as a driver does, and stops at red lights and where its road ends. 0 drives through. |
| `reach` | Looks for a road within | number, 0.1 to 1000 | `8.0` |  | How far it looks for a road to follow when it isn't on one, in tiles. |
| `speed` | Speed | number, 0 to 100 | `1.5` | yes | How fast it goes, in tiles a second. A driver goes no faster than its lane's speed limit. |
| `turns_to_face` | Turns to face | one of `no`, `right`, `up`, `left`, `down` | `"no"` |  | Turns it the way it goes, by which way its picture faces when it isn't turned; no leaves its turn alone. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `follow_roads.on` | keeps it; the object must carry it | its own object | Which road or lane it follows. |
| `follow_roads.along` | keeps it; the object must carry it | its own object | How far along it is. |
| `follow_roads.speed` | keeps it; the object must carry it | its own object | How fast it goes now. |
| `follow_roads.way` | keeps it; the object must carry it | its own object | Which way along the paths a walker walks. |
| `follow_roads.turns` | keeps it; the object must carry it | its own object | How many ways it has chosen. |
| `facing.x` | changes it when carried | its own object | Turns it left or right the way it goes. |
| `facing.y` | changes it when carried | its own object | Turns it up or down the way it goes. |
| `lamps.braking` | changes it when carried | its own object | Lights a driver's brake lamps while it slows or waits, on a vehicle that keeps its lamps. |
| `status.move_speed` | reads it when carried | its own object | Drives or walks at that share of its speed, while a lasting effect slows or speeds it. |
| `controls.held` | reads it when carried | its own object | Stops where it is while it is held still. |
