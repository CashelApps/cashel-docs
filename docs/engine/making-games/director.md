---
title: "Director"
description: "This guide makes things happen near players now and then: wolves near a camp, a merchant on the road, a call-out a few streets away."
part: "making-games"
slug: "making-games/director"
order: 188
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Director

This guide makes things happen near players now and then: wolves near a camp, a merchant on the road, a call-out a few streets away. Read it when a big world feels empty between its missions.

Things that happen near players: a `director` stages the game's own situations as people play, so a big world never feels empty between its missions. Each situation is a small group of the game's own objects that turns up together a little way from a player, where nobody sees it appear, plays by its own behaviours, and leaves once it is over and nobody looks. Use it for what happens now and then. For enemies in rounds use `waves` and `spawner`; for what is always there, place it.

Say what may happen: one file for each situation, `situations/<id>.json` (or the `set_situation` edit), up to 64 in a game:
```json situations/wolves.json
{"cast": [{"copy": "carcass"}, {"copy": "wolf", "count": 3, "needs": "walkable", "within": 8}],
 "over": {"gone": "wolf"}, "longest": 300, "weight": 3}
```
`cast` is what appears, at most 32 copies in all: each entry copies one of the scene's objects (write those first, with `template` so the original stays out of play). The first entry's place is the situation's place, and the rest stand within `within` of it (10 unless set). `needs` takes the words find_spot does: `walkable` for anything that walks, so it is never staged where nobody can reach it, `road` for a vehicle, `off_road` to keep people out of the traffic, `floats` for a boat, `lean` for something lying on a slope. `over` ends it: `{"gone": "wolf"}` once every wolf is down or out of play, `{"mission": "caller"}` once the mission the caller offers (its `mission` behaviour) is passed, failed or closed, `{"seconds": 120}` after that long. `longest` ends it anyway. `weight` is how often it is picked against the others.

Then one object with the `director` behaviour, an empty one is fine: `every` is the usual pause in seconds, `reach_least` and `reach_most` how far from the player, `most_running` how many at once, `leaves_at` how far everyone must be for it to be left behind, and `situations` which ones it picks from (empty takes them all). Have one director for each kind of place or mood, each with its own list. Every setting changes how the game plays: ask the person how eventful the world should feel, and start calm. Players take turns, so two people far apart each get their share.

All or nothing: the whole cast finds a clear place out of every player's sight, or nothing is staged and it tries again. So a cast that never turns up is too big for its places, or asks for ground that isn't there: shorten `needs`, raise `within`, or widen the two reaches. Anything solid hides, glass too. In a flat open land with no cover, only what is behind a player is out of sight.

Telling the player is the game's own part, since the engine shows nothing. The director's object hears `situation_started` (from the player it is near, with the situation's id as its note) and `situation_over`: a script there plays the howl, the radio call or the marker. Its state has `x_1`, `y_1` and `z_1`, the place of the first one out, for a map marker. A script sets `director.off` to yes for a cutscene, a boss fight or a safe zone, and no to carry on.

On demand: `game.stage(director, situation, near)` tries once now, whatever `every` and `off` say, by the same rules. It answers `"started"` or a short sentence saying why not, so ask again a second later. On a bell that calls an ambush:
```luau
function on_tick(self, dt)
  -- once the bell is rung, a try a second until one starts
  if game.get(self, "bell.rung") and game.tick() % game.ticks(1) == 0
    and game.stage(game.find("director"), "ambush", self) == "started" then
    game.set(self, "bell.rung", false)
  end
end
```

Three uses, to fit to the game rather than copy:
- A survival camp: `wolves` as above, and `berries` (a bush, over after 240 seconds), `every` 240, `reach_least` 40, `reach_most` 90. On `situation_started` play a distant howl from the wolves' side, and let the campfire keep them off with its own rules. Set `off` while the players sleep.
- A story RPG's road: `merchant` is a cart with `needs` `road`, then the merchant and a guard within 4. It is over by its mission, the merchant's own errand, or after `longest` 900. Give the merchant a talking character, so what they sell and say is the story's own. `every` 600, and `leaves_at` further than the errand sends the player, or it is over while they are away.
- A city's call-outs: `stuck_cat` (a tree's cat and its worried owner), `flat_tyre` (a car with `needs` `road` and its driver within 3), `street_music` (a busker and four listeners, all with `needs` `walkable off_road`, over after 180 seconds). `every` 120, `reach_least` 60 so it is round a corner, `most_running` 2. A script reads the note and has the radio say which.

In a 2D game sizes are tiles. Seen from above, everything on the screen is seen: set `unseen` to no and `reach_least` past the screen's edge: its things then come and go only that far from every player. Seen from the side it is staged on the ground to the left or right.

Check it: read_game lists the situations and which of them each director picks from. To see one soon, give the director's object `state director` with `set next_at = 61`, which tries a second into the game, and playtest_game a minute or two with an `expect` of `became` on that object, component `director`, field `started`, `at_least` 1: its moment says when one was staged, and `x_1`, `y_1`, `z_1` of the same component say where. Take `next_at` out again after. Take a picture from the player's side as one starts: nothing should pop into view.
