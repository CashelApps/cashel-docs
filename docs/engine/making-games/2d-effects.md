---
title: "2D effects"
description: "This guide lights and moves a 2D game: a torch with real shadows, sprites that glow or catch the light, rain and sparks, and doors that slide open."
part: "making-games"
slug: "making-games/2d-effects"
order: 137
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# 2D effects

This guide lights and moves a 2D game: a torch with real shadows, sprites that glow or catch the light, rain and sparks, and doors that slide open. Read it when a flat scene needs mood or movement.

For a torch, give a world object `light` set to `point`, `light_colour` set to `#ffb65cff`, `intensity` 1.5 and `range` 5. The reach is in tiles. Move the object to carry the light. Add a sprite for the flame.

A world starts in full daylight, where a torch only brightens what it touches. For a dungeon or a night, darken the world object's `ambient_colour`, the light everywhere before the torches add theirs: `#2a3050ff` is blue moonlight and `#000000ff` a cave black outside its torches. No light falls on the world's `background`, so set that dark too. For day turning to night, keep `ambient_colour` as the night and add one light with a `range` of 1000 as the sun, then change its `Brightness` in a script or its `intensity` in a clip.

Give a pillar `cast_shadow` and it blocks the light with its box or ball, even as it turns. A tile map with `cast_shadow` blocks it with every tile, so lay the walls as one map and the floor as another without it. Stand a wall torch just in front of its wall: a light inside a shape shines out through all of it. At most 16 lights and 64 shadow shapes show at once; past that, some may not, so spread them out. A level can hold any number. Check both sides of a wall in a playtest.

A world sprite receives light. Give it a `material` from make_game_material to tint it. Its own sprite takes precedence over the material's `map`. A `normal_map` facing out of the picture is blue, with red for right and green for up. Lay it out like the sprite's sheet or the map's tile set, frame for frame and tile for tile. For a glowing rune set `emissive` to its colour and `emissive_nits` to 100, which shows that colour in full with no light near; lower is dimmer. Use a `basic` material for a sign that stays the same colour in shadow. Screen pictures stay bright.

Give the world object a material, a light or an explicit `cast_shadow` setting to change its surface in play. Set `workspace.Pillar.CastShadow = true` to block light or `false` to let it through. Set `workspace.Pillar.MaterialVariant = "Stone"` to use the game material named Stone. Set it to `""` to go back to the original. Use a game material for sprites. The built-in 3D surfaces need a solid object.

For rain, put this recipe in `particles/rain.json` and set `particle_emitter` to `rain` on a wide, thin world object above the player. Distances are tiles, x runs right and y up.
`{"rate":60,"lifetime":2,"speed":8,"emission_direction":"bottom","spread_angle":[0,0],"size":0.12,"squash":2,"colour":"#8fcaffff"}`
Give `texture` a picture or a sprite sheet with `flipbook_layout`. For sparks, set the rate to zero and call `local sparks = workspace.Impact:FindFirstChildOfClass("ParticleEmitter")` then `sparks:Emit(25)`. Use `Enabled` and `Rate` to change the flow during play. Allow up to 2,000 per emitter and 20,000 per frame including `emit_rate` effects. A burst starts on its game tick. Changes to a steady spray show when the next frame sees them, so use `Emit` for a flash that lasts less than a frame. A 2D view draws sprites and leaves out model geometry, 3D collision and light maps.

To raise a door three tiles, put `{"duration":0.5,"fill":"forwards","keyframes":[{"position":[0,0]},{"position":[0,3]}]}` in `animations/lift.json`. Set `animation` to `lift` to play it from the moment the door appears, or call `script.Parent:Play("lift")` from its script when the switch goes down. A script can play names up to 32 bytes long. A sprite or skeleton animation wins when its name matches a game clip. Use a moving body so its solid shape follows it. A clip can also turn a sprite in degrees, scale it, fade it or change a lamp's `light_colour` and `intensity`.

For a background that scrolls slower than the level, hold each layer's pictures in one object and set `parallax` on it: `0.1, 0.1` for far mountains, `0.5, 0.5` for nearer hills, `1.4, 1.4` for leaves in front and `0, 0` for a sky that stays with the screen. Give a farther layer a lower `layer`. Set `repeat_every` to a picture's size to cover a whole level with it: `24, 0` for one 24 tiles wide that repeats across only. Place each layer where it should be seen as the game's camera starts. Only the picture scrolls apart, so keep anything the player stands on or bumps into in the level itself: a thing with a `body` is always drawn where it is. A Tiled or LDtk level brings its layers' own speeds with it. To check it, take a game screenshot with the player at each end of the level.
