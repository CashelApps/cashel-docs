---
title: "Grab (grab)"
description: "Its player grabs any loose thing physics moves with the pointer, or the middle of the view while the pointer is locked or on a controller, and drags it by the point they took: across the floor, onto a stack or a bench, or a door open by its handle."
part: "game-files"
slug: "game-files/behaviours/grab"
order: 448
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Grab (grab)

Its player grabs any loose thing physics moves with the pointer, or the middle of the view while the pointer is locked or on a controller, and drags it by the point they took: across the floor, onto a stack or a bench, or a door open by its handle. Heavy things outweigh its strength. In 3D, 2D, first and third person.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `grab` | Grab control | an input action's id | `"grab"` |  | Held to grab what is under the pointer and drag it; let go to drop it, or flick and let go to throw it. |
| `reach` | Reach | number, 0.1 to 1000 | `3.0` |  | How far from its holder a thing may be grabbed and dragged, metres. |
| `stiffness` | Stiffness | number, 0 to 10000 | `400.0` |  | How hard the drag pulls for each metre the thing is behind, newtons a metre for each kilogram held: higher follows the pointer more tightly. |
| `strength` | Strength | number, 0 to 1000000 | `400.0` |  | The most the drag pulls with, newtons: about 400 for one hand, so a chair lifts and a boulder only slides. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `controls.held` | reads it when carried | its own object | Lets go of what it holds, and takes nothing, while it is held still. |
