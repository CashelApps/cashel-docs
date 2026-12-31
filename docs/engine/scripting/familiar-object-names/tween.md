---
title: "Tween"
description: "What TweenService:Create returns."
part: "scripting"
slug: "scripting/familiar-object-names/tween"
order: 79
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Tween

What `TweenService:Create` returns. The engine keeps a playing tween, so it goes on after the call that played it, survives a rollback, and a newer tween of the same thing replaces it.

- `:Play()`: Starts it, or carries on a paused one.
- `:Pause()`: Stops it where it is, to carry on later.
- `:Cancel()`: Stops it where it is. `Completed` doesn't fire.
- `.PlaybackState` (any): Stops with an error: the engine keeps a playing tween's state, not the script. Connect `Completed` to hear when it ends.
- `.Instance` (Part): The object it changes.
- `.TweenInfo` (TweenInfo): How it plays.
- `.Completed` (event): When it reaches its end, with `Enum.PlaybackState.Completed`. Connect while the script loads, to a tween made then. It fires in rules, and in the script of the object the tween changes.
