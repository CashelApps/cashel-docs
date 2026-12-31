---
title: "SpawnLocation"
description: "A start point, as Roblox's: a scene object with the start_point behaviour, which is a Part with these too."
part: "scripting"
slug: "scripting/familiar-object-names/spawnlocation"
order: 50
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SpawnLocation

A start point, as Roblox's: a scene object with the `start_point` behaviour, which is a `Part` with these too. Players start on the start points meant for them, facing their way, and a lost life with no save point comes back at one. The behaviour's `player` setting keeps a point for one player; `pick` chooses among several (in order, at random or the one furthest from other players). Players arriving together stand side by side.

- `.Enabled` (boolean, settable): Whether players start and come back here.
- `.Neutral` (boolean, settable): True when any team's players use it. Setting it false gives it the `TeamColor` Medium stone grey.
- `.TeamColor` (BrickColor, settable): The team whose players use it, when it isn't `Neutral`; setting it makes it a team's.
