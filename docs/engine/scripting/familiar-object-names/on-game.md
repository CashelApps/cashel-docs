---
title: "On game"
description: "The game object holds the familiar services, such as Workspace, Players and Lighting, and a few functions of its own, such as GetService."
part: "scripting"
slug: "scripting/familiar-object-names/on-game"
order: 31
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# On game

The `game` object holds the familiar services, such as Workspace, Players and Lighting, and a few functions of its own, such as GetService. This page lists each one and what it does.

- `game:Restart()`: `game.restart()`: starts a single-player game again after this tick, in its start scene once it has changed scene and else in the scene it is in; refused online and at start-up (since script API 96).
- `game:GetService(name: string)`: A service by name: Workspace, Players, RunService, ServerStorage, ReplicatedStorage, ContextActionService, UserInputService, (since script API 5) TweenService, (since script API 9) PathfindingService, (since script API 16) DataStoreService, (since script API 41) SoundService, (since script API 50) Lighting, (since script API 230) MaterialService or (since script API 257) PhysicsService.
- `game:FindService(name: string)`: The same as `GetService`.
- `game.Workspace` (Workspace): The objects in play.
- `game.Players` (Players): The players.
- `game.RunService` (RunService): The tick's events.
- `game.ServerStorage` (Storage): The scene's objects as templates to copy.
- `game.ReplicatedStorage` (Storage): The scene's objects as templates to copy.
- `game.Loaded` (event): Once, before the first tick: the start-up step that builds the world, like a rule's `on_start`. Connect at the top level of a rule's script.
- `game.Lighting` (Lighting): The world's time of day, fog, rain, snow, wet ground and clouds, and its screen effects.
- `game.StarterPack` (StarterPack): The tools every character the game gives a player starts with, as Roblox's: `game.StarterPack`, which `game:GetService("StarterPack")` gives too.
