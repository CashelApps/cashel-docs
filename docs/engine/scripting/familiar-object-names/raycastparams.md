---
title: "RaycastParams"
description: "Which objects a workspace:Raycast sees."
part: "scripting"
slug: "scripting/familiar-object-names/raycastparams"
order: 58
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# RaycastParams

Which objects a `workspace:Raycast` sees.

- `RaycastParams.new()`: Settings that see every solid object.
- `.FilterDescendantsInstances` ({Part}, settable): Up to 32 objects the `FilterType` applies to; empty at first.
- `.FilterType` (any, settable): `Enum.RaycastFilterType.Exclude` (the default) passes through the listed objects; `Include` sees only them.
- `.IgnoreWater` (boolean, settable): True when the ray passes through water's surface; false at first, so a ray meets water, as in Roblox.
- `.CollisionGroup` (string, settable): The collision group the ray or sweep looks as, as Roblox's: it passes what that group passes. `"Default"` at first.
