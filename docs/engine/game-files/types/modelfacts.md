---
title: "ModelFacts"
description: "What the importer read from a model's GLB file, so checks and the assistant know it without opening the file."
part: "game-files"
slug: "game-files/types/modelfacts"
order: 290
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModelFacts

What the importer read from a model's GLB file, so checks and the assistant know it without opening the file.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `materials` | whole number from 0 | yes | How many materials it has. |
| `size` | 3 × number | yes | Its size in metres: width (x), height (y) and depth (z) of the box around it. |
| `triangles` | whole number from 0 | yes | How many triangles it has. |
| `animations` | list of text | no | The names of its animations, such as "run". |
| `bones` | list of `ModelBone` | no | The bones of its skeleton, each after the bone that holds it, so scripts can find a bone by name and move it. Empty for a model without one, or one imported before bones were recorded. |
| `clip_seconds` | list of number | no | How long each of its animations lasts, in seconds, in the order of `animations`, so scripts know a clip's length and when it ends. Empty when the importer didn't record them. |
| `lowest` | number or null | no | How far above its origin its lowest point is, in metres: 0 for a model standing on its origin, negative for one that reaches below it, from -100000 to 100000. Absent for a model imported before this was recorded (from format 71), whose plants then bend from their origin. A swaying plant bends from here when it doesn't say `wind_root`. |
| `markers` | list of `ClipMarker` | no | Named moments in its animations, such as a footstep, which scripts hear as the animation passes them. They come from the animation's `extras` in the file, or are written in the game. |
| `material_names` | list of text | no | The names its file gives its materials, such as "coat", in the file's order, each once: what `material_colours` and `game.set_material_colour` call them by (from format 159). Empty when none has a name a game can write, and for a model imported before they were recorded. |
| `node_data` | text or null | no | Model glTF extras as JSON: node records in index order, followed by other objects' records by path; absent when none carries extras. |
