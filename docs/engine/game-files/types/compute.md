---
title: "Compute"
description: "One compute: the pictures and lists it keeps on the graphics card and the steps that fill them."
part: "game-files"
slug: "game-files/types/compute"
order: 192
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Compute

One compute: the pictures and lists it keeps on the graphics card and the steps that fill them.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `steps` | list of `ComputeStep` | yes | Its steps, run in order each time the compute runs. |
| `budget_ms` | number or null | no | The graphics card time it may take in one frame, in milliseconds. Over it, a compute may run less often, or not at all, with its plain look showing; the frame report says why. Left out, 2 milliseconds. |
| `every` | whole number from 0 | no | How many frames pass from one run to the next, from 1 (every frame, the default). Only a compute that runs on frames reads it. |
| `from` | `PluginId` or null | no | The plugin it was copied in from, if any, whose name its cost is shown under. |
| `lists` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `ComputeList` | no | The lists of numbers it keeps, by name. |
| `pictures` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `ComputePicture` | no | The pictures it keeps, by name. Other shaders read one as `<compute>.<picture>`. |
| `read_back` | `ComputeReadBack` or null | no | The list it reads back to the game's scripts (format 96), which only a game that plays alone only may have: a few numbers the compute sums up, such as how much dirt is left, heard between ticks a few frames after the run. A compute the game reads runs every time it is due, so a heavy one can lower the frame rate: keep it small, and run it less often with `every`. |
| `run` | `ComputeRun` | no | When it runs: on frames (the default), once when the game starts drawing, or only when asked. |
| `values` | map of `ComputeValue` | no | Values handed to its shaders by name: a shader's uniform member called `wind` reads the value `wind`. A number, or 2 to 4 numbers. |
