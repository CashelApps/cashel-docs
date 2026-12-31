---
title: "StarterGear"
description: "The tools scripts gave one player beyond the StarterPack, as Roblox's: player.StarterGear."
part: "scripting"
slug: "scripting/familiar-object-names/startergear"
order: 54
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# StarterGear

The tools scripts gave one player beyond the `StarterPack`, as Roblox's: `player.StarterGear`. Their `Character` is given a copy of each beside the starter pack's from the next time it is given its set, as it joins or comes back, but not at once: give the character one now with `humanoid:EquipTool`. Set a tool's `Parent` to it to give one more, a template, a `Clone` of one or a `Tool` in play (which then leaves play, as Roblox moves it); a tool it lists leaves with `Destroy()` or `Parent = nil`. At most 16. What it holds is game state, saved and the same on every machine, and forgotten when the player leaves, unless the game keeps their character for them (`player_stays`). A change shows from the next batch of scripts, and a Tool in play leaves play only once the player is given it.

- `:GetChildren()`: The tools given, as templates, in the order given.
- `:FindFirstChild(name: string)`: The first tool given with that `Name`, or nil.
- `:FindFirstChildOfClass(class: string)`: The first tool given, for `"Tool"`; nil for any other class. `FindFirstChildWhichIsA` is the same.
- `:ClearAllChildren()`: Takes back every tool given.
- `:IsA(class: string)`: True for `"StarterGear"` and `"Instance"`.
- `.Name` (string): `StarterGear`. `ClassName` is the same.
- `.Parent` (Player): Its player.
