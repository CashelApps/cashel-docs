---
title: "set_compute"
description: "Create or replace one of the game's computes: heavy maths run on the graphics card for drawing."
part: "game-files"
slug: "game-files/edits/set-compute"
order: 89
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_compute

Create or replace one of the game's computes: heavy maths run on the graphics card for drawing. A compute names the pictures and lists it keeps there and the steps of compute shaders that fill them, and, in a game that plays alone only, the list it reads back to the game's scripts. Kept as `compute/<compute>.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `compute` | `ComputeId` | yes | The compute. |
| `definition` | `Compute` | yes | The whole compute. |
