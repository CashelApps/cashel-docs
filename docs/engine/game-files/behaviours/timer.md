---
title: "Timer (timer)"
description: "Counts down, then stops, starts again, leaves play or costs every player a life."
part: "game-files"
slug: "game-files/behaviours/timer"
order: 485
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Timer (timer)

Counts down, then stops, starts again, leaves play or costs every player a life. A screen text shows the seconds left, such as {clock.timer.seconds}.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `seconds` | Seconds | number, 0.1 to 3600 | `60.0` | yes | How long it runs, in seconds. |
| `when_done` | When time is up | one of `stop`, `repeat`, `remove`, `players_lose_a_life` | `"stop"` |  | It stops, starts again, leaves play, or empties every player's health (costing a life if they have lives) and starts again. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `timer.ticks` | keeps it; the object must carry it | its own object | Counts the time it has run. |
| `timer.seconds` | keeps it; the object must carry it | its own object | The whole seconds left, for showing. |
| `health.points` | changes it when carried | the objects it acts on | Empties every player's health when time is up, if it costs a life. |
