---
title: "Witness (witness)"
description: "Sees crimes and tells the police: a passer-by, a shopkeeper, a camera."
part: "game-files"
slug: "game-files/behaviours/witness"
order: 493
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Witness (witness)

Sees crimes and tells the police: a passer-by, a shopkeeper, a camera. Something out of health or knocked down sees nothing.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `sight` | Sight | number, 1 to 500 | `25.0` |  | How far it sees a crime, in tiles (metres in 3D), with nothing solid between. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `health.points` | reads it when carried | its own object | Out of health, it sees nothing. |
| `ragdoll.limp` | reads it when carried | its own object | Knocked down, it sees nothing. |
