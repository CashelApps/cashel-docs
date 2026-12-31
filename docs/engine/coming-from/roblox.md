---
title: "Coming from Roblox"
description: "Cashel scripts are Luau and take much of the Roblox-style API: what carries over, and what works differently."
order: 4
---

Cashel scripts are written in Luau, the language Roblox uses, and much Roblox-style code runs as it is: `game:GetService`, `script.Parent`, `workspace`, `Touched:Connect`, `SetAttribute`, `TweenService`, `task.wait` and more. A builder or an agent who writes Roblox scripts can start straight away.

Roblox is named here only to help builders find their way. Roblox Corporation did not make or endorse Cashel.

## Names

| Roblox | Cashel |
|---|---|
| A place | A game: `game.json` and its scenes |
| Workspace | The scene in play, which `workspace` still reaches |
| Part | An object with a `shape` such as `box`, `sphere` or `capsule` |
| Model | An object with `children`, or a model asset |
| Script inside a part | A script file, `scripts/<id>.luau`, attached with the `use_script` edit |
| A script for the whole game | A rule |
| Anchored | `body: "static"` |
| A part players walk through that still hears `Touched` | `sensor: true` |
| Attributes | `SetAttribute` and `GetAttribute` still work, and the game's own shared state is declared in `game.json` |
| BindableEvent or RemoteEvent | Made with `Instance.new` in each script that uses it, all with the same `Name`. `Fire`, `FireServer`, `FireClient` and `FireAllClients` work, or `game.emit_with` raises an event that `on_event` hears |
| ModuleScript | A module that scripts share with `require` |
| `Instance:Clone()` with its `Parent` set to `workspace` | Works as it is, or `game.spawn`, which copies an object used as a template |
| `Destroy` | `:Destroy()` works as it is, or `game.despawn` |
| `workspace:Raycast`, `Spherecast`, `GetPartBoundsInBox` | The same calls |
| Studio | Cashel Studio |

## What works differently

- **A `BindAction` function can't wait.** Neither can a script while it loads. Start the part that waits with `task.spawn`.
- **Waits and kept variables are a setting.** The Studio turns it on when it saves a script that needs it, and says which script and why. Scripts then cost more to run, so a big online game can leave it off and use timers and shared state instead.
- **What a player earned goes in shared state or a save.** Opening the game after an engine update, or adding or renaming an object, starts the scripts again with fresh variables.
- **A player's action is all or nothing.** When a function a player's input runs stops with an error, everything it changed is put back, so buying or crafting needs no undo code. The error's words show to that player.
- **Input belongs to the object.** Declare controls in `game.json` and bind them in the controlled object's script. The callback doesn't get a `Player`.

## Next

- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/), whose script is Roblox-style.
- [Scripting](https://docs.cashel.io/engine/scripting/) for every call.
