---
title: "PhysicsService"
description: "Which bodies bump into which, as Roblox's: game:GetService(\"PhysicsService\")."
part: "scripting"
slug: "scripting/familiar-object-names/physicsservice"
order: 91
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PhysicsService

Which bodies bump into which, as Roblox's: `game:GetService("PhysicsService")`. A collision group is a named set of 3D bodies, and each pair of groups bumps or passes: teammates who walk through each other, pick-ups that never block a door. Every body starts in `Default`, and `part.CollisionGroup` puts it in another. Two groups set apart don't touch either, so `Touched` stays quiet between them. The far ground, roads and buildings a lot makes are met by every group. Called inside a handler; saved with the game, and brought back by a rollback.

- `:RegisterCollisionGroup(name: string)`: Adds a group, which bumps into every group, itself among them, until `CollisionGroupSetCollidable` says otherwise. A game has at most 31, `Default` among them; a name is 1 to 32 characters and capitals count.
- `:UnregisterCollisionGroup(name: string)`: Removes a group; its bodies go back to `Default`, which can't be removed.
- `:RenameCollisionGroup(from: string, to: string)`: Gives a group another name; its bodies stay in it.
- `:IsCollisionGroupRegistered(name: string)`: Whether the game has a group of that name.
- `:CollisionGroupSetCollidable(a: string, b: string, collidable: boolean)`: Whether the bodies of two groups bump into each other. The same group twice says it of its own bodies, such as teammates.
- `:CollisionGroupsAreCollidable(a: string, b: string)`: Whether the bodies of two groups bump into each other.
- `:GetRegisteredCollisionGroups()`: Every group, `Default` first. Bit `i` of a `mask`, counted from 0, says the group bumps into the list's group `i + 1`.
- `:GetMaxCollisionGroups()`: The most groups a game may have: 31.
- `:CreateCollisionGroup(name: string)`: Roblox's older name for `RegisterCollisionGroup`.
- `:RemoveCollisionGroup(name: string)`: Roblox's older name for `UnregisterCollisionGroup`.
- `:GetCollisionGroups()`: Roblox's older name for `GetRegisteredCollisionGroups`.
- `:SetPartCollisionGroup(part: Part, name: string)`: Roblox's older way to set `part.CollisionGroup`.
- `:CollisionGroupContainsPart(name: string, part: Part)`: Whether `part.CollisionGroup` is that group.
