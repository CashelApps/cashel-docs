---
title: "Backpack"
description: "A player's put-away Tools, as Roblox's: player.Backpack."
part: "scripting"
slug: "scripting/familiar-object-names/backpack"
order: 52
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Backpack

A player's put-away `Tool`s, as Roblox's: `player.Backpack`. It lists the things with the `holdable` behaviour their `Character` carries but holds in no hand, such as a rifle slung on its back, in the order they came into play, as of the start of this batch of scripts: `game.carried` without `game.in_hand`'s. `humanoid:EquipTool(tool)` takes one into a hand, `humanoid:UnequipTools()` stows what the hands hold, and from API 252 `tool.Parent = player.Backpack` puts a Tool or a `Clone` of one in it.

- `:GetChildren()`: The Tools put away. Called inside a call, such as a `Heartbeat`.
- `:FindFirstChild(name: string)`: The first Tool put away with that `Name`, or nil.
- `:FindFirstChildOfClass(class: string)`: The first Tool put away, for `"Tool"`; nil for any other class. `FindFirstChildWhichIsA` is the same.
- `:IsA(class: string)`: True for `"Backpack"` and `"Instance"`.
- `.Name` (string): `Backpack`. `ClassName` is the same.
- `.Parent` (Player): Its player.
