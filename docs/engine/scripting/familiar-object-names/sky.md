---
title: "Sky"
description: "A world's sun, moon and stars, made with Instance.new(\"Sky\", game.Lighting)."
part: "scripting"
slug: "scripting/familiar-object-names/sky"
order: 64
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Sky

A world's sun, moon and stars, made with `Instance.new("Sky", game.Lighting)`. Its properties are the world's own sky settings, shared with every player, saved and rolled back; taking it off Lighting gives them back to the world. Numeric properties can be tweened; `CelestialBodiesShown` is a switch.

- `.StarCount` (number, settable): How many stars: 3000 on a new Sky.
- `.MoonAngularSize` (number, settable): The moon's width in degrees, 0 to 60: 0.53 (the real moon's) on a new Sky.
- `.SunAngularSize` (number, settable): The sun's drawn width in degrees, 0 to 60: 0.53 (the real sun's) on a new Sky. Its light and shadows stay the sun's.
- `.CelestialBodiesShown` (boolean, settable): Whether the sun, moon, stars and Milky Way are drawn: true on a new Sky. Hidden, they still light the world.
- `.Parent` (any, settable): Lighting or nil.
- `.Name` (string, settable): Sky until set.
- `.ClassName` (string): Sky.
- `:Destroy()`: Removes the Sky child.
- `:IsA(class: string)`: True for Sky and Instance.
