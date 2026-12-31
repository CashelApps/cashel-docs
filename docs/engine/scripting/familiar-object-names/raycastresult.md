---
title: "RaycastResult"
description: "What a ray met: what workspace:Raycast returns."
part: "scripting"
slug: "scripting/familiar-object-names/raycastresult"
order: 60
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# RaycastResult

What a ray met: what `workspace:Raycast` returns.

- `.Instance` (Part): The object the ray met.
- `.Position` (Vector3): Where it met it.
- `.Normal` (Vector3): The direction the surface faces there, one long.
- `.Distance` (number): How far along the ray it met it.
- `.Material` (any): The `Enum.Material` it met: a terrain's material where it met a terrain, `Water` for water's surface and any other object's `Material` (`Plastic` unless a script made it of another), as Roblox says.
