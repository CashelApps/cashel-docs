---
title: "RunService"
description: "The tick."
part: "scripting"
slug: "scripting/familiar-object-names/runservice"
order: 40
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# RunService

The tick. Connect at the top level of the script; the function then runs every tick for the whole game.

- `.Heartbeat` (event): Every tick, with the seconds since the last. `RenderStepped` is the same.
- `.Stepped` (event): Every tick, with the game time and the seconds since the last.
- `:IsServer()`: True: a script runs for the whole game, as a server script does, not for one player. `IsClient` and `IsStudio` are false.
- `:IsRunning()`: Whether the game is running rather than loading the script.
