---
title: "Resists (resists)"
description: "Takes less, or more, of one type of damage: 50 halves fire, 100 takes none, -100 takes double."
part: "game-files"
slug: "game-files/behaviours/resists"
order: 475
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Resists (resists)

Takes less, or more, of one type of damage: 50 halves fire, 100 takes none, -100 takes double. Attach it once for each type.

Other name: `resistance`.

Other name: `weakness`.

Other name: `immunity`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `by` | By | whole number, -1000 to 100 | `50` | yes | How much of that damage it does not take, in percent. 100 takes none. Below 0 is a weakness: -100 takes double. |
| `damage_type` | Damage type | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `""` |  | The type it resists: the name a `damage` or `weapon` gives its `damage_type`. |
