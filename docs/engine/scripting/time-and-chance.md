---
title: "Time and chance"
description: "These calls tell a script which tick it is in, give it random numbers and write lines to the game's log."
part: "scripting"
slug: "scripting/time-and-chance"
order: 4
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Time and chance

These calls tell a script which tick it is in, give it random numbers and write lines to the game's log. A tick is one small, fixed step of the game; everything in the game moves forward one tick at a time. Use them to count time, to wait a set number of ticks, or to roll dice that come out the same on every player's machine.

## `game.tick()`

The number of the tick being run. The first tick is 0.

Returns `tick` (integer): the tick number.

Stops with an error when it is called outside a hook, while the script loads.

## `game.tick_rate()`

How many ticks the game runs a second.

Returns `rate` (integer): ticks a second.

Stops with an error when it is called outside a hook, while the script loads.

## `game.ticks(seconds)`

A time in seconds as a whole number of ticks, rounded to the nearest.

Takes:

- `seconds` (number): a time, 0 or more

Returns `ticks` (integer): the same time in ticks.

Stops with an error when it is called outside a hook, while the script loads; or the time is negative or not a finite number.

## `game.time()`

The game's own clock: seconds of play since the first tick. It is the tick divided by the tick rate until the tick rate changes while the game plays (a live edit in the Studio); from then on it carries on from where it was, a tick of the new rate at a time, rather than jumping. `time()` and `RunService.Stepped` read it.

Returns `seconds` (number): seconds of play.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 25.

## `game.ending()`

How the game's ending stands, as screens read `game.ending`: `result` is `"won"`, `"lost"`, or empty text while the game plays; `seconds` is the game time it ended at, 0 while it plays; `says` is the ending's own words; then how many of its goals have come true so far and how many it has. Nil when the game has no `ending`, or this scene can't judge it (a check names an object the scene lacks). It is the result as this batch of scripts began, so it is right after a load or a rollback, and a script can't change it. Read only. `game.ending() == "won"` asks whether the game is won; the `game_ended` event still says so once, on the tick after.

Returns `result` (text or nil): `won`, `lost`, or empty while playing; nil with no ending; `seconds` (number or nil): the game time it ended at, in seconds; 0 while playing; `says` (text or nil): the ending's own words, its `says`; `goals_met` (integer or nil): how many of its goals have come true so far; `goals` (integer or nil): how many goals it has.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 194.

## `game.set_time_scale(scale, [seconds])`

Sets how fast the game runs against real time, as Unity's `Time.timeScale` does: 0.3 plays the whole game at 0.3 of its pace, for slow motion or bullet time, and 2 at double. It is game state, so a replay, a rollback and every player online play it the same. Every tick stays the same length of game time, so physics, timers, tweens, particles, animation and `game.time` give the same results tick for tick and the game plays fewer or more of them a second; sound plays slower and lower with it, but for music and any sound group set `mixer_follows_time = false`. Input and the camera's look keep real time. Give `seconds` to have the scale last that many real seconds and then go back to the one before. A scale of 0 is a hit-pause: the next tick waits `seconds` real seconds, and the scale stays as it was. It starts from the next tick, and `game.time_scale` reads it back at once. Online it is refused, and reported once while the script carries on, unless the world sets `time_scale_online = true`. `game.set_slow_motion` is a game played alone's own pace, outside the game's state; the two multiply.

Takes:

- `scale` (number): 0 for a hit-pause, or from 0.05 to 4, where 1 is normal speed
- `seconds` (number, optional): real seconds, above 0 to 60: how long a hit-pause holds, or how long the scale lasts before it goes back; leave it out for a scale that stays

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the scale is 0 for a hold, or from 0.05 to 4; or the seconds go from above 0 to 60; or a scale of 0 holds the game, so it needs its seconds; or this tick already made as many changes as it may.

Added in script API 171.

## `game.time_scale()`

The game's own time scale: 1 unless a script set another with `game.set_time_scale`, a call earlier in this tick included. A hit-pause leaves it as it was, and online it stays 1 unless the world sets `time_scale_online = true`.

Returns `scale` (number): the fraction of normal speed.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 171.

## `game.keep_moments(count, seconds)`

Keeps moments of the whole world to rewind to: from the end of this tick, one every `seconds` of game time, the newest `count` of them. A moment is the whole world as a world save holds it (every object, body, broken piece, script value and the clock), so `game.rewind` brings it all back, a collapsed building standing again. A moment takes more room in a world with more objects and bodies. The game keeps at most 256 MiB of moments, dropping the oldest past that, so a big world keeps fewer than `count`. Broken pieces kept beside the moments share that room, the oldest going first; a rewind to a moment whose pieces went leaves those broken since where they lie. Keeping a moment costs a save's time on its tick, and a rewind a whole-world load's. A count of 0 stops keeping them and forgets those kept; asking again for the same changes nothing, a new wait starts afresh and a smaller count drops the oldest. The settings are saved with the world, the moments themselves are not. A game played alone only: online it is refused, and reported once while the script carries on.

Takes:

- `count` (integer): how many to keep, 0 to 64: 0 stops keeping them
- `seconds` (number): the game time from one to the next, above 0 to 60 seconds

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the count is a whole number from 0 to 64; or the seconds go from above 0 to 60; or this tick already made as many changes as it may.

Added in script API 178.

## `game.moments()`

How many moments of the world the game keeps, and the one shown, counted from the newest (1 the newest), or 0 while the game plays: both as this tick began, as a rewind or a play on asked in it happens as it ends. A slider over the moments reads these.

Returns `kept` (integer): how many are kept, 0 to 64; `shown` (integer): the moment shown, 1 the newest, or 0 while the game plays.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 178.

## `game.rewind(moment)`

Shows moment `moment`, counted from the newest (1 the newest), as this tick ends: the whole world goes back to it, as a world load would, and is held still. While a moment is shown the clock stands still and each tick runs only the scripts (their `on_tick` and the events they hear, clicks included) at normal speed, so they can read the controls, rewind further or call `game.play_on`; what they change stays. Rewinding again shows another, older or newer. A moment the game doesn't keep changes nothing. The save area and whether the game is online stay as they are, as on a world load. It is game state: a replay rewinds the same.

Takes:

- `moment` (integer): 1 to 64, counted from the newest: 1 is the newest

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the moment is a whole number from 1 to 64; or this tick already made as many changes as it may.

Added in script API 178.

## `game.play_on()`

Plays on from the moment shown, as this tick ends: the moments kept after it go, the world runs again from it, and the next moment is kept a whole wait later. Nothing while none is shown.

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or this tick already made as many changes as it may.

Added in script API 178.

## `game.random([low], [high])`

A random number from the game's seeded source: the same on every player's machine. With no arguments, a number from 0 up to but not including 1; with `high`, a whole number from 1 to `high`; with `low` and `high`, a whole number from `low` to `high`.

Takes:

- `low` (integer, optional): the lowest whole number, or the highest if alone
- `high` (integer, optional): the highest whole number

Returns `number` (number): the random number.

Stops with an error when it is called outside a hook, while the script loads; or the bounds are not whole numbers with low at most high.

## `game.log([...])`

Writes a line to the script log. Values are joined by spaces; tables and functions show as their type. A line is cut at 256 characters, and a tick keeps a bounded number of lines.

Takes:

- `...` (any, optional): the values to write

Returns nothing.
