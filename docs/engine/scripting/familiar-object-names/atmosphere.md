---
title: "Atmosphere"
description: "Roblox's Atmosphere on Lighting, made with Instance.new(\"Atmosphere\", game.Lighting)."
part: "scripting"
slug: "scripting/familiar-object-names/atmosphere"
order: 65
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Atmosphere

Roblox's Atmosphere on Lighting, made with `Instance.new("Atmosphere", game.Lighting)`. While it is on Lighting it is the fog, in place of Lighting's own, and hazes the real sky; its values are shared with every player, saved and rolled back, and tween like any other.

- `.Density` (number, settable): How thick the haze over far things is, 0 to 1: 0.395 on a new Atmosphere hides things about 545 metres off, 1 about 85.
- `.Offset` (number, settable): How much of the sky shows clear above the haze, 0 to 1: 0 (as made) hazes the sky too, 1 lays the haze on the land.
- `.Color` (Color3, settable): The haze's colour: Roblox's (199, 170, 107) on a new Atmosphere.
- `.Decay` (Color3, settable): The real sky's haze colour away from the sun: Roblox's (92, 60, 13) on a new Atmosphere.
- `.Glare` (number, settable): The glow round the sun on the real sky, 0 to 10: 0 as made.
- `.Haze` (number, settable): How hazy the real sky is, 0 to 10, over the world's own `turbidity`: 0 as made.
- `.Parent` (any, settable): Lighting or nil.
- `.Name` (string, settable): Atmosphere until set.
- `.ClassName` (string): Atmosphere.
- `:Destroy()`: Removes the Atmosphere child.
- `:IsA(class: string)`: True for Atmosphere and Instance.
