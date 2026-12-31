---
title: "Heat (heat)"
description: "Warms anything with needs near it: a campfire, a stove, a heater in a shelter, a forge."
part: "game-files"
slug: "game-files/behaviours/heat"
order: 451
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Heat (heat)

Warms anything with needs near it: a campfire, a stove, a heater in a shelter, a forge. A fire that needs fuel burns down, and a player nearby feeds it by pressing the use control with fuel in their pack. While it burns, hot things (the hot behaviour) lying in it warm towards its temperature and glow.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `feed` | Feed control | an input action's id | `"use"` |  | The control a player near it presses to put one piece of fuel on. |
| `heats_within` | Heats within | number, 0 to 100 | `0.75` |  | How near a hot thing must lie to warm in it, in tiles (metres in 3D): in the fire, not beside it. 0 heats nothing. |
| `lit_1` | Lit object 1 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_2` | Lit object 2 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_3` | Lit object 3 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_4` | Lit object 4 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_5` | Lit object 5 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_6` | Lit object 6 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_7` | Lit object 7 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `lit_8` | Lit object 8 | an object in the scene | none |  | An original scene object whose particle emitter and light follow this heat source. Emitters switch on while it burns; lights flicker and go dark when it goes out. If several heat sources name the same object, the one made first controls it. |
| `most` | Holds | whole number, 1 to 604800 | `3600` |  | The most burning time it holds, in seconds. |
| `needs_fuel` | Needs fuel | yes or no | `false` |  | Whether it burns down and needs fuel to keep giving warmth. A fire that is out is no workbench for recipes either. |
| `reach` | Reach | number, 0.1 to 100 | `4.0` |  | How far its warmth reaches, in tiles (metres in 3D). |
| `starts_with` | Starts with | whole number, 0 to 86400 | `120` |  | How long it burns before it first needs fuel, in seconds. |
| `temperature` | Temperature | whole number, -100 to 3000 | `800` |  | How hot it burns, °C: what a hot thing lying in it warms towards. A campfire burns about 800, a smith's forge 1,300. |
| `warmth` | Warmth | whole number, 0 to 100 | `50` |  | How much warmth it gives those near it, out of 100. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `heat.fuel` | keeps it; the object must carry it | its own object | The time it has left to burn. |
