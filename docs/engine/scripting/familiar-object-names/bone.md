---
title: "Bone"
description: "One bone of the skeleton of an object's 3D model, found with obj:FindFirstChild(name, true) or obj:GetDescendants()."
part: "scripting"
slug: "scripting/familiar-object-names/bone"
order: 77
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Bone

One bone of the skeleton of an object's 3D model, found with `obj:FindFirstChild(name, true)` or `obj:GetDescendants()`. Its `Transform` is a move and a turn laid over the pose its animations give it, in the bone's own space, as in Roblox: the engine keeps it as game state until it is set again.

- `.Name` (string): Its name in the model, such as `Head`.
- `.ClassName` (string): `Bone`.
- `.Parent` (Bone | Part): The bone that holds it, or the object for a bone nothing holds.
- `.Transform` (CFrame, settable): The offset laid over the bone, `CFrame.identity` for none: `bone.Transform = CFrame.Angles(0, math.rad(30), 0)` turns it. Setting it tells the engine, which keeps it; a tick sets at most 1,024 bones, so set it when it changes.
- `:FindFirstChild(name: string, recursive: boolean?)`: A bone it holds, by name; with `recursive` true, one anywhere below it.
- `:FindFirstDescendant(name: string)`: `FindFirstChild(name, true)`.
- `:FindFirstChildOfClass(class: string)`: The first bone it holds, for `Bone`; nil for any other class.
- `:WaitForChild(name: string)`: As `FindFirstChild`, but stops with an error when it holds no such bone.
- `:GetChildren()`: The bones it holds.
- `:GetDescendants()`: Every bone below it, each after the bone that holds it.
- `:IsA(class: string)`: True for `Bone`, `Attachment` and `Instance`.
- `:IsDescendantOf(other: Bone | Part)`: Whether `other` is its object or a bone above it.
- `:GetFullName()`: Its object's name, a dot and its own name.
- `.TransformedWorldCFrame` (CFrame): Where the bone is in the world this tick, and how it is turned, as Roblox's: posed by the clips its object plays, the `Transform`s scripts set and its model's own rig controls, the same on every player's machine, in a replay and after a rollback. Read it inside a call, such as a `Heartbeat`: `hand.TransformedWorldCFrame.Position` is where a fist is for a spark. It is as of the start of this batch of scripts, and a tick's scripts read at most 1,024 posed bones and points, so keep what was read. `game.bone_world`.
- `.WorldCFrame` (CFrame): The same as `TransformedWorldCFrame`: a bone here has one place, the animated one.
- `.WorldPosition` (Vector3): Where `TransformedWorldCFrame` is, without its turn.
