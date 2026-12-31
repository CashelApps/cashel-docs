---
title: "2D games"
description: "2D games measure in tiles, seconds and degrees, with y pointing up."
part: "game-files"
slug: "game-files/2d-games"
order: 405
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# 2D games

2D games measure in tiles, seconds and degrees, with y pointing up. This page covers the units, gravity, the view and the other settings that apply only to 2D games.

- Units are tiles, seconds and degrees, with y up, as in Unity, not pixels with y down. A player is about 1 tile across, and walking speeds are a few tiles a second. A level laid out in pixels becomes tiles by dividing its positions, sizes and speeds by the tile size, such as 32. Screen objects (`ui` on: scores, menus, words) are the exception: their position, size and `text_size` are pixels on a screen 720 high, measured from their `anchor`.
- The world object's `gravity` is (0, -20) tiles a second each second unless set: down is negative y.
- The view shows 20 tiles top to bottom unless the world object's `view_height` says otherwise, and the window's shape decides how much shows to the sides: a narrow window shows less. It follows the first object with `camera` on, and with none it stays on x 0, y 0.
- For a torch set `light` to `point` on a world object. Choose its `light_colour` and `intensity`. Set `range` in tiles. Darken the world object's `ambient_colour` for a dungeon or a night, since a world starts in full daylight. Give a pillar or a tile map of walls `cast_shadow` to block the light with its shape. At most 16 lights and 64 shadow shapes show at once; past that, some may not. Screen objects stay bright.
- Set a sprite's `material` to a game material. A bound sprite takes the place of the material's `map`. Match the frames of a `normal_map` to the sprite. Use `emissive` and `emissive_nits` for a glow.
- Give a world object a `particle_emitter` recipe for rain or sparks. Positions and speeds use tiles and seconds. Use `animation` to play a keyframe clip, such as a door rising from `[0,0]` to `[0,3]`. A local sprite or skeleton animation of the same name plays first.
- The world object can carry those of the engine's own settings that apply to a flat picture (`quality`, `frame_rate_cap`, `tune_automatically`, `save_battery`, `hold_frame_rate`, `render_scale`, `lowest_render_scale`, `window_mode`, `window_size`, `window_resizable`, `game_icon`, `menu_key`, `frame_counter`, `watch_picture`, `ai_detail`, `idle_blinks`, `manner`, `manners`). They mean what they mean in a 3D game (below), and the engine's menu sets them while the game is played in the Studio.
- It can carry the settings that change only how the game's files are carried and opened, and how a browser plays it (`sound_recipes`, `packed_sounds`, `browser_worker`, `browser_simd`), as a 3D game's world does: the engine's menu shows none of them.
