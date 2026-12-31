---
title: "Inventory (inventory)"
description: "Takes the pickups it touches (points, health, lives, and the older key and collectable counters) and opens the doors those counters open."
part: "game-files"
slug: "game-files/behaviours/inventory"
order: 456
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Inventory (inventory)

Takes the pickups it touches (points, health, lives, and the older key and collectable counters) and opens the doors those counters open. It carries no items: for an inventory of items use `pack`, and for a locked door a `door` with `needs_item`. It keeps only what it has shared state for.

It counts pickups without slots; pack is the one to use for new games.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `takes_when_full` | Takes pickups when full | yes or no | `false` |  | Takes a pickup even when it can hold no more of what it gives, using the pickup up. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `inventory.keys` | changes it when carried | its own object | Adds keys it picks up and spends them on doors. |
| `inventory.items` | changes it when carried | its own object | Adds collectables it picks up, which doors count. |
| `score.points` | changes it when carried | its own object | Adds points it picks up. |
| `health.points` | changes it when carried | its own object | Adds health it picks up, up to its most. |
| `lives.left` | changes it when carried | its own object | Adds lives it picks up. |
