---
title: "The world"
description: "These calls read and change the world as a whole: its wind, its light, its water and how a big world loads its detail."
part: "scripting"
slug: "scripting/the-world"
order: 14
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The world

These calls read and change the world as a whole: its wind, its light, its water and how a big world loads its detail. One call grows anything that branches, such as a lightning bolt, a crack, roots or a tree's limbs. Use them for weather that changes, rising floods, or getting a far place ready before a player arrives there.

## `game.wind()`

The world's wind, metres a second along each axis: the world's `global_wind` until a script or a tween changes it. `workspace.GlobalWind` reads it.

Returns `x` (number): the wind along x; `y` (number): the wind up; `z` (number): the wind along z.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 17.

## `game.set_wind(x, y, z)`

Sets the world's wind, metres a second along each axis; (0, 0, 0) is still air. It is saved with the game and comes back with a rollback. The engine uses it only for how the world looks: the clouds drift on it, and particles with `wind_affects_drag` on drift with the wind they were born in. Physics ignores it, and water's waves keep the world's own `global_wind`. A tween of the wind that is still playing sets it again when tweens step, after each tick's hooks, so a wind set in `on_tick` while one plays lasts only until then. `workspace.GlobalWind = ...` does the same.

Takes:

- `x` (number): the wind along x, from -100 to 100
- `y` (number): the wind up, from -100 to 100
- `z` (number): the wind along z, from -100 to 100

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a part is not a number from -100 to 100.

Added in script API 17.

## `game.wind_at(x, y, z)`

The wind the physics feels at a place, metres a second along each axis. It is the same wind that pushes loose bodies and gliders: the steady wind (`wind` and `set_wind`, which a world with `wind_physics` blows its loose bodies with too), its gusts and eddies, and each local wind source near the place, thermals' lift among them. It is the wind as it blows at the start of this batch of scripts, at this tick: a set or tween of the wind, or a source moved, this tick blows from the physics step after. In a world without `wind_physics` the physics feels no wind, so it answers still air, 0, 0, 0. Read only. Use it to steer a glider into a thermal, lean a flag, or tell a player the wind's strength where they stand.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer

Returns `x` (number): the wind along x; `y` (number): the wind up; `z` (number): the wind along z.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or a number is too large.

Added in script API 197.

## `game.lighting(setting)`

One of the world's lighting settings, as Roblox's `Lighting` has it: `clock_time`, the hour from 0 to just under 24; `fog_start` and `fog_end`, metres from the camera; `fog_density`, smooth fog from 0 (none) to 1, which wins over `fog_start` and `fog_end` when above 0; `fog_colour` and `cloud_colour` as red, green and blue from 0 to 1; and `rain`, `snow`, `ground_wetness`, `cloud_cover` and `cloud_density`, each from 0 to 1. The screen effects are settings too: `exposure_compensation`, stops from -3 to 3; each effect's switch, 1 or 0 (`bloom_enabled`, `colour_correction_enabled`, `depth_of_field_enabled`); and their numbers as Roblox's `BloomEffect`, `ColorCorrectionEffect` and `DepthOfFieldEffect` have them, `colour_tint` a colour. Each is the world's own setting until a script or a tween changes it; `clock_time` moves on as the game plays by the `day_length`. Since API 74 every sky setting is one too, by the world's own key: `day_length`, the painted sky (`sky_top`, `sky_horizon`, `sky_nits`), the real sky's air (`turbidity`, `rayleigh`, `haze_colour` and the rest), the sun's place and drawn size (`sun_elevation`, `sun_azimuth`, `sun_angular_size`), the moon, stars and Milky Way (`moon_phase`, `moon_colour`, `star_count`, `milky_way` and the rest), the clouds' kinds and the cirrus (`cloud_elevation`, `cloud_sheets`, `cloud_towers`, `cirrus_coverage`, `cirrus_speed`), the sky's look (`sky_bands`, `sky_saturation`, `sky_ramp_low` and the rest), `fog_height`, `fog_height_density`, `environment_intensity`, `geographic_latitude`, and a Sky's and an Atmosphere's (`celestial_bodies_shown`, `atmosphere_density` and the rest). `Lighting.ClockTime`, the effects' members and the others read it. From API 211 the rest of the screen's own look is here too: `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `lut_intensity` and `ambient_occlusion_intensity` as amounts; `white_balance` in kelvin; `ambient_occlusion_radius` in metres; `lift`, `gamma` and `gain` as one number each for red, green and blue; `ambient_occlusion` and `antialias`, 1 or 0; and `tone_mapping`, the colour curve's place in this list, from 0: `none`, `linear`, `reinhard`, `cineon`, `aces_filmic`, `agx`, `neutral`, `custom` (`Lighting.ToneMapping` reads its name). `game.camera_lighting` reads one player's.

Takes:

- `setting` (text): `clock_time`, `fog_start`, `fog_end`, `fog_density`, `fog_colour`, `rain`, `snow`, `ground_wetness`, `cloud_cover`, `cloud_density`, `cloud_colour`, or a screen effect's: `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius` or `near_intensity`, or since API 74 a sky setting named above; from API 211 `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`

Returns `value` (number): its number, or a colour's red; `green` (number or nil): a colour's green; `blue` (number or nil): a colour's blue.

Stops with an error when it is called outside a hook, while the script loads; or the setting is not one listed.

Added in script API 50.

## `game.set_lighting(setting, value, [green], [blue])`

Sets one of the world's lighting settings for the rest of play: it is saved with the game, comes back with a rollback, and is carried to every player. An hour wraps round, so 25 is 1 in the morning; a switch is on from a half up; every other number is kept within its range (`fog_start` and `fog_end` from 0 to 1,000,000 metres, `fog_end` at least 0.01, `exposure_compensation` from -3 to 3, `bloom_intensity` to 10, `bloom_size` to 56, `bloom_threshold` to 4, the colour correction's brightness, contrast and saturation from -1 to 1, `focus_distance` to 200 metres, `in_focus_radius` to 50, the rest from 0 to 1, and each sky setting within the range its world key takes). With a `day_length` the clock moves on from the hour set, and a new `day_length` carries the clock and the moons' months on from where they are. It changes how the world looks, the hour creatures keep and, for `ground_wetness`, how cars' tyres grip: a value set here wins over the `wetness` field of a `ground` state the game keeps. A tween of the setting that is still playing sets it again when tweens step. `Lighting.ClockTime = ...` and the others do the same. From API 211 `tone_mapping` takes a curve's name, such as `"agx"`, or its place in the list; `white_balance` goes from 1,700 to 15,000 kelvin, `lift` from -1 to 1, `gamma` from 0.1 to 10, `gain` to 4, `ambient_occlusion_intensity` to 2, `ambient_occlusion_radius` from 0.05 to 5 metres and the rest of the screen's own from 0 to 1. The `custom` curve draws the shader the world's `tone_mapping_shader` names. Any of them may change every tick, and none makes the game stop to load. `game.set_camera_lighting` changes one player's view alone.

Takes:

- `setting` (text): `clock_time`, `fog_start`, `fog_end`, `fog_density`, `fog_colour`, `rain`, `snow`, `ground_wetness`, `cloud_cover`, `cloud_density`, `cloud_colour`, or a screen effect's: `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius` or `near_intensity`; from API 211 `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`
- `value` (number): the setting's number, or a colour's red from 0 to 1; from API 211 a colour curve's name, for `tone_mapping`, or a grade's red
- `green` (number, optional): a colour's green, from 0 to 1
- `blue` (number, optional): a colour's blue, from 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the setting is not one listed; or a part is not a finite number.

Added in script API 50.

## `game.water(object)`

A body of water's look and waves: its colour as red, green and blue from 0 to 1, how clear it is from 0 to 1, its waves' size (their significant height, metres) and their speed (waves a minute). Nothing for an object that is not water. A part's `WaterColor`, `WaterTransparency`, `WaterWaveSize` and `WaterWaveSpeed` read it. Since script API 196 it gives its foam too: how much is drawn and how deep the shore foams, nil while that follows the waves.

Takes:

- `object` (object): the water's object

Returns `red` (number or nil): its colour's red; `green` (number or nil): its colour's green; `blue` (number or nil): its colour's blue; `transparency` (number or nil): how clear it is: 0 murky, 1 clear; `wave_size` (number or nil): its waves' height, metres; `wave_speed` (number or nil): its waves a minute; `foam` (number or nil): how much of its foam is drawn: 0 none, 1 all; `foam_depth` (number or nil): how deep the water is where its shore stops foaming, metres; nil while it follows the waves.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 18.

This form since script API 196.

## `game.set_water(object, red, green, blue, transparency, wave_size, wave_speed, [foam], [foam_depth], [spray], [foam_life])`

Changes a body of water's look and waves for the rest of play: it is saved with the game and comes back with a rollback. Its colour and clearness change at once. New waves take over from the old over 10 seconds, so nothing floating is thrown, and a change made while waves are changing waits for them to finish; `water` gives back the newest at once. In the start-up step they change at once. A part's `WaterColor`, `WaterTransparency`, `WaterWaveSize` and `WaterWaveSpeed` set it, and `Position` moves the water's level. Since script API 196 it takes the water's foam too, at once: how much is drawn, so a storm can whiten the sea and a calm clear it, and how deep the water is where the shore stops foaming; each left out keeps what the water has. Since script API 256 it takes, last, how much spray the water throws and how long its foam lasts, both at once; each left out keeps what the water has.

Takes:

- `object` (object): the water's object
- `red` (number): its colour's red, from 0 to 1
- `green` (number): its colour's green, from 0 to 1
- `blue` (number): its colour's blue, from 0 to 1
- `transparency` (number): how clear it is, from 0 (murky) to 1 (clear)
- `wave_size` (number): its waves' height, from 0 to 20 metres
- `wave_speed` (number): its waves a minute, from 0 to 120
- `foam` (number, optional): how much of its foam is drawn, from 0 (none) to 1 (all); left out, it keeps its foam
- `foam_depth` (number, optional): how deep the water is where its shore stops foaming, from 0 to 20 metres; below 0 it follows the waves again; left out, it keeps it
- `spray` (number, optional): how much spray and mist it throws, from 0 (none) to 2, as `water_spray` is; left out, it keeps what it has
- `foam_life` (number, optional): how long its foam lasts, from 0 (none is left behind) to 60 seconds, as `water_foam_life` is; left out, it keeps it

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not water; or a part is not a number in its range.

Added in script API 18.

This form since script API 256.

## `game.water_at(x, y, z)`

The water at a place, or nil: the height of its surface there, as the waves have it at the start of this tick's scripts, its current along x and z in metres a second, and its object. Of the waters whose surface reaches over the place, and whose floor, for a box of water, isn't above it, the one whose surface is highest there. A place above the surface finds the water below it, so `y` below the height means under water. In a 2D game `x` and `y` are the place in tiles and `z` is ignored; it answers only for a place in the water, with the current along x and up along y (`flow_z`) in tiles a second, round its bends where the water has a `flow_path`. It counts as a ray towards the 1,024 a batch of scripts may cast.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer; 0 in 2D

Returns `height` (number or nil): the surface's height there; `flow_x` (number or nil): the current along x; `flow_z` (number or nil): the current along z, or up along y in 2D; `object` (object or nil): the water's object.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the scripts cast more than 1,024 rays in one batch of scripts.

Added in script API 18.

## `game.grow_branches(settings)`

Grows anything that branches: a lightning bolt, a crack across a wall or the ground, roots, coral, a river network or a tree's limbs, from the same settings as a three.js model's `growBranches` (the `plants` guide names them, in snake_case or camelCase), and answers the shape's skeleton in the game's axes: each joint's point, the joint before it, how thick it is there, the tips and a fingerprint, the same as `growBranches` gives for the same settings on every machine. Draw it with parts, beams or sparks. A Luau script hands a table, which may hold Vector3s; other languages hand the same as JSON text. It grows at most 2,000 joints from at most 16,384 bytes of settings. It costs 5 µs of work, 50 ns for each byte of the settings, 8 ns for each step of its growth (a lightning bolt of 160 joints about 150 µs) and 40 ns for each joint and tip it answers; past the call's work it stops the script as any call over its budget does. A game's default call has work for about 1,200 joints of plain branches; a game that grows more at once gives its calls more work. A crown is the dearest part: its work may take at most 140,000 steps on every call, so a crack of 40 points across a 3 m wall fits a game's default call and a bigger crown is refused in words that say what to change. Its refusals count levels from 0: `levels[0]` is the stems.

Takes:

- `settings` (settings): the grower's settings: a table of them, or the same as JSON text

Returns `points` (points): each joint's point in metres, each after the joint before it; `parents` (numbers): each joint's joint before it, from 1; 0 for a stem's foot; `radii` (numbers): how thick each joint is: its radius in metres; `tips` (numbers): the joints at the branches' ends, from 1; `fingerprint` (text): the shape's fingerprint, 16 hex digits: `growBranches`'s for the same settings.

Stops with an error when it is called outside a hook, while the script loads; or the settings are not a table or text, or the table holds a function, a userdata, a table with a metatable, a name that is not text or a list with gaps; or the settings are longer than 16,384 bytes, are not JSON or not UTF-8, or hold more than 4,096 values or nest more than 8 deep; or a setting is unknown, given twice or out of its range: the grower names it; or a crown would take more than 140,000 steps of work; or the shape grows past 2,000 joints.

Added in script API 83.

## `game.set_streaming(name, [value])`

Changes how a big 3D world streams its models' close-up detail while the game plays, by any of the world's own streaming settings, named as the world object writes them: `streaming`, its starting point (`engine`, `racing`, `open_world`, `flying`, `top_down`, `arena` or `rooms`), and each `streaming_*` value, such as `streaming_near_cells`, `streaming_lookahead_seconds`, `streaming_order` (`view`, `ahead` or `around`) or `streaming_keep_all`. A number is brought within the setting's range and a count loses its fraction, as the world's own are, and it never uses more than the player's device allows. Setting `streaming` starts afresh from that starting point: the world's own `streaming_*` values no longer count, only those scripts set. nil gives a setting back to the world's own. Switch to `racing` when the player gets into a car and back with nil when they get out, or tighten detail in a cut scene. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player, also in a big world whose copies run no scripts.

Takes:

- `name` (text): the setting's name, as the world object writes it
- `value` (value, optional): a number, true or false, or a word, as the setting takes; nil gives it back to the world's own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the name is not one of the world's streaming settings (`streaming_warm_at` and `streaming_warm_metres` are `warm_place`'s); or the value is not the kind the setting takes, not finite, or not one of its words; or this tick already made as many changes as it may.

Added in script API 84.

## `game.set_stream_priority(object, [priority])`

Sets how much a 3D object's model, and everything it holds, matters to streaming while the game plays, as its `stream_priority` does: `always` (detailed wherever it is, memory allowing), `high` (before the normal models when there isn't room for all), `normal`, `low` (after them) or `far` (never detailed); nil gives it back to the game document's. Raise a car's priority while the player drives it. What it holds takes it unless it has its own. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `object` (object): the 3D object
- `priority` (text, optional): `always`, `high`, `normal`, `low` or `far`; nil gives it back

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the priority is not one of the five or nil; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 84.

## `game.region()`

The name of the region in play, as this tick began: "" for the scene's own home region, the region object's name, or the name a script made one with. nil in a game without regions. One region of a game plays at a time, the one its players are in; the others stand still until players come back.

Returns `name` (text or nil): the region in play's name, or nil in a game without regions.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 198.

## `game.region_of(object)`

Which region an object is in, and where, counted from that region's middle, as this tick began: an object in play is in the region in play (one in play in every region reads as that one too), and one standing still in another region is found by its number here although no other function finds it, so a game knows the rover it left on the Moon is still there. nil in a game without regions.

Takes:

- `object` (object): the object, in play or standing still in another region

Returns `name` (text or nil): its region's name, "" for the home region; `x` (number or nil): across, metres from its region's middle; `y` (number or nil): up, metres; `z` (number or nil): along, metres.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 198.

## `game.region_middle(region)`

Where a region's middle lies in the game's whole space, in metres, up to ten billion kilometres each way and kept to about a millimetre: what a star map or a ship's route reads. nil for a name no region has.

Takes:

- `region` (text): the region's name, "" for the home region

Returns `x` (number or nil): across, metres; `y` (number or nil): up, metres; `z` (number or nil): along, metres.

Stops with an error when it is called outside a hook, while the script loads; or the game has no regions: no object of its scene has `region` on.

Added in script API 198.

## `game.region_turn(region)`

How a region is turned in the game's whole space, in degrees about x, y and z, turned about y, then x, then z, as a region object's `region_turn` says: with `region_middle` and `region_reach`, every part the engine's own crossing by reach goes by, so a game can make its own rule for when to cross. nil for a name no region has.

Takes:

- `region` (text): the region's name, "" for the home region

Returns `x` (number or nil): degrees about x; `y` (number or nil): degrees about y; `z` (number or nil): degrees about z.

Stops with an error when it is called outside a hook, while the script loads; or the game has no regions: no object of its scene has `region` on.

Added in script API 198.

## `game.region_reach(region)`

How far a region reaches from its middle each way along its own x, y and z, in metres: the box players all go into to cross into it by themselves, and leave to cross out of it. nil for a region only `cross` goes into, the home region among them, and for a name no region has.

Takes:

- `region` (text): the region's name, "" for the home region

Returns `x` (number or nil): across, metres each way; `y` (number or nil): up, metres each way; `z` (number or nil): along, metres each way.

Stops with an error when it is called outside a hook, while the script loads; or the game has no regions: no object of its scene has `region` on.

Added in script API 198.

## `game.cross(region, [object], [x], [y], [z])`

Carries a group into another region as the tick ends: the object named and everything that must stay with it (a vehicle's parts and wheels, its riders, what they hold, carry and tow, and the cameras on them), or every player when the object is nil or left out (`game.cross("Moon base")`), with every player in either case. Without a place the group keeps where it is in the whole space, counted again from the new region's middle (a ship coming down onto the Moon); with one, the object arrives there, counted from the new region's middle, and the rest round it as they were (a door or a fast travel). The region left stands still as it was and the new one's ground, gravity and sky take over on the same tick, on every machine and in every replay. A crossing that would leave a player behind, or into a region that isn't, is refused: `crossing_refused` says why next tick. One crossing a tick: the first asked is made. A region made this tick with `make_region` can be crossed into at once.

Takes:

- `region` (text): the region's name, "" for the home region
- `object` (object, optional): the group's anchor, or nil for every player
- `x` (number, optional): where the object arrives, across, metres from the region's middle
- `y` (number, optional): up, metres
- `z` (number, optional): along, metres

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game has no regions: no object of its scene has `region` on; or the region isn't one the tick began with, and its name is longer than 32 bytes; or a place is given in part, or is not a finite number within ten billion kilometres.

Added in script API 198.

## `game.crossing_refused()`

Why the last crossing asked for was refused, as this tick began: who it would have left behind, or the region that isn't. nil once a crossing is made, and in a game without regions.

Returns `why` (text or nil): why, in plain words, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 198.

## `game.cross_group([object])`

The objects a crossing would carry, without making it: `cross`'s own group of an object, or of every player when it is nil or left out, as this tick began: a vehicle's parts and wheels, its riders, what they hold, carry and tow. For a game's own crossing rule, such as a ship's hangar that lets in only what fits, or a portal that shows who is about to go. `refused` says why `cross` would refuse the group whatever region it went into, such as a player it would leave behind, or is nil. It reads every object in play, so ask when someone is at the door, not every tick.

Takes:

- `object` (object, optional): the group's anchor, as `cross` takes it, or nil for every player

Returns `objects` (objects): what would cross, by number, rising; `refused` (text or nil): why it would be refused, in plain words, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the game has no regions: no object of its scene has `region` on.

Added in script API 215.

## `game.region_away(region)`

How many seconds of play a region has stood still, as this tick began: 0 for the region in play, and for one nobody has been in, the seconds since the game began or since it was made. So a map or a message from home can say how the farm must look by now. nil for a name no region has.

Takes:

- `region` (text): the region's name, "" for the home region

Returns `seconds` (number or nil): seconds of play, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the game has no regions: no object of its scene has `region` on.

Added in script API 215.

## `game.region_back()`

How many seconds of play the region in play had stood still, on the first tick it plays again; nil on every other tick and in a game without regions. Move what grew, burned or was made while nobody was there on by them: `local away = game.region_back() if away then grow(away) end`. `region_carries_on` on the region object moves on what the game's behaviours count, and its traffic, by themselves.

Returns `seconds` (number or nil): seconds of play it stood still, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 215.

## `game.make_region(name, x, y, z, [like], [reach_x], [reach_y], [reach_z], [turn_x], [turn_y], [turn_z])`

Makes a region in play, for a game to generate a place into as players arrive: a planet's landing area chosen from a seed, a cave under a hill, a level of a dungeon. It lies at a place in the game's whole space, turned by degrees as a region object's `region_turn` is, with the gravity and sky of one of the scene's regions ("" or nil for the world's own), and, with a reach each way along its own axes, players who all go into its box cross into it by themselves. `cross` can go into it on the same tick; what is made in play while it is in play is in it. It is game state: saved, rolled back and replayed. A game makes at most 4,096. A name a region the tick began with has is refused at the call; one made earlier the same tick is refused later in the tick, with nothing made and a line in the log. From API 215, like a planet's region everything in it falls towards the same point of it, and it carries on while nobody is there if that one does.

Takes:

- `name` (text): its name, 1 to 32 bytes
- `x` (number): its middle in the whole space, across, metres
- `y` (number): up, metres
- `z` (number): along, metres
- `like` (text, optional): the scene region whose gravity and sky it has; "" or nil for the world's own
- `reach_x` (number, optional): how far it reaches each way from its middle along its own x, metres, above 0; nil for a region only `cross` goes into
- `reach_y` (number, optional): along its own y, metres
- `reach_z` (number, optional): along its own z, metres
- `turn_x` (number, optional): its turn, degrees about x; no turn when left out
- `turn_y` (number, optional): degrees about y, turned first
- `turn_z` (number, optional): degrees about z, turned last

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the game has no regions: no object of its scene has `region` on; or the name is empty or longer than 32 bytes; or a region the tick began with already has the name; or a part of the middle is not a finite number within ten billion kilometres; or `like` is no region of the scene; or the reach is given in part, or a part is not a finite number above 0 and at most ten billion kilometres; or the turn is given in part, or a part is not a finite number within 360 degrees either way.

Added in script API 198.

## `game.scene()`

The id of the scene in play, as the game's document names it. A game's scenes are separate stages, such as a menu, each level or a boss's arena: one plays at a time, and `load_scene` changes to another. Every script runs in every scene, so a rule meant for one begins `if game.scene() ~= "cave" then return end`.

Returns `id` (text or nil): the scene in play's id, or nil outside a game.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 226.

## `game.scenes([kind])`

The ids of the game's scenes, in its scene order: a level list, or with a kind only the scenes the document gives that kind (`game.scenes("level")`). At most 1,024.

Takes:

- `kind` (text, optional): only scenes of this kind, such as `level`; every scene when left out

Returns `ids` (any): a list of scenes' ids.

Stops with an error when it is called outside a hook, while the script loads; or the kind is not text.

Added in script API 226.

## `game.scene_name([scene])`

The name people read of a scene, such as "The Sunken Cave": of the one named, or of the one in play with none.

Takes:

- `scene` (text, optional): a scene's id or its exact name; the scene in play when left out

Returns `name` (text or nil): its name, or nil outside a game.

Stops with an error when it is called outside a hook, while the script loads; or the game has no scene with that id or name (see `scenes`).

Added in script API 226.

## `game.load_scene(scene, [carry])`

Changes the game to another of its scenes once this tick has ended: the next level, the menu, a house's inside. The scene in play is cleared away whole, its objects, physics, sounds, timers and shared state (`game.set`) with it, and the new one starts fresh from the document, as a game does. Only these cross: what `keep` kept, the save area (`save_set`), the players and their seats, the clock and the carry given here, which the new scene's rules read in `on_scene_enter(from, carry)` or with `scene_carry`. Naming the scene in play starts it again. The rules' `on_scene_exit(to)` runs first, as this tick ends. The last ask of a tick is the one carried out, and one from a call that stops with an error is forgotten. Online, everyone changes together, on the same tick. To move within one world with nothing lost, use regions and `cross` instead.

Takes:

- `scene` (text): the scene's id or its exact name
- `carry` (kept, optional): what to hand to the new scene, at most 16,384 bytes (16 KiB) as text: text, or in Luau a number, true or false, or a table of them, as `keep` takes

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step (`on_start` or `on_scene_enter`), before the scene is in play; or the game has no scene with that id or name (see `scenes`); or that scene's World runs at another `tick_rate` than this one's: a game keeps one rate, so give every scene's World the same; or the scene is already leaving: it is called in `on_scene_exit`; or the carry is longer than 16,384 bytes (16 KiB) or isn't text (UTF-8); or in Luau, the carry holds something JSON can't (a function, an object, a number that isn't finite, a table with other keys, or a table more than 32 deep).

Added in script API 226.

## `game.preload_scene(scene)`

Gets another scene's models, pictures, sounds and ground ready in the background, so `load_scene` changes to it with no wait: call it as the player nears the door or the level's end. It is a hint to the computer that shows the game: it changes nothing in the game, so it is the same with it, without it or part way through, and asking again costs nothing more.

Takes:

- `scene` (text): the scene's id or its exact name

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the game has no scene with that id or name (see `scenes`); or this tick already made as many changes as it may.

Added in script API 226.

## `game.scene_from()`

The id of the scene this one was changed to from, for as long as it plays: which door the player came through. nil in the scene the game started on.

Returns `id` (text or nil): that scene's id, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 226.

## `game.scene_to()`

The id of the scene this tick has asked to change to so far, nil while nothing has: what `on_scene_exit` is given.

Returns `id` (text or nil): that scene's id, or nil.

Stops with an error when it is called outside a hook, while the script loads.

Added in script API 226.

## `game.scene_carry()`

What the scene before this one handed over with `load_scene`, for as long as this one plays: in Luau as it was given (a table comes back as a new table each call); in every other language as text, a Luau value as its NUL byte and JSON text. nil when nothing was handed over.

Returns `carry` (kept or nil): what was handed over, or nil.

Stops with an error when it is called outside a hook, while the script loads; or in Luau, the carry starts with a NUL byte but isn't the JSON text after it that Luau hands over (another language's script did so).

Added in script API 226.

## `game.data(asset, [field], [kind])`

What one of the game's data assets holds: the damage of the Weapon "Iron Sword", a quest's steps, an enemy's speed. A data asset is made in the Assets tab from a kind of data, a plugin's or the game's own, whose fields say what it holds; they are what Unity calls a ScriptableObject, Unreal a data asset and Godot a custom Resource. With a field it answers that one: `game.data("Iron Sword", "damage")`. Without one it answers them all, in Luau as a new table each call: `local sword = game.data("Iron Sword")`, then `sword.damage`. A field the asset leaves out has its kind's default. Values read as `setting`'s do: a number, yes or no and text as themselves, a choice as its word, a vector as a list of its two or three numbers, a colour as `#rrggbbaa` text, and a picture, sound, model, material or another data asset as its id. They are the game's own content, the same on every machine, and no script changes them: keep what changes in play, such as a sword's wear, in shared state (`set`).

Takes:

- `asset` (text): the data asset's id, such as `iron-sword`, or its exact name
- `field` (text, optional): the field to read, such as `damage`; every one when left out
- `kind` (text, optional): the kind it must be, by its id, such as `acme.combat.weapon`, or its exact name: needed only when two kinds each have an asset of that name

Returns `value` (json or nil): the field's value, or every field's by its key (JSON text in compiled languages); nil when the field has none.

Stops with an error when it is called outside a hook, while the script loads; or the game has no data asset with that id or name, or more than one has the name (see `data_list`); or the game has no kind of data with that id or name, or more than one has the name; or its kind has no such field; or no field is given and they come to more than 16,000 bytes of text.

Added in script API 245.

## `game.data_list([kind], [from])`

The ids of the game's data assets, in the order of their ids: of one kind (`game.data_list("Weapon")`), or every one. Read each with `data` and name it with `data_name`: a shop's stock, a loot table, the enemies to choose from. In Luau the whole list comes back; in every other language up to 240 ids from the `from`-th, so fewer than 240 means the list has ended.

Takes:

- `kind` (text, optional): only this kind's, by its id, such as `acme.combat.weapon`, or its exact name; every data asset when left out
- `from` (number, optional): the place in the list to start from, 1 for the first; given one, Luau gets up to 240 ids too

Returns `ids` (any): a list of data assets' ids.

Stops with an error when it is called outside a hook, while the script loads; or the game has no kind of data with that id or name, or more than one has the name; or the place to start from isn't a number.

Added in script API 245.

## `game.data_name(asset, [kind])`

The name people read of a data asset, such as "Iron Sword": what a shop or an inventory shows.

Takes:

- `asset` (text): the data asset's id, such as `iron-sword`, or its exact name
- `kind` (text, optional): the kind it must be, by its id or its exact name

Returns `name` (text): its name.

Stops with an error when it is called outside a hook, while the script loads; or the game has no data asset with that id or name, or more than one has the name (see `data_list`); or the game has no kind of data with that id or name, or more than one has the name.

Added in script API 245.

## `game.warm_place(x, y, z, metres, [seconds], [player])`

Has a place in a big 3D world ready before the camera arrives: the models within `metres` of the point load their close-up detail as if the camera were coming, for `seconds` (10 when left out, at most 600). Call it a second or so before a teleport, a fast travel or a respawn lands there, so the player arrives to a finished place instead of one popping in. `player` keeps it to one player's view, so other players' memory isn't spent on it; left out or 0, every player's. At most 8 places are kept at once, and a ninth takes the place of the one ending soonest. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `x` (number): the place, across, metres
- `y` (number): the place, up, metres
- `z` (number): the place, along, metres
- `metres` (number): how far round it, more than 0 and at most 10,000
- `seconds` (number, optional): how long it stays ready, more than 0 and at most 600; 10 when left out
- `player` (integer, optional): whose view: 0 or left out for every player's, else the player's number

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or a number is not a number, not finite or too large; or metres or seconds is not more than 0 or past its most; or the player is not a whole number from 0 to 1,008; or this tick already made as many changes as it may.

Added in script API 84.

## `game.water_physics(object)`

How a body of water behaves: its `water_physics` mode, `simple`, `realistic`, `bouncy` or `custom`, and the values its moving water moves by, as the document's keys name them: its thickness from 0 (water) to 1 (thick mud), its bounce from 0 to 1, how far its waves reach in metres, how hard things push it and how big its splashes are. Simple, realistic and bouncy water give their own values. `cell_size` is nil when the water picks it by its size. Nothing for an object that is not water. What a script set reads back at once.

Takes:

- `object` (object): the water's object

Returns `mode` (text or nil): `simple`, `realistic`, `bouncy` or `custom`; `thickness` (number or nil): from 0 (water) to 1 (thick mud); `bounce` (number or nil): how much of a wave bounces back, 0 to 1; `wave_reach` (number or nil): how far its waves run, metres; `push` (number or nil): how hard things push it, 1 as real water; `splash_size` (number or nil): how big its splashes are, 1 as real water's; `cell_size` (number or nil): how fine its moving water is, metres: smaller is finer and costs more.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 79.

## `game.set_water_physics(object, setting, value)`

Changes how a body of water behaves while the game plays, one of the document's settings at a time: `water_physics` with `simple`, `realistic`, `bouncy` or `custom`, or `water_thickness`, `water_bounce`, `water_wave_reach`, `water_push`, `water_splash_size` or `water_cell_size` with a number, held to its range as in the document. Switching to `custom` keeps the values the water moves by now, and setting a value makes the water custom from them, so a flood thickens to mud with one call. Simple water switched to a moving mode starts its moving water on the next tick, reading the ground under it and pouring where it joins, and moving water switched to simple drops it. It is saved with the game and comes back with a rollback; a call or player's action put back puts it back.

Takes:

- `object` (object): the water's object
- `setting` (text): `water_physics` or one of the water's values' keys
- `value` (value): a mode's word for `water_physics`, else a number

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not water; or the setting is not one of the water's physics settings; or `water_physics` is not given `simple`, `realistic`, `bouncy` or `custom`; or a value is not a finite number.

Added in script API 79.

## `game.lying_water(terrain, body)`

The look and waves of the water lying on a terrain: its `sea`, its `lakes` or its `rivers`, each one body of water, as `water` gives a water object's: its colour as red, green and blue from 0 to 1, how clear it is, its waves' size in metres and their speed in waves a minute. Nothing when the terrain keeps no such water. Since script API 196 it gives their foam too, as `water` does.

Takes:

- `terrain` (object): the terrain
- `body` (text): `sea`, `lakes` or `rivers`

Returns `red` (number or nil): its colour's red; `green` (number or nil): its colour's green; `blue` (number or nil): its colour's blue; `transparency` (number or nil): how clear it is: 0 murky, 1 clear; `wave_size` (number or nil): its waves' height, metres; `wave_speed` (number or nil): its waves a minute; `foam` (number or nil): how much of its foam is drawn: 0 none, 1 all; `foam_depth` (number or nil): how deep the water is where its shore stops foaming, metres; nil while it follows the waves.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the body is not `sea`, `lakes` or `rivers`.

Added in script API 79.

This form since script API 196.

## `game.set_lying_water(terrain, body, red, green, blue, transparency, wave_size, wave_speed, [foam], [foam_depth], [spray], [foam_life])`

Changes the look and waves of the water lying on a terrain, its `sea`, `lakes` or `rivers`, for the rest of play, as `set_water` does a water object's: it is saved with the game and comes back with a rollback, its colour and clearness change at once, and new waves take over from the old over 10 seconds, at once in the start-up step. A storm on a lake is bigger, faster waves. For a tide or a flood, give the terrain the `water_surge` state component, whose `body` field picks the sea (1), the lakes (2) or the rivers (3), or all of them (0): the water rises and falls against the ground, lying only where the ground is lower than its new level. Since script API 196 it takes their foam too, as `set_water` does. Since script API 256 it takes, last, how much spray the water throws and how long its foam lasts, both at once; each left out keeps what the water has.

Takes:

- `terrain` (object): the terrain
- `body` (text): `sea`, `lakes` or `rivers`
- `red` (number): its colour's red, from 0 to 1
- `green` (number): its colour's green, from 0 to 1
- `blue` (number): its colour's blue, from 0 to 1
- `transparency` (number): how clear it is, from 0 (murky) to 1 (clear)
- `wave_size` (number): its waves' height, from 0 to 20 metres
- `wave_speed` (number): its waves a minute, from 0 to 120
- `foam` (number, optional): how much of its foam is drawn, from 0 (none) to 1 (all); left out, it keeps its foam
- `foam_depth` (number, optional): how deep the water is where its shore stops foaming, from 0 to 20 metres; below 0 it follows the waves again; left out, it keeps it
- `spray` (number, optional): how much spray and mist it throws, from 0 (none) to 2, as `water_spray` is; left out, it keeps what it has
- `foam_life` (number, optional): how long its foam lasts, from 0 (none is left behind) to 60 seconds, as `water_foam_life` is; left out, it keeps it

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the body is not `sea`, `lakes` or `rivers`; or the terrain keeps no such water; or a part is not a number in its range.

Added in script API 79.

This form since script API 256.

## `game.set_sea_state(object, state, [seconds], [spray], [foam_life])`

Moves a water object, or the sea lying on a terrain, to a whole sea state on the Douglas scale, the same one the `sea_state` setting takes: 0 calm and glassy, 1 rippled, 2 smooth, 3 slight, 4 moderate, 5 rough, 6 very rough, 7 high, 8 very high and 9 phenomenal, or a number between, or those words (`calm`, `glassy`, `rippled`, `smooth`, `slight`, `moderate`, `rough`, `very_rough`, `high`, `very_high`, `storm` for 8, `phenomenal`). It sets the waves' height and waves a minute of a fully developed sea and how much foam is drawn (the foam at once, the waves over `seconds`), and keeps the water's colour, clearness and shore foam depth; its shore waves and ripples stay as its settings made them. The new waves come in over `seconds`, from 0 (at once) to 600, or over the engine's own 10 seconds when left out, always at once in the start-up step, so a storm can build over minutes: `game.set_sea_state(sea, "storm", 120)`. A change made while waves are still coming in waits for them to finish, unless its seconds are 0. Like `set_water` it lasts for the rest of play, is saved with the game and comes back with a rollback; `game.water` and `game.lying_water` read the new waves at once. Since script API 256 it takes, last, how much spray the water throws and how long its foam lasts, both at once; each left out keeps what the water has.

Takes:

- `object` (object): a water object, or a terrain that keeps a sea
- `state` (any): the sea state, a number from 0 to 9 or one of its words
- `seconds` (number, optional): how long the new waves take to come in, from 0 (at once) to 600; left out, 10
- `spray` (number, optional): how much spray and mist it throws, from 0 (none) to 2, as `water_spray` is; left out, it keeps what it has
- `foam_life` (number, optional): how long its foam lasts, from 0 (none is left behind) to 60 seconds, as `water_foam_life` is; left out, it keeps it

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not water or a terrain with a sea; or the state is not a number from 0 to 9 or one of its words; or the seconds are not a number from 0 to 600; or the spray is not a number from 0 to 2, or the foam's life one from 0 to 60.

Added in script API 205.

This form since script API 256.

## `game.white_water(object, [body])`

A body of water's white water: how much spray and mist it throws, how long its foam lasts, and its own say over each kind, written as the setting `white_water_kinds` is, empty for none. The object is a water object, or a terrain with the water lying on it that `body` names, its sea when left out. Nothing when it is or keeps no such water.

Takes:

- `object` (object): a water object, or a terrain with water on it
- `body` (text, optional): for a terrain, which of its waters: `sea`, `lakes` or `rivers`; left out, its sea

Returns `spray` (number or nil): how much spray and mist it throws: 0 none, 2 the most; `foam_life` (number or nil): how long its foam lasts, seconds; `kinds` (text or nil): its own say over each kind, empty for none.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the body is not `sea`, `lakes` or `rivers`.

Added in script API 256.

## `game.set_white_water(object, kinds, [body])`

Changes what a body of water says of each kind of white water for the rest of play, at once: the same words as the setting `white_water_kinds`, such as `"lip: height 2, colour #ffd0a0; mist: off"`, for `lip`, `landing`, `impact`, `crest`, `fall`, `foam` and `mist`. A kind it leaves out keeps the world's, and `""` gives the water its settings' own again. How much spray and foam there is stays `set_water`'s last two numbers. It is saved with the game and comes back with a rollback; only the picture changes.

Takes:

- `object` (object): a water object, or a terrain with water on it
- `kinds` (text): what each kind does, as `white_water_kinds` is written, or `""` for the water's settings' own
- `body` (text, optional): for a terrain, which of its waters: `sea`, `lakes` or `rivers`; left out, its sea

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not water, or the terrain keeps no such water; or the body is not `sea`, `lakes` or `rivers`; or the kinds can't be read: the refusal says which and why.

Added in script API 256.

## `game.put_white_water(kind, x, y, z, width, [height], [seconds])`

Puts spray, mist or foam at a place on the water: a whale's breath, a burst where a boulder lands, foam round a drain. The kind is `spray`, `mist` or `foam`, or one of `white_water_kinds`' own, `lip`, `landing`, `impact`, `crest` or `fall`, and looks as that kind does on that water. It is thrown from a circle `width` metres across to `height` metres, half the width when left out; foam lies flat, so its height is left alone. `seconds` keeps it going, up to 60; left out or 0, it is one burst. It shows over water whose spray is above 0, and foam over water whose foam lasts, so turn those on first with `water_spray` and `water_foam_life` or `game.set_water`. At most 32 show at once; past that, some may not show. It only changes drawing: nothing is wet or pushed by it, and an online viewer sees it only when their device runs the issuing script.

Takes:

- `kind` (text): `spray`, `mist`, `foam`, `lip`, `landing`, `impact`, `crest` or `fall`
- `x` (number): where, across
- `y` (number): where, up: at the water's top
- `z` (number): where, towards the viewer
- `width` (number): how far across, from 0.1 to 200 metres
- `height` (number, optional): how high it is thrown, from 0 to 60 metres; left out, half its width
- `seconds` (number, optional): how long it goes on, from 0 (one burst) to 60; left out, one burst

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the kind is not one of the words it takes; or a number is not finite or is outside its range; or this tick already made as many changes as it may.

Added in script API 256.

## `game.next_breaking_wave(object, x, z, [body])`

Where and when the next wave breaks on the line the waves run along through a place on the water: for a surfer to paddle for it, a boat to wait it out or a sound to land on it. It reads the shore waves every player shares (`water_shore_waves`), so all hear the same answer. `kind` is how it breaks: `spill`, a crumbling crest on a gentle beach; `plunge`, a lip that curls over on a steeper one; or `surge`, a wave that runs up a steep shore whole. Nothing where no wave breaks: on calm or open water, or water with no shore waves.

Takes:

- `object` (object): a water object, or a terrain with water on it
- `x` (number): where to look from, across
- `z` (number): where to look from, towards the viewer
- `body` (text, optional): for a terrain, which of its waters: `sea`, `lakes` or `rivers`; left out, its sea

Returns `seconds` (number or nil): how long until its crest starts to break; `x` (number or nil): where it breaks, across; `y` (number or nil): the height of its crest there; `z` (number or nil): where it breaks, towards the viewer; `height` (number or nil): how high it stands, trough to crest, metres; `kind` (text or nil): how it breaks: `spill`, `plunge` or `surge`.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or x or z is not a finite number; or the body is not `sea`, `lakes` or `rivers`.

Added in script API 256.

## `game.shore_wave_style(object)`

A body of water's own say over how its waves break at a shore and run back, written as the setting `shore_wave_style` is, empty for none. Nothing when the object is not a water object: the water lying on a terrain has no waves that break at a shore.

Takes:

- `object` (object): a water object

Returns `style` (text or nil): its own say over its waves at the shore, empty for none.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 258.

## `game.set_shore_wave_style(object, style)`

Changes how a body of water's waves break at a shore, run up it and drain back for the rest of play, at once: the same words as the setting `shore_wave_style`, such as `"break: kind plunge; wash: reach 2; return: pull 1.5, drain 2"`. What it leaves out keeps the world's, and `""` gives the water its settings' own again. The water itself moves, so what floats, swims or stands in it feels the change. It is saved with the game and comes back with a rollback. Change it as a storm arrives or a player casts something, not every tick: changing `grow`, `bend`, `at` or how far the waves wash up costs the most.

Takes:

- `object` (object): a water object
- `style` (text): how its waves break and run back, as `shore_wave_style` is written, or `""` for the water's settings' own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not a water object; or the style can't be read: the refusal says which part and why.

Added in script API 258.
