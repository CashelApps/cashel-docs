---
title: "MissionGoal"
description: "One goal of a step."
part: "game-files"
slug: "game-files/types/missiongoal"
order: 286
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MissionGoal

One goal of a step. Places are an object (`object`, by id; the one in play, or its first copy) or a point (`at`, `[x, y, z]` in metres, or `[x, y, 0]` in tiles in 2D).

One of: `reach` (Go here: met once the crew (`who`) gets within `within` of the place.); `stay` (Stay at a place for `seconds` without leaving it: crack a vault, keep watch, hold a point. Leaving starts the count again.); `collect` (Collect: the crew carry `count` of an item between them in their packs (`who` narrows whose packs count).); `deliver` (Deliver: bring `count` of an item to a place. They are taken from the packs of the crew there as the goal is met.); `defend` (Defend: keep an object in play with health above 0 for `seconds`. It falling fails the mission.); `escape` (Escape: get `beyond` metres from a place, lose the wanted level, or both.); `survive` (Survive: last `seconds` with the mission still on.); `ride` (Ride in a vehicle, or drive it: the heist's getaway driver at the wheel.); `stop` (Stop something: an object slower than `speed` for `seconds` with someone of the crew within `within` of it, as a getaway car boxed in or a runner caught.); `removed` (Take something out: no object of this kind (it or a copy) left in play, or each one's health at 0 (`or_down`).); `state` (A shared-state value: any game or story state, such as a Yarn story variable on the player or a door's `open`.).
