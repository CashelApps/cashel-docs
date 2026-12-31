---
title: "Look areas"
description: "This guide gives one place in the game a look of its own: a cave that turns dark and cold as you walk in, or a swamp thick with green mist."
part: "making-games"
slug: "making-games/look-areas"
order: 29
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Look areas

This guide gives one place in the game a look of its own: a cave that turns dark and cold as you walk in, or a swamp thick with green mist. The change fades in at the edge and fades out again on the way back. Read it when parts of a game should feel different from each other.

Look areas: a look for one place. Walk into a cave and the picture turns dark, cold and misty; walk out and the day comes back. An object with `look_area` on it is such a place, as Unity's local volume and Unreal's post process volume are. While a player's camera is inside, the settings the object holds take over from the world's, and only those: everything it leaves out stays the world's. Use one for a cave, a swamp, a cellar, a boss's room, a dream, a neon street or a room full of smoke, in any style.

Make one: add an object with no shape at the middle of the place, scale it to the place's size in metres and give it settings. A cave 24 metres wide, 8 high and 40 long is scale (24, 8, 40) with `{"look_area": "box", "blend_distance": 8, "fog_colour": "#0b1a24", "fog_density": 0.03, "exposure": 9, "saturation": -0.3, "tint_colour": "#c8dcff", "vignette": 0.35}`. It need not be visible, blocks nothing and moves with its parent, so a ship's cabin or a lift can carry one.

What it can set, by the world's own names and in the same units: the fog (`fog_colour`, `fog_near` and `fog_far`, or `fog_density`, `fog_height`, `fog_height_density`, `volumetric_fog_anisotropy`, `fog_bands`, `fog_far_colour`); a real sky's haze (`turbidity`, `rayleigh`, `mie_coefficient`, `mie_directional_g`); the exposure (`exposure`, `auto_exposure_min`, `auto_exposure_max`, `auto_exposure_speed`, `auto_exposure_dark_follow`); the grade (`tone_mapping_exposure`, `contrast`, `saturation`, `tint_colour`, `white_balance`, `lift`, `gamma`, `gain`, and a grading picture in its own `lut` slot with `lut_intensity`); and the screen effects (`bloom_strength`, `bloom_radius`, `bloom_threshold`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius`, `vignette`, `film_grain`, `chromatic_aberration`, `motion_blur`, `aperture`, `focus`, `lens_flare`, `lens_dirt_intensity`, `lens_rain`, `lens_frost`). To clear the world's fog inside a place, set `fog_density` 0 and no `fog_near` or `fog_far`. The lights, the sky's own colours and the tone curve stay the world's: light a cave with lamps and keep the sun out with its walls.

A dark place that stays dark: with `auto_exposure` on, the camera opens up in the dark as an eye does, so a cave ends up as bright as the day. Give the area `exposure` to hold the camera there instead (EV100, higher is darker: 9 is a dim cave beside a sunny day's 15, 6 shows it by lamplight), or `auto_exposure_min` to say how far it may still open.

Its shape: `box` and `sphere` are the size of the object's own shape or model, or 1 metre before its scale when it has neither. `hull` takes the object's model wrapped whole, so put it on the cave's or the building's own model and everything within its outline counts. `hulls` follows the model with a few pieces, for a bent tunnel. `everywhere` is the whole scene, for a look a script fades in: a poisoned haze, a flashback, slow motion.

Blend it, always. The look fades in over `blend_distance` metres outside the shape, 3 unless set, the same going in as coming out. Give a cave mouth or a doorway 5 to 10, and a valley, a swamp or a bank of fog 50 or more. A strong change that snaps, or that flickers as the player stands on the edge, makes people queasy: keep 0 for a cut, a teleport or a change too small to notice, and make the shape a little smaller than the place, so the fade happens at its mouth rather than out in the open.

Places that overlap: the one with the higher `look_area_priority` (0 unless set) is laid over the other, by how far in the camera is, so a shrine's area in a cave takes 1 and the cave's own look comes back round it. Of two alike the one later in the scene's list wins. `look_area_weight` (0 to 1, 1 unless set) is how much of the look shows in the middle.

In play, a script changes one with `area:SetLookArea("look_area_weight", 0)` and gives a setting back with nil; TweenService tweens `["look_area/look_area_weight"] = 1`. The simplest way to bring a look in and out is to give the area all its settings, start it at `look_area_weight` 0 and tween that one number over a second or more: a room filling with gas, a curse taking hold, a boss waking. A script may hold up to 4 numbers of one object's look at a time, a colour counting as one. It is saved with the game and plays back the same.

Every player sees the place their own camera is in, on a split screen and online alike, and the game itself never knows: an area hides nobody and slows nothing, so a fog that must blind a guard is a rule in a script as well. A camera with `sees_look_areas` false keeps the world's look wherever it stands: a map, a menu's scene, a security camera. A day clip still keys the world's look by the hour, and an area lies over whatever the hour is.

What it costs: an area by itself costs next to nothing, so a game can have one for each room. An effect only the area turns on costs in there what it costs on the world. On a real sky, one that changes the haze costs more while the camera crosses its edge, so change the fog first. So do two grading pictures, the world's or a neighbour's and its own, while the camera is between them: give an area's `lut` the small size, 256 by 16.

Check it: take_game_screenshot from outside, from the edge and from inside, then play a `route` in and back out and watch that nothing jumps, and that the way out ends in the look the way in began with.
