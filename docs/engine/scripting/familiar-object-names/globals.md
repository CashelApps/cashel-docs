---
title: "Globals"
description: "A few familiar functions and names, such as print, warn, workspace and script, work in every script without reaching for any object first."
part: "scripting"
slug: "scripting/familiar-object-names/globals"
order: 30
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Globals

A few familiar functions and names, such as print, warn, workspace and script, work in every script without reaching for any object first. This page lists each one and what it does.

- `print(...any)`: Writes to the game's log, like `game.log`.
- `warn(...any)`: Writes to the game's log with `Warning:` in front.
- `time()`: Seconds of game time on the game's own clock, which carries on smoothly when a live edit changes the tick rate.
- `tick()`: The same as `time`.
- `spawn(fn: (...any) -> (), ...any)`: Calls the function straight away, like `task.spawn`. In a world whose scripts keep their memory the function may itself wait.
- `wait(seconds: number?)`: Pauses the running function for `seconds` (one tick when left out or 0), then gives the seconds that passed and `time()`, as `task.wait` does. Works only inside a function the game calls, in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that waits; anywhere else it stops with an error.
- `delay(seconds: number?, fn: () -> ())`: Runs `fn` as a function of its own `seconds` from now, as `task.delay` does. Works only inside a function the game calls, in a world whose scripts keep their memory (`scripts_keep_memory`), which the Studio turns on when it saves a script that waits; anywhere else it stops with an error.
- `workspace` (Workspace): The objects in play.
- `script` (Script): This script; `script.Parent` is the object it belongs to.
- `require(module: ModuleScript)`: What one of the game's own modules returns, such as `require(game.ReplicatedStorage.Deal)`. Every module runs once, while the game loads, and what it returns is frozen, so every script gets the same value and none can change it. Only the game's modules can be required: not a path, a web address or text in quotes.
- `typeof(value: any)`: A value's type by Roblox's names: `"Vector3"`, `"CFrame"`, `"Color3"`, `"EnumItem"`, `"Enum"`, `"TweenInfo"`, `"RaycastParams"`, `"RaycastResult"`, `"RBXScriptSignal"` and `"RBXScriptConnection"`, and `"Instance"` for an object, a player, a service, `script`, `game` and the like, so `typeof(x) == "Instance"` passes for them. Anything else has Luau's own name, such as `"number"`, `"string"` or `"table"`.
