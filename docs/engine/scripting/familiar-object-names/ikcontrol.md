---
title: "IKControl"
description: "A rig control, as Roblox's: Instance.new(\"IKControl\") with its Parent the Humanoid of a character, or the AnimationController or Animator of any object whose model has bones, bends the chain of bones from its ChainRoot down to its EndEffector to bring the end to its Target: a hand onto a ledge…"
part: "scripting"
slug: "scripting/familiar-object-names/ikcontrol"
order: 102
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# IKControl

A rig control, as Roblox's: `Instance.new("IKControl")` with its `Parent` the `Humanoid` of a character, or the `AnimationController` or `Animator` of any object whose model has bones, bends the chain of bones from its `ChainRoot` down to its `EndEffector` to bring the end to its `Target`: a hand onto a ledge or a wheel, a foot onto a step, a head turned to look, the off hand onto the fore-grip of the rifle the character carries. The engine keeps it on the object as game state, in one of the object's eight slots, so it is saved with the game, comes back with a rollback and eases its weight over its `SmoothTime`; only the weight eases, so a `Target` that moves or is set to something else is reached at once. The pose it gives is only drawn, and never moves the game. It reaches once it is on an object in play with both bones and a `Target`. What a call reads of one is the engine's, as the batch began, with what the call has set since; each change lands as the batch ends, and a tick changes rig controls at most 512 times. One made while the script loads goes on its object as the object comes into play and stays for the whole game: a call's changes go to it, but its bones, `Parent` and `Name` stay. `humanoid:FindFirstChildOfClass("IKControl")` finds one in play.

- `.Type` (any, settable): What it matches, an `Enum.IKControlType`: `Transform` until set.
- `.ChainRoot` (Bone?, settable): The top bone of the chain it bends, a `Bone` of its object's model, such as `character:FindFirstChild("UpperArm", true)`: the `EndEffector` or a bone above it.
- `.EndEffector` (Bone?, settable): The bone it brings to its target, a `Bone` of its object's model.
- `.Target` (Part | Attachment | Bone | nil, settable): What it reaches for: a part in play, whose middle it follows as the part moves, an `Attachment` on one, whose place it follows, or a `Bone` of the model it bends, which it follows as the model is drawn, such as the fore-grip bone of a rifle the character's model holds. Another object's bone can't be one. A `Target` that moves is reached at once: `SmoothTime` eases only the weight.
- `.Pole` (Part | Attachment | Bone | nil, settable): What the chain's first bend points towards, such as an elbow or a knee: a part in play, an `Attachment` on one or a `Bone` of the model it bends.
- `.Offset` (CFrame, settable): A move and turn of its target, in the target's own space (a bone's in unscaled metres): none until set.
- `.Weight` (number, settable): How much of the way it reaches, from 0 to 1: 1 until set.
- `.SmoothTime` (number, settable): How long it takes to ease to a new `Weight`, or in and out as it is switched on and off, seconds, from 0 to 10: 0.05 until set. Only the weight eases: a moved `Target` is reached at once.
- `.Enabled` (boolean, settable): Whether it reaches: true until set.
- `.Priority` (number, settable): Its order among its object's rig controls, a whole number: higher bends later, on top. 0 until set.
- `.Parent` (Animator?, settable): The `Humanoid`, `AnimationController` or `Animator` of the object it bends.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): `IKControl`.
- `:Destroy()`: Takes it off its object as the batch ends. One made while the script loads stays: set its `Enabled` to false instead.
- `:IsA(class: string)`: True for `"IKControl"` and `"Instance"`.
