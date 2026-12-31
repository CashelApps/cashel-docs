---
title: "Coming from Unity"
description: "Unity's GameObjects, components, prefabs and MonoBehaviour messages, and the Cashel names for the same ideas."
order: 1
---

A builder or an agent who knows Unity already knows how a Cashel game is put together. A scene holds objects, objects carry ready parts with settings, and scripts add the game's own rules. Cashel's scripts are Luau rather than C#, and a game is plain text files rather than serialized assets.

Unity is named here only to help builders find their way. Unity Technologies did not make or endorse Cashel.

## Names

| Unity | Cashel |
|---|---|
| Scene | A scene, saved as `scenes/<id>.json` |
| GameObject | An object in a scene, with an `id` and a `name` |
| Transform: position, rotation, scale | The `position`, `rotation` and `scale` settings, in metres and degrees, Y up |
| A GameObject's children | An object's `children` |
| Component | A behaviour on the object, such as `character.move`, with its `settings` |
| MonoBehaviour | A Luau script, `scripts/<id>.luau`, named by the object's `script` |
| Prefab, and instantiating it | An object used as a template, copied in play with `game.spawn` |
| `Destroy` | `game.despawn` |
| `SceneManager.LoadScene` | `game.load_scene` |
| Rigidbody, and Is Kinematic | The `body` setting: `dynamic`, `kinematic` or `static` |
| Collider with Is Trigger | `sensor: true`: things pass through and the touch is still heard |
| Material, the Standard or Lit shader | A game material set with `set_material`: `colour`, `metalness`, `roughness` and its maps |
| Light: Directional, Point, Spot, Area | `light`: `directional`, `point`, `spot`, `rect_area` or `hemisphere` |
| Input System actions | The `inputs` in `game.json`: named actions and their bindings |
| Unity's Editor and the Inspector | Cashel Studio, where the builder and the agent see and change the game |

## Script messages

| Unity | Cashel hook |
|---|---|
| `Start` | `on_start` on a rule, once before the first tick |
| `Update` | `on_tick`, every tick |
| `FixedUpdate` | `on_before_step`, just before the physics step |
| `LateUpdate`, for looks only | `on_show`, once for each drawn frame |
| `OnCollisionEnter`, `OnTriggerEnter` | `on_touch` |
| Messages and UnityEvents | Events: `game.emit` to raise one, `on_event` to hear it |
| Coroutines and `WaitForSeconds` | `task.spawn` and `task.wait`, or `task.delay` to call a function later |
| A field of the script | A variable outside the script's functions. Each object that carries the script has its own |
| `Time.deltaTime` | The `dt` each tick hook is given, and `game.time()` |
| `Random.Range` | `game.random`, seeded, so it is the same on every machine |

## What works differently

- **Waits and kept variables are a setting.** The Studio turns it on when it saves a script that needs it, and says which script and why. Scripts then cost more to run, so a big online game can leave it off and use timers and shared state instead.
- **What a player earned goes in shared state or a save.** Opening the game after an engine update, or adding or renaming an object, starts the scripts again with fresh variables.
- **One file format for everything.** Scenes, objects and settings are JSON that a builder or an agent can read and change. See [Game files](https://docs.cashel.io/engine/game-files/).

## Next

- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/)
- [Unreal and Unity](https://docs.cashel.io/engine/making-games/unreal-and-unity/) matches the names of lighting, shadow, detail and camera settings.
- [Scripting](https://docs.cashel.io/engine/scripting/)
