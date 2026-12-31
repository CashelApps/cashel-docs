---
title: "StarterPack"
description: "The tools every character the game gives a player starts with, as Roblox's: game.StarterPack."
part: "scripting"
slug: "scripting/familiar-object-names/starterpack"
order: 53
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# StarterPack

The tools every character the game gives a player starts with, as Roblox's: `game.StarterPack`. They are the scene's templates whose `starter_pack` setting is on, in the scene's order. A character placed in the scene is given a copy of each on the game's first tick, each player's copy of the player template on the tick they join, and a character that comes back after a lost life or `player:LoadCharacter()` a fresh set in place of the one it carried. A `holdable` thing is carried whole (in hand while the hand is free, else put away in the `Backpack`, as its `starter_place` says) and an `item` goes in the character's pack. The copies come into play as that tick ends, so a script reads them from the next. The game sets what it holds, so it can't be changed: give one player more with `player.StarterGear`.

- `:GetChildren()`: The starter tools, as templates: `Clone` one to make a copy.
- `:FindFirstChild(name: string)`: The first starter tool with that `Name`, or nil.
- `:FindFirstChildOfClass(class: string)`: The first starter tool, for `"Tool"`; nil for any other class. `FindFirstChildWhichIsA` is the same.
- `:IsA(class: string)`: True for `"StarterPack"` and `"Instance"`.
- `.Name` (string): `StarterPack`. `ClassName` is the same.
