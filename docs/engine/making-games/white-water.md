---
title: "White water"
description: "This guide makes spray, mist and foam: waves that curl and burst on rocks, surf on a beach, a waterfall's mist."
part: "making-games"
slug: "making-games/white-water"
order: 172
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# White water

This guide makes spray, mist and foam: waves that curl and burst on rocks, surf on a beach, a waterfall's mist. Read it when water should break, splash or fall, in any style, or to invent a liquid of your own.

White water: two settings on a water object, or on a terrain for its sculpted water, turn it on. `water_spray` (0 none, 1 real surf, 2 a storm) is how much it throws up and `water_foam_life` (seconds, 4 for a beach, 10 for a storm coast) how long its foam lasts. Both are 0 unless set, and no `sea_state` turns them on. The engine then finds where the water breaks, hits, falls or is torn by the wind, and throws spray from there at the wave's own speed and direction, which the wind then carries. What falls back lands: it spreads on the water as foam, or splashes up again. It is drawing only: the game plays the same with it or without, and a boat floats on the water under a curling lip, not on the lip.

What makes it: Shore waves break by the slope of the ground under them and their period. The `breaking waves` guide's `shore_wave_style` changes how they break and how the water washes back. On a gentle beach they spill, white water tumbling down the face; on a steeper one, or with a longer `shore_wave_period`, they plunge, and the lip curls over and throws up a second burst where it lands; on the steepest they surge up the bank with little white. So shape the beach for the wave you want. Waves burst where they meet rocks, cliffs, sea walls, piers and boats, higher the faster the water hits, and it runs back down. A wave hits hardest where it breaks, in water 1 to 2 times as deep as it is high: stand the rocks there. In deeper water it is a smooth swell that only slops up them, and where the water is a hand deep it has shrunk to nothing. The world's `global_wind` over 8 metres a second tears spray off open crests, and over 14 draws the foam out in long streaks. A `river` turned 45° or more from level, and a terrain's rivers where they drop, fall: the higher the fall, the more it breaks up on its way down, so set both settings on the fall and on the pool under it.

Each kind its own: `white_water_kinds`, on the world for all its water or on one water, turns a kind off or changes it. It is a list of entries parted by semicolons, each a kind, a colon and fields parted by commas. Kinds: `lip` (drops off a breaking wave, and the lip that curls over), `landing` (what that lip throws up where it comes down), `impact` (bursts off rocks, walls, piers and hulls), `crest` (the whitecaps a wind makes out at sea, their spray and their foam), `fall` (falls and rapids), `foam` (the white left lying on the water), `mist` (the thin veil that drifts off all of them) and `all`. Fields: `off`, `on`, `amount` (times as much, 0 to 10), `size`, `height`, `life`, `speed`, `drift` (how far the wind takes it), `colour #rrggbb`, `opacity`, `from_wind`, `from_wave` and `from_steepness` (the wind, wave height and steepness it starts at), `emitter` with the id or name of a particle recipe of the game's own, made first with set_particle_emitter, `curl` on `lip` (0 none, 1 as the beach has it, 2 the most) and `streaks` on `foam` (the wind that draws it out, 0 never). Twice the spray off rocks and no mist: `impact: amount 2; mist: off`. A water's own list is laid over the world's. A wrong entry is said in the edit's problems and left out.

Five to start from: change the numbers for the place, and shape the ground first.
A calm bay: `sea_state` 2, `shore_waves` 0.3, `shore_wave_period` 5, `water_spray` 0.4, `water_foam_life` 3 and `crest: off; mist: amount 0.4; foam: size 0.7`.
A storm coast: `global_wind` 20 metres a second towards the land, `sea_state` 6, `shore_waves` 3, `shore_wave_period` 10, `water_spray` 1.5, `water_foam_life` 10 and `impact: amount 1.5, height 1.3; mist: drift 1.5`, with dark cliffs and rocks standing in 3 to 4 metres of water.
A cartoon beach: `water_look` `toon`, `shore_waves` 0.9, `shore_wave_period` 7, `water_spray` 0.8, `water_foam_life` 5 and `all: size 1.4; lip: curl 1.6; mist: off; foam: streaks 0`.
A pixel river with a fall: `water_look` `pixel` on the river, the fall and the pool, `water_spray` 0.8, `water_foam_life` 3 and `fall: height 0.7; mist: amount 0.5`.
An invented liquid, here a sea of lava: `water_colour` #d8420c, `water_transparency` 0, `shore_waves` 0.6, `shore_wave_period` 12, `water_spray` 0.7, `water_foam_life` 20 and `foam: colour #2a1410, size 3, streaks 0; lip: curl 0, colour #ffb347, speed 0.6; impact: emitter LavaClots; mist: colour #4a3a38, opacity 0.5`, where LavaClots is a recipe of slow glowing lumps. Slime, honey, liquid metal and acid go the same way: ask what its spray is made of, what is left lying on it and for how long, then set those kinds.

Its own surface: a `water_shader` reads `cashel_waterFoam`, how much foam lies at the pixel, 0 to 1, and `cashel_waterFoamAge`, how old it is, 0 just made to 1 as the last of it goes, and sets `cashel_foam` for how much the engine draws over it. Lava whose new foam glows and cools to a dark crust, set as `water_shader` `lava_crust`:
```glsl shaders/lava_crust.glsl
void main() {
float crust = cashel_waterFoam * cashel_waterFoamAge;
csm_DiffuseColor.rgb = mix(csm_DiffuseColor.rgb, vec3(0.03, 0.02, 0.02), crust);
csm_Emissive = vec3(3.0, 0.6, 0.05) * cashel_waterFoam * (1.0 - cashel_waterFoamAge);
cashel_foam = 0.0;
}
```

From a script: `game.set_water(water, r, g, b, clear, size, speed, nil, nil, 1.5, 8)`, its first six numbers from `game.water(water)`, changes a water's spray and foam life, the last two, and `game.set_sea_state(water, "storm", 60, 1.5, 10)` brings them with a new state. `game.set_white_water(water, "mist: off")` changes its kinds in play and `""` gives its settings' own back; `game.white_water(water)` reads all three. `game.put_white_water("spray", x, y, z, 2, 6)` throws a burst 2 metres wide and 6 high from a place on the water, for a whale's breath or a falling boulder; `mist` and `foam` work the same way and a last number keeps it going for that many seconds. It shows only on water whose spray or foam is on. `game.next_breaking_wave(water, x, z)` gives the seconds until the next wave breaks along the line through that place, where, how high and how (`spill`, `plunge` or `surge`), for a surfer's timing or a boat's run through the surf. Time a wave that sweeps a player off a pier by it too, not by a clock of the script's own, so what happens is what is seen. It answers the same on every machine.

Check it: look a few seconds into play, as the game's first moment holds little. If a kind doesn't show, take_game_screenshot with `white_water` on draws each kind in its own colour where it starts and says which setting stops each of the others. White water far off may not show, and WebGL2 browsers draw none of it. To see what it costs, give measure_game_frames `measure_only_edits` that set `water_spray` or `white_water_kinds`, with `with_and_without` on; `mist: off` saves the most for the least lost, then `lip: curl 0`.
