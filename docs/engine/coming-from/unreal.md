---
title: "Coming from Unreal Engine"
description: "Unreal's Actors, components, Blueprints and Tick, and the Cashel names for the same ideas."
order: 2
---

A builder or an agent who knows Unreal Engine will find the same ideas in Cashel under other names. A scene holds objects, objects carry ready parts with settings, and scripts in Luau add the game's own rules where Unreal uses Blueprints or its own code.

Unreal Engine is named here only to help builders find their way. Epic Games did not make or endorse Cashel.

## Names

| Unreal Engine | Cashel |
|---|---|
| Level | A scene, saved as `scenes/<id>.json` |
| Actor | An object in a scene, with an `id` and a `name` |
| Actor components | Behaviours on the object, each with its `settings` |
| Blueprint or coded gameplay | A Luau script, `scripts/<id>.luau`, or a rule for the whole game |
| Spawn Actor from Class | `game.spawn`, which copies an object used as a template |
| Destroy Actor | `game.despawn` |
| Open Level | `game.load_scene` |
| Pawn and Character, with Character Movement | An object with a `player` seat and the `character.move` behaviour |
| Spring arm camera | The `camera.third_person` behaviour |
| Simulate Physics, Static and Movable | The `body` setting: `dynamic`, `static` or `kinematic` |
| Overlap events, and a trigger volume | `sensor: true`, with `on_touch` or `on_event` |
| Material | A game material set with `set_material`: `colour`, `metalness`, `roughness` and its maps |
| Directional, Point, Spot and Rect Light | `light`: `directional`, `point`, `spot` or `rect_area` |
| Enhanced Input actions and mappings | The `inputs` in `game.json`: named actions and their bindings |

## Events in a script

| Unreal Engine | Cashel hook |
|---|---|
| BeginPlay | `on_start` on a rule, once before the first tick |
| Event Tick | `on_tick`, every tick |
| Pre-physics and post-physics tick groups | `on_before_step` and `on_after_step` |
| OnComponentHit, OnComponentBeginOverlap, OnActorBeginOverlap | `on_touch` |
| Event dispatchers | Events: `game.emit` to raise one, `on_event` to hear it |
| Delay, and timers | `task.wait` and `task.delay`, or `game.start_timer` with `game.timer_done` and `game.timer_left` |
| A Blueprint variable | A variable outside the script's functions. Each object that carries the script has its own |

## What works differently

- **Metres, Y up.** Cashel sizes are in metres and Y points up. Unreal uses centimetres with Z up.
- **Waits and kept variables are a setting.** The Studio turns it on when it saves a script that needs it, and says which script and why. Scripts then cost more to run, so a big online game can leave it off and use timers and shared state instead.
- **What a player earned goes in shared state or a save.** Opening the game after an engine update, or adding or renaming an object, starts the scripts again with fresh variables.
- **Text files.** A game is a folder of JSON and Luau files that a builder or an agent reads and changes directly. See [Game files](https://docs.cashel.io/engine/game-files/).

## Next

- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/)
- [Unreal and Unity](https://docs.cashel.io/engine/making-games/unreal-and-unity/) matches the names of lighting, shadow, detail and camera settings.
- [Scripting](https://docs.cashel.io/engine/scripting/)
