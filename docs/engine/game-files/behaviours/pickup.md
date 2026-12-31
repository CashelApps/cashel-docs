---
title: "Pickup (pickup)"
description: "Something to pick up: points, a key, a collectable, health or a life."
part: "game-files"
slug: "game-files/behaviours/pickup"
order: 466
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pickup (pickup)

Something to pick up: points, a key, a collectable, health or a life. Whatever touches it with an inventory takes it. Touches come from physics, so give it a body: fixed (static in 3D) with sensor on, so things touch it as they pass through. For an item a pack carries, give the object `item` and leave `pickup` off: a pack picks it up as it touches it.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `amount` | Amount | whole number, 1 to 9999 | `1` |  | How much it gives. |
| `gives` | Gives | one of `points`, `key`, `item`, `health`, `life` | `"points"` |  | What picking it up gives. |
