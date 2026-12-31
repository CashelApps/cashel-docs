---
title: "Animation"
description: "Names a clip for an Animator to load: Instance.new(\"Animation\"), then set AnimationId to the clip's name, such as \"walk\" or a model's \"Armature|run\"."
part: "scripting"
slug: "scripting/familiar-object-names/animation"
order: 70
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Animation

Names a clip for an Animator to load: `Instance.new("Animation")`, then set `AnimationId` to the clip's name, such as `"walk"` or a model's `"Armature|run"`. Roblox's asset ids mean nothing here: the clips are the object's own.

- `.AnimationId` (string, settable): The clip's name.
- `.Name` (string, settable): A name for the script's own use.
