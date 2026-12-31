---
title: "Armour (armour)"
description: "Takes part of each weapon hit, and of each hit a script lands with game.damage, instead of health, wearing down as it does, until none is left."
part: "game-files"
slug: "game-files/behaviours/armour"
order: 426
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Armour (armour)

Takes part of each weapon hit, and of each hit a script lands with `game.damage`, instead of health, wearing down as it does, until none is left.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `absorbs` | Takes | whole number, 0 to 100 | `50` | yes | How much of each hit the armour takes instead of health while any is left, in percent. |
| `most` | Most armour | whole number, 0 to 9999 | `100` |  | The most armour it can have, and what it starts with. Lowered in play, its armour comes down to it. |
| `takes_touches` | Takes touches too | yes or no | `false` |  | The armour also takes its share of a `damage` touch, like lava, spikes or an enemy. Off, only weapon hits and `game.damage` wear it down. Stomps and creatures' attacks never meet it. What is worn takes its share of every hit either way. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `armour.points` | keeps it; the object must carry it | its own object | The armour left. |
