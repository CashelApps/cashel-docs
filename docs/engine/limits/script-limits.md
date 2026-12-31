---
title: "Limits of scripts"
description: "How a script's work is counted each tick, how to see a game's own budgets after a playtest, and what scripts can't do."
order: 2
kind: "reference"
---

Each tick shares a budget of work between the game's scripts, and each call may use at most a quarter of it. The budget is counted the same way on every computer, so a game that fits on one fits on all of them.

## Reading a game's budgets

After a playtest, its `diagnostics` give the game's own budgets:

- `tick_work_budget` and `call_work_budget`, for the game played alone;
- `online_tick_work_budget` and `online_call_work_budget`, for the same game played online.

The budgets depend on the tick rate, the world's `script_share` and how the game is played. Online play gives each tick a smaller budget than playing alone.

`scripts_time` in the same diagnostics says whether the scripts fit the frame and why the busiest ones are slow.

## When a call runs out

A call that runs out of work, time or memory stops. When it was a player's action, everything it changed is put back and the player is told nothing changed. The playtest lists the stop with the script and line.

## What scripts can't do

- **Read the wall clock.** Scripts use the game's own time and seeded random numbers, so every machine plays the same game.
- **Raise events or play sounds from `on_start`.**

## Waiting and keeping variables

`task.wait` and variables that last from call to call work in a world whose `scripts_keep_memory` setting is on. The Studio turns it on when it saves a script that needs it, and says which script and why. With the setting off, each call starts with fresh variables and a script that waits is refused.

| What | Limit |
|---|---|
| Functions waiting at once | 64 for one object, 1,024 for a rule, 16,384 in a game |
| The longest wait | A year |

The setting makes every script call cost more. A big online game can leave it off and use `game.start_timer`, attributes and `game.keep`. [Variables and waits](https://docs.cashel.io/engine/making-games/luau/#variables-and-waits) has the rest.

## Keeping scripts cheap

- Prefer an event, a timer, a tween, a behaviour or one rule over many objects to a script that runs every tick on each object.
- Find objects by what they are: `game.find`, `game.find_all` and `game.objects` with a component look only at the objects that match.
- Each call has a fixed cost even when it only reads a value, so a thousand tiny hooks can cost more than one rule doing the same work.
