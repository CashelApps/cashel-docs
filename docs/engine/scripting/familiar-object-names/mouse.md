---
title: "Mouse"
description: "A player's mouse, from player:GetMouse()."
part: "scripting"
slug: "scripting/familiar-object-names/mouse"
order: 45
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Mouse

A player's mouse, from `player:GetMouse()`. What it points at is worked out by the engine before the scripts' calls, the same on every machine: in 3D a ray from the game's camera through the pointer to the first solid it meets, in 2D the object drawn on top under the pointer. A pointer locked for mouse look points through the middle of the view.

- `.X` (number): Across from the view's left edge, in screen points on a view 720 points high; 0 while the pointer is not over the view.
- `.Y` (number): Down from the view's top edge.
- `.ViewSizeX` (number): The view's width in the same points.
- `.ViewSizeY` (number): The view's height: 720.
- `.Hit` (CFrame?): Where the pointer meets the world, facing along the ray: on the object it points at, or the ray's far end. Nil without a ray: the pointer is not over the view, or a 3D game has no camera.
- `.Target` (Part?): The object the pointer points at, or nil.
- `.UnitRay` (any): The ray, as a table with `Origin` and `Direction` (one long), or nil without one.
- `.Origin` (CFrame?): Where the ray starts, facing along it.
- `.Button1Down` (event): Hears the left button go down. Connect while the script loads, in a rule or in the script of the object the player controls.
- `.Button1Up` (event): Hears the left button come up.
- `.Button2Down` (event): Hears the right button go down.
- `.Button2Up` (event): Hears the right button come up.
- `.Move` (event): Hears the pointer move.
- `.Icon`, refuses: Stops with an error: the pointer's look belongs to the window, the same for every game.
- `.TargetFilter`, refuses: Stops with an error: the mouse points at what is drawn. Cast your own ray with `workspace:Raycast` and `RaycastParams` to leave objects out.
