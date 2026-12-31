---
title: "Start point (start_point)"
description: "Where players start, facing the way it faces, as Unreal's PlayerStart and Roblox's SpawnLocation; a player who loses a life before reaching a save point comes back at one too."
part: "game-files"
slug: "game-files/behaviours/start-point"
order: 481
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Start point (start_point)

Where players start, facing the way it faces, as Unreal's PlayerStart and Roblox's SpawnLocation; a player who loses a life before reaching a save point comes back at one too. Put it on any object, usually an empty `marker` place: in 3D players stand on it. With several, a player takes one meant for that player, else one for their team, else one for anyone.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `order` | Order | whole number, 0 to 9999 | `0` |  | Its place among the start points: lower comes first, and a tie goes to the object made first. |
| `pick` | Picking | one of `in_order`, `random`, `furthest` | `"in_order"` |  | How a player is given one of several start points meant for them: the first free one in order, a free one at random from the game's seed, or the one furthest from the other players. When start points disagree, the first in order decides. |
| `player` | For player | whole number, 0 to 1008 | `0` |  | Only this player starts here, 1 being player 1; 0 lets any player. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `start_point.on` | keeps it; the object must carry it | its own object | Whether it starts players: one that is off starts nobody. A script may turn it on and off, as a SpawnLocation's Enabled. |
| `start_point.team` | keeps it; the object must carry it | its own object | The team it starts; 0 starts any team, as a SpawnLocation that is Neutral. |
| `team.number` | changes it when carried | the objects it acts on | Puts a player with no team on the team with the fewest players, when every start point is for a team. |
| `respawn.at` | reads it when carried | the objects it acts on | Where a player comes back first: the save point it reached, or the spot a script named as its RespawnLocation. |
| `respawn.now` | changes it when carried | the objects it acts on | Brings back a player a script asked to come back (LoadCharacter), and clears the ask. |
| `health.points` | changes it when carried | the objects it acts on | Fills a player's health when it comes back. |
| `health.safe` | changes it when carried | the objects it acts on | Keeps a player that comes back safe for a moment, from all but weapons. |
| `look.yaw` | changes it when carried | the objects it acts on | Turns a 3D player to look the way it faces. |
| `look.pitch` | changes it when carried | the objects it acts on | Levels a 3D player's look as it arrives. |
| `facing.x` | changes it when carried | the objects it acts on | Turns a 2D player to face the way it faces. |
| `character.vx` | changes it when carried | the objects it acts on | Stops a 3D player that arrives. |
| `character.vy` | changes it when carried | the objects it acts on | Stops a 3D player that arrives. |
| `character.vz` | changes it when carried | the objects it acts on | Stops a 3D player that arrives. |
