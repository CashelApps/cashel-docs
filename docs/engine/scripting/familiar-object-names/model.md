---
title: "Model"
description: "Parts merged into one mesh: Instance.new(\"Model\"), made in a call."
part: "scripting"
slug: "scripting/familiar-object-names/model"
order: 97
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Model

Parts merged into one mesh: `Instance.new("Model")`, made in a call. It holds plain parts and `MeshPart`s not yet in play, and other Models, whose `Parent` is set to it. When its own `Parent` is set to `workspace`, its parts are merged into one mesh that comes into play as one object at the end of the tick: each part keeps its own colour, `Transparency` and `Material` (at most 32 different mixes of `Transparency`, `Material`, `MaterialVariant` and `CastShadow` in one Model), what it is made of and its own collisions, a box or a ball, and a part with `Transparency` 1 collides without being drawn. A Model merges at most 4,096 parts and 100,000 triangles. A MeshPart in play, or a copy of one, can't be merged: make it again with `AssetService:CreateMeshPartAsync`. Once in play the object is a `MeshPart`, which `Clone` copies; the Model can't be changed, moved or destroyed. `typeof` gives `"Instance"`.

- `.Name` (string, settable): Its name, `"Model"` until set. Set a name before placing the Model. The merged MeshPart keeps the assigned name, so `workspace:FindFirstChild(name)` and `workspace[name]` find the MeshPart from the next tick.
- `.ClassName` (string): `"Model"`.
- `.Parent` (any, settable): The Model holding it, `workspace` once it is in play, or nil. Setting it to `workspace` merges its parts and puts it in play, and to another Model puts it inside that one.
- `.PrimaryPart` (Part?, settable): One of its parts, whose `CFrame` is its pivot, or nil.
- `.WorldPivot` (CFrame, settable): Where it is moved from: set, its `PrimaryPart`'s `CFrame`, or the middle of the box round its parts.
- `.AmbientOcclusion` (number, settable): How much the engine darkens the creases where its parts meet and their own hollows as they merge, from 0 (none) to 1, its start, as an `EditableMesh`'s does; a `MeshPart` in it is darkened by both. A Model inside it takes its value. It changes only how the Model looks and costs the script nothing. Kept in hundredths, set before its `Parent` is set to `workspace`, and a `Clone` keeps it.
- `:GetChildren()`: Its parts and Models, in the order they went in.
- `:GetDescendants()`: Its parts and Models, and theirs.
- `:FindFirstChild(name: string, recursive: boolean?)`: The first part or Model in it with that `Name`, or nil. `model.Name` finds one too.
- `:FindFirstChildOfClass(class: string)`: The first part or Model in it of that `ClassName`, or nil.
- `:IsA(class: string)`: True for `"Model"`, `"PVInstance"` and `"Instance"`.
- `:GetPivot()`: Its `WorldPivot`.
- `:PivotTo(cf: CFrame)`: Moves and turns every part in it, so its pivot is at `cf`.
- `:MoveTo(position: Vector3)`: Moves every part in it, so its pivot is at `position`.
- `:GetBoundingBox()`: The middle and size of the box round its parts, lined up with the world.
- `:GetExtentsSize()`: The size of the box round its parts.
- `:Clone()`: A copy holding copies of its parts, not in play.
- `:Destroy()`: Takes it out of the Model holding it and empties it.
