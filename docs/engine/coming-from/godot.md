---
title: "Coming from Godot"
description: "Godot's nodes, scenes, signals and callbacks, and the Cashel names for the same ideas."
order: 3
---

A builder or an agent who knows Godot will find a Cashel game familiar. Scenes hold a tree of objects, objects get ready parts with settings, and scripts add the rules. Cashel's scripts are in Luau or AssemblyScript rather than GDScript.

A Godot 4 project can come into Cashel in one step, with its scenes, models, pictures, sounds, tile maps and controls. Its GDScript and C# are written again as Luau. See [Games from other engines](https://docs.cashel.io/engine/making-games/games-from-other-engines/). A builder can also keep a game in Godot and [work on it in Cashel Studio](https://docs.cashel.io/studio/engines/engines-in-the-studio/).

Godot is named here only to help builders find their way. The Godot Foundation and Godot's contributors did not make or endorse Cashel.

## Names

| Godot | Cashel |
|---|---|
| A scene file (`.tscn`) | A scene, saved as `scenes/<id>.json` |
| Node, and the scene tree | An object, and its `children` |
| Node3D's position, rotation and scale | The `position`, `rotation` and `scale` settings, in metres and degrees, Y up |
| Instancing a scene | `game.spawn`, which copies an object used as a template |
| `queue_free` | `game.despawn` |
| `change_scene_to_file` | `game.load_scene` |
| A script attached to a node | A Luau script, `scripts/<id>.luau`, named by the object's `script` |
| Autoload | A rule: one script for the whole game |
| StaticBody3D, RigidBody3D, CharacterBody3D | The `body` setting: `static`, `dynamic` or `kinematic` |
| Area3D | `sensor: true`: things pass through and the touch is still heard |
| StandardMaterial3D | A game material set with `set_material`: `colour`, `metalness`, `roughness` and its maps |
| DirectionalLight3D, OmniLight3D, SpotLight3D | `light`: `directional`, `point` or `spot` |
| The Input Map | The `inputs` in `game.json`: named actions and their bindings |
| A shader's `light()` function | The same `light()`, with `LIGHT`, `ATTENUATION`, `DIFFUSE_LIGHT` and `SPECULAR_LIGHT`, in the surface shader of a `lambert`, `phong`, `toon` or `mtoon` material |

## Callbacks

| Godot | Cashel hook |
|---|---|
| `_ready` | `on_start` on a rule, once before the first tick |
| `_process`, for the game's rules | `on_tick`, every tick |
| `_process`, for looks only | `on_show`, once for each frame drawn |
| `_physics_process` | `on_before_step`, every tick, just before the physics step. It can read, push and set speeds; anything else goes in `on_tick` |
| `body_entered`, `area_entered` | `on_touch` |
| Signals | Events: `game.emit` or `game.emit_with` to raise one, `on_event` to hear it |
| `await` and timers | `task.wait` and `task.delay`, or `game.start_timer` with `game.timer_done` and `game.timer_left` |
| A variable of the script | A variable outside the script's functions. Each object that carries the script has its own |

## What works differently

- **Waits and kept variables are a setting.** The Studio turns it on when it saves a script that needs it, and says which script and why. Scripts then cost more to run, so a big online game can leave it off and use timers and shared state instead.
- **What a player earned goes in shared state or a save.** Opening the game after an engine update, or adding or renaming an object, starts the scripts again with fresh variables.
- **2D counts in tiles, with Y up.** Godot counts 2D places in pixels with Y down.

## Next

- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/)
- [Scripting](https://docs.cashel.io/engine/scripting/)
