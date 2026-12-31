---
title: "Workspace"
description: "The objects in play: the global workspace."
part: "scripting"
slug: "scripting/familiar-object-names/workspace"
order: 38
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Workspace

The objects in play: the global `workspace`. `workspace.Coin` is the first object in play made from the scene object `Coin`.

- `:FindFirstChild(name: string)`: The first object in play with that name, the name people see in the scene, or nil. Objects are in the order they came into play: the scene's order, then copies as they were made, so where several share a name it finds the same one on every machine. A name no object has finds by the scene object's id instead, ignoring case and underscores, as before script API 15. `WaitForChild` stops with an error instead of returning nil.
- `:GetChildren()`: Every object in play. `GetDescendants` is the same. It costs about 45 ns of work for each object in the world, and up to 250 ns more for each object it lists.
- `:GetPartBoundsInRadius(position: Vector3, radius: number, params: OverlapParams?)`: With params, collider bounds overlapping the sphere in stable object order. Without params, objects within the radius by position, nearest first.
- `:GetPartBoundsInBox(where: CFrame, size: Vector3, params: OverlapParams?)`: Objects whose collider bounds overlap the oriented box, in stable object order.
- `:GetPartsInPart(part: Part, params: OverlapParams?)`: Objects whose collider shapes overlap the part, in stable object order. One question may test at most 4,096 shapes; a big mesh, terrain or compound uses more of that. A question past it stops with an error.
- `:Raycast(origin: Vector3, direction: Vector3, params: RaycastParams?)`: The first solid object or water's surface a ray from `origin` meets, or nil. `direction`'s length is how far it looks, up to 10,000. It sees objects where physics last left them and water as its waves were, at the start of this tick's scripts, and passes through triggers. Water is met unless `params.IgnoreWater` is true, as in Roblox; the result's `Instance` is then the water's part. A 2D game's ray goes along `X` and `Y` alone, its result's `Z` is 0, and it never meets water.
- `:Spherecast(position: Vector3, radius: number, direction: Vector3, params: RaycastParams?)`: The first solid object a ball of `radius` meets when moved along `direction`, or nil. `direction`'s length is how far it moves, up to 10,000. It never meets water. `Position` is the point on the object met, `Normal` faces out of it and `Distance` is how far the ball moved before touching: 0 when it starts touching or inside something, unlike Roblox, so 'would it fit here' has an answer. In a 2D game the ball is a circle.
- `:Blockcast(cframe: CFrame, size: Vector3, direction: Vector3, params: RaycastParams?)`: The first solid object a box of `size`, placed and turned by `cframe`, meets when moved along `direction`, or nil. `direction`'s length is how far it moves, up to 10,000. It never meets water. `Distance` is how far the box moved before touching: 0 when it starts touching or inside something. In a 2D game the box is a rectangle, turned about `Z` alone.
- `:Shapecast(part: Part, direction: Vector3, params: RaycastParams?)`: The first solid object a part's own shapes meet when moved along `direction` from where they are, or nil; never the part itself. `direction`'s length is how far they move, up to 10,000. It never meets water. `Distance` is how far they moved before touching: 0 when they start touching or inside something. A part that is a mesh, terrain or more than 8 pieces stops with an error: use `Blockcast`.
- `.GlobalWind` (Vector3, settable): The world's wind, metres a second, as Roblox's `Workspace.GlobalWind`: it carries the clouds across the sky. It starts at the world's `global_wind`, a light breeze of (2, 0, 0) unless the game sets one, and `Vector3.zero` is still air. Each part is from -100 to 100. What a script sets is saved with the game and comes back with a rollback, and `TweenService` can tween it; only rules hear that tween's `Completed`, as the wind belongs to no object. The engine uses it only for how the world looks: the clouds drift on it, and particles with `wind_affects_drag` on drift with the wind they were born in. Physics ignores it, and water's waves keep the world's own `global_wind`.
- `.Terrain` (Terrain): The world's ground, as Roblox's `workspace.Terrain`: fill, dig and read it. Before script API 26 `workspace.Terrain` found an object called Terrain, as `workspace:FindFirstChild("Terrain")` still does.
- `.CurrentCamera` (Camera): The camera of the player whose object's script is running, as a `LocalScript`'s `workspace.CurrentCamera` is its own player's; in a rule, or the script of an object no player controls, every player's camera. A script runs for the whole game, not for one player, so `player.CurrentCamera` names one player's camera from anywhere.
- `.Gravity` (number, settable): How hard things fall, as Roblox's `Workspace.Gravity`, but in metres a second squared: 9.81 is Earth's, 1.6 the Moon's, 0 space, and a negative number pulls up. It starts at the world's `gravity` setting. Each part of the gravity is from -1,000 to 1,000; setting it keeps any sideways pull. What a script sets is saved with the game and comes back with a rollback.
