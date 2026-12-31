---
title: "SoundService"
description: "The world's sounds, heard everywhere: Instance.new(\"Sound\", SoundService) makes one, and SoundService:FindFirstChild(name) finds one by its name."
part: "scripting"
slug: "scripting/familiar-object-names/soundservice"
order: 74
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundService

The world's sounds, heard everywhere: `Instance.new("Sound", SoundService)` makes one, and `SoundService:FindFirstChild(name)` finds one by its name. A `Sound` whose `Parent` is `workspace` is the world's too.

- `.Name` (string): `SoundService`.
- `.ClassName` (string): `SoundService`.
- `:FindFirstChild(name: string)`: One of the world's sounds by its name, or nil. While the script loads, before the game runs, any name is found, and looked up each time it is used.
- `:FindFirstChildOfClass(class: string)`: `Sound` for the world's first sound by name; nil for any other class.
- `:WaitForChild(name: string)`: As `FindFirstChild`, but stops with an error when the world has no such sound.
- `:GetChildren()`: The world's sounds by name, up to 16; none while the script loads.
- `:IsA(class: string)`: True for `"SoundService"` and `"Instance"`.
- `.PlayLocalSound`, refuses: Every player hears the same game, so there is no sound for one player alone: play one everywhere with `Instance.new("Sound", SoundService)`, or once with `game.play`.
