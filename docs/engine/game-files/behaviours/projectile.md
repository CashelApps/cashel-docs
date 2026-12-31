---
title: "Projectile (projectile)"
description: "Flies until it hits a wall or something with health, or its time runs out."
part: "game-files"
slug: "game-files/behaviours/projectile"
order: 469
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Projectile (projectile)

Flies until it hits a wall or something with health, or its time runs out. Give it damage to hurt what it hits. In 3D, give it a moving body, with no gravity to fly straight.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `lifetime` | Lifetime | number, 0.05 to 60 | `2.0` |  | How long it flies before it disappears, in seconds. |
| `stops_at_targets` | Stops at targets | yes or no | `true` |  | It disappears when it hits something with health. |
| `stops_at_walls` | Stops at walls | yes or no | `true` |  | It disappears when it hits the ground, a wall or anything else solid. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `projectile.age` | keeps it; the object must carry it | its own object | Counts how long it has flown. |
