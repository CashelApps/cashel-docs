---
title: "PathfindingService"
description: "Ways round the level on its walking map, shaped like Roblox's: game:GetService(\"PathfindingService\")."
part: "scripting"
slug: "scripting/familiar-object-names/pathfindingservice"
order: 80
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PathfindingService

Ways round the level on its walking map, shaped like Roblox's: `game:GetService("PathfindingService")`. The Studio makes walking maps for the objects whose scripts use it; `game.find_path` is the same search. One search reaches only so far over the walking map, and a way has at most 256 corners.

- `:CreatePath(settings: {[string]: any}?)`: A path for walkers of one kind. The settings are Roblox's, in metres: `AgentRadius` (half the walker's width, 0.4 by default, so the way found fits a walker its size), `AgentHeight` (how tall it is: the way goes under nothing lower, on a map made for walkers that tall, which the Studio makes for the numbers written in the game's scripts and modules, up to four sizes of walker a scene; a height worked out as the game runs, or past those four, goes by the nearest map there is, so its way may go under something too low), `AgentCanJump` (false by default, where Roblox's is true: with true the way may jump gaps, fences and steps it can't walk, and drop off ledges), `AgentCanClimb` (true for a way that may go up and down ladders), `WaypointSpacing` (metres between waypoints along a straight stretch, 4 by default, or `math.huge` for only the corners), `PathSettings = { SupportPartialPath = true }` (a way that can't reach the goal, or is too long to find whole, still goes as near as it gets) and `Costs`. How high and how far a walker jumps are its own: `AgentJumpHeight` (1.2 by default) and `AgentJumpDistance` (3 by default), which should be what its `character.move` jumps. `Costs` is what a metre counts as on each kind of floor, by the floor's name in any case, such as `{ Road = math.huge, Grass = 2 }`, so the way keeps to the cheap floors as `game.find_path_with`'s does. The floors are `Ground`, `Grass`, `Rough`, `Trail`, `Path`, `Pavement`, `Road`, `Crossing` and `Water`, as the walking map names them; `Jump` and `Climb` are what a metre jumped or climbed counts as. A cost is a number above 0, and `math.huge` closes a floor, crossed only where there is no other way, or stops the jumps or climbs. Other names, such as Roblox's materials and modifier labels, change nothing. It can be made while the script loads.
- `:FindPathAsync(start: Vector3, finish: Vector3)`: A path with the default settings, already computed.
