---
title: "SceneryCopy"
description: "One scenery copy a terrain's rules place: what Terrain:FindScenery lists, the same on every machine."
part: "scripting"
slug: "scripting/familiar-object-names/scenerycopy"
order: 87
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SceneryCopy

One scenery copy a terrain's rules place: what `Terrain:FindScenery` lists, the same on every machine.

- `.Id` (string): Its id, its own for the rest of the game, for `Terrain:TakeScenery` and `Terrain:RemoveScenery`.
- `.Name` (string): The id of the document object it copies, as `FindScenery`'s `name` names it.
- `.Position` (Vector3): Where its foot stands.
