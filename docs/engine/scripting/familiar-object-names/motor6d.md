---
title: "Motor6D"
description: "A bone of a model, found with obj:FindFirstChildOfClass(\"Motor6D\"), then by name."
part: "scripting"
slug: "scripting/familiar-object-names/motor6d"
order: 78
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Motor6D

A bone of a model, found with `obj:FindFirstChildOfClass("Motor6D")`, then by name. Motor6D and Bone are two names for the same bone: setting either's Transform sets the same thing and counts toward the 1,024 bones a tick can set. A Bone returned by name also answers IsA("Motor6D"). The model's rig decides which bone holds which; Part0, Part1, C0 and C1 can't be changed. Transform works on rigid mesh parts and skinned bones, over their playing clips or rest pose.

- `.Name` (string): Its name in the model, such as `Head`.
- `.ClassName` (string): `Motor6D`.
- `.Parent` (Motor6D | Part): The bone that holds it, or the object for a bone nothing holds.
- `.Transform` (CFrame, settable): The offset laid over the bone, `CFrame.identity` for none: `bone.Transform = CFrame.Angles(0, math.rad(30), 0)` turns it. Setting it tells the engine, which keeps it; a tick sets at most 1,024 bones, so set it when it changes.
- `:FindFirstChild(name: string, recursive: boolean?)`: A bone it holds, by name; with `recursive` true, one anywhere below it.
- `:FindFirstDescendant(name: string)`: `FindFirstChild(name, true)`.
- `:FindFirstChildOfClass(class: string)`: The first child for Motor6D, Bone or Attachment; nil for other classes.
- `:WaitForChild(name: string)`: As `FindFirstChild`, but stops with an error when it holds no such bone.
- `:GetChildren()`: The bones it holds.
- `:GetDescendants()`: Every bone below it, each after the bone that holds it.
- `:IsA(class: string)`: True for Motor6D, Bone, Attachment and Instance.
- `:IsDescendantOf(other: Motor6D | Bone | Part)`: Whether `other` is its object or a bone above it.
- `:GetFullName()`: Its object's name, a dot and its own name.
