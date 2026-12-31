---
title: "Waves (waves)"
description: "Counts waves for the spawners that feed it: so many copies, a rest, then more, like the hordes of a zombie game."
part: "game-files"
slug: "game-files/behaviours/waves"
order: 491
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Waves (waves)

Counts waves for the spawners that feed it: so many copies, a rest, then more, like the hordes of a zombie game. A spawner on the same object feeds it; other spawners name it with `wave_of`. The object hears `wave_started` and `wave_cleared`, each with the wave's number as its note.

Other name: `wave_manager`.

Other name: `wave_spawner`.

Other name: `enemy_waves`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `grows` | More each wave | whole number, 0 to 10000 | `0` |  | How many more copies each wave has than the one before. |
| `next` | Next wave | one of `when_cleared`, `after_rest`, `when_told` | `"when_cleared"` |  | When the next wave starts: when_cleared (the rest starts once every copy of this wave is dead or gone), after_rest (the rest starts once the wave's last copy is made, cleared or not) or when_told (when the state `waves.go` is set to yes, by a script or a screen's button; `rest` and `starts_after` are not used). |
| `rest` | Rest | number, 0 to 3600 | `5.0` |  | The pause before the next wave, in seconds. |
| `size` | Copies in the first wave | whole number, 1 to 10000 | `5` |  | How many copies the first wave has. |
| `starts_after` | First wave after | number, 0 to 3600 | `0.0` |  | The wait before the first wave, in seconds. |
| `waves` | Waves | whole number, 0 to 100000 | `0` |  | How many waves there are. 0 never stops. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `waves.wave` | keeps it; the object must carry it | its own object | The wave under way, from 1. 0 before the first. |
| `waves.to_come` | keeps it; the object must carry it | its own object | Copies of this wave not yet made. |
| `waves.alive` | keeps it; the object must carry it | its own object | Copies of its waves in play and not out. For showing; nothing reads it back. |
| `waves.cleared` | keeps it; the object must carry it | its own object | Waves cleared so far. It only rises. |
| `waves.waited` | keeps it; the object must carry it | its own object | Ticks waited so far in the present pause. |
| `waves.seconds` | keeps it; the object must carry it | its own object | Whole seconds until the next wave, rounded up, for showing; 0 when no pause is counting. |
| `waves.go` | keeps it; the object must carry it | its own object | Under `when_told`: yes starts the next wave. |
| `waves.done` | keeps it; the object must carry it | its own object | Every wave is cleared (never yes when `waves` is 0). |
