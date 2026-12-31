---
title: "Player"
description: "A player."
part: "scripting"
slug: "scripting/familiar-object-names/player"
order: 49
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Player

A player.

- `.UserId` (number): The player's number, from 1.
- `.Name` (string): `Player1`, `Player2` and so on. `DisplayName` is the same.
- `.Character` (Part?): The first object in play the player controls.
- `.CharacterAdded` (event): Fires with the character made for the player as they join: their copy of the game's player template. Connect while the script loads, on `Players:GetPlayerByUserId(n)`; inside a `PlayerAdded` function read `player.Character` instead, which is already there.
- `.Backpack` (Backpack): The `Tool`s their `Character` carries but holds in no hand, as Roblox's.
- `.StarterGear` (StarterGear): The tools scripts gave this player beyond the `StarterPack`, as Roblox's: their `Character` is given them too from the next time it is given its set.
- `:GetMouse()`: The player's mouse: where their pointer is, what it points at and its buttons. Every machine reads the same one, so any script may read any player's mouse.
- `.CurrentCamera` (Camera): The player's own camera: what a script sets on it is that player's view alone, over what is set on every player's (`workspace.CurrentCamera` in a rule).
- `.RespawnLocation` (SpawnLocation?, settable): Where the player's `Character` comes back after losing a life or `LoadCharacter`: a `SpawnLocation`, or any object, such as a save point the character touched, which sets it too. Nil comes back at a start point meant for the player, or where the character first started. The character's scene needs a start point.
- `.TeamColor` (BrickColor, settable): The player's team, as a `BrickColor`: it starts at the `SpawnLocation`s with the same `TeamColor`, and comes back at them. `White` while on no team; a player on no team when every start point is a team's joins the team with the fewest players as the game starts. Kept on its `Character`.
- `.Neutral` (boolean, settable): True while the player is on no team; setting it true takes the player off its team.
- `:LoadCharacter()`: Brings the player's `Character` back later this tick, after physics: stopped, with full health and facing its start point's way, at its `RespawnLocation`, or else a start point meant for it, or else where it first started.
- `.Team`, refuses: A team here is its colour: read or set `player.TeamColor`, a `BrickColor`.
