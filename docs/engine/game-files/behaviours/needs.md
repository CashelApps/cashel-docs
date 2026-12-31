---
title: "Needs (needs)"
description: "Hunger, thirst and warmth, each out of 100, that run down over time and cost health when empty or freezing."
part: "game-files"
slug: "game-files/behaviours/needs"
order: 463
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Needs (needs)

Hunger, thirst and warmth, each out of 100, that run down over time and cost health when empty or freezing. Eating and drinking from its pack fill them; the clothing its pack carries and fires near it warm it, or, when its pack has worn slots, only the clothing it wears there. A screen text shows them, such as {player.needs.food}.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `heal_every` | Heal every | number, 0 to 3600 | `20.0` |  | Seconds between each point of health won back while food, water and warmth are all above half. 0 never heals this way. |
| `hunger_every` | Hungry every | number, 0 to 3600 | `12.0` | yes | Seconds for food to fall by one. 0 never gets hungry. |
| `hurt_every` | Hurt every | number, 0.1 to 3600 | `10.0` |  | Seconds between each point of health lost while starving, parched or freezing. |
| `outside` | Warmth outside | whole number, 0 to 100 | `100` |  | How warm the world is, out of 100. Below 20 freezes anyone without clothing or a fire; 100 never gets cold. |
| `thirst_every` | Thirsty every | number, 0 to 3600 | `8.0` | yes | Seconds for water to fall by one. 0 never gets thirsty. |
| `warm_every` | Warms every | number, 0.1 to 3600 | `2.0` |  | Seconds for warmth to move one point towards how warm it is where it stands. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `needs.food` | keeps it; the object must carry it | its own object | Its food, out of 100. |
| `needs.water` | keeps it; the object must carry it | its own object | Its water, out of 100. |
| `needs.warmth` | keeps it; the object must carry it | its own object | Its warmth, out of 100. |
| `health.points` | changes it when carried | its own object | Takes health while starving, parched or freezing, and heals it while well. |
