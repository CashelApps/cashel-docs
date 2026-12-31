---
title: "Players"
description: "The players, numbered from 1."
part: "scripting"
slug: "scripting/familiar-object-names/players"
order: 41
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Players

The players, numbered from 1. A player is found through the object they control.

- `:GetPlayers()`: Every player controlling an object in play.
- `:GetPlayerFromCharacter(object: Part)`: The player controlling the object, or nil.
- `:GetPlayerByUserId(id: number)`: The player with that number.
- `.LocalPlayer`, refuses: Stops with an error: a script runs for the whole game, not for one player. Use `GetPlayerFromCharacter`, or the script of the object the player controls.
- `.PlayerAdded` (event): Fires with the `Player` on the tick they join, once the game has made their character from its player template, so `player.Character` is already theirs. A game with placed characters hears it too. Connect while the script loads; a rule's script hears every player.
- `.PlayerRemoving` (event): Fires with the `Player` on the tick they leave, while their character is still in play: it leaves as the tick ends unless the template's `player_stays` keeps it. Connect while the script loads.
