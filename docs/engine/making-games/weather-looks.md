---
title: "Weather looks"
description: "Rain can leave a street dark and glossy, muddy, frozen or drawn in flat cartoon shapes, and snow can lie in soft drifts or square pixels."
part: "making-games"
slug: "making-games/weather-looks"
order: 27
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Weather looks

Rain can leave a street dark and glossy, muddy, frozen or drawn in flat cartoon shapes, and snow can lie in soft drifts or square pixels. This guide sets those looks, and shows how to write your own weather shader in GLSL, a small program that decides the colour and shine of each wet or snowy spot. Read it when the usual rain or snow doesn't suit your game's style.

Weather looks: wet ground, puddles, snow, ash, dust, sand and leaves can look any way the game's style asks. The `sky and weather` guide says how much of each there is and where it lies; this one says how it looks. Set the world's settings first, and write a weather shader when none of them gives the look.

## Wet ground and puddles by settings

All are on the world settings object. Left unset, rain looks as real rain does. `wet_darkness` (0 to 1, 0.7 unless set) is how much of its colour soaked ground loses, and `wet_shine` (0 to 1, 0.5 unless set) how much smoother water makes it. `puddle_amount` (0 to 2, 1 unless set) is how much ground puddles cover at the same rain, `puddle_size` (0.1 to 20 times, 1 unless set) how wide each is, and `puddle_darkness` (0 to 1, 0.4 unless set) how deep the water looks. `puddle_colour` tints the water and `puddle_clearness` (0 to 1, 0.3 once it has a colour) says how much ground shows through. `puddle_edges` takes `soft`, `hard`, `steps` or `custom`, as `particle_edges` does. Puddles still need `rain` above about 0.5.

- A muddy track: `puddle_colour` `#4f3f30`, `puddle_clearness` 0.1, `puddles` `hollows`.
- A cartoon street: `wet_darkness` 0.3, `puddle_edges` `hard`, `puddle_colour` `#5fb8e8`, `puddle_clearness` 0.4, `rain_ring_lines` 1.
- A neon city at night: `wet_darkness` 0.9, `wet_shine` 0.9, `puddle_amount` 1.6, `puddle_size` 3.
- Oil or blood: `puddle_colour` near black or dark red, `puddle_clearness` 0, `puddle_amount` 0.5.

Snow, ash, dust, sand and leaves have their own: `settled_look`, `settled_colour`, `settled_edges` and the rest (the `sky and weather` guide).

## Writing a weather shader

Write `shaders/<id>.glsl` with write_game_file and name it in the world's `weather_shader`. One shader covers every surface the weather reaches: ground, roads, models and characters, near, far and in mirrors. Write `void weather()` as you would a Godot spatial `fragment()`. Each result starts at the look the world's settings give, so set only what changes:

- `ALBEDO` (linear colour), `ROUGHNESS`, `METALLIC` and `NORMAL` (in the world, not the camera's).
- `PUDDLE`, how much standing water covers the pixel, and `SNOW`, how much of whatever settles, each 0 to 1. Water mirrors by `PUDDLE`, so lower it where the water should stop mirroring. To add water, raise it and also darken `ALBEDO`, set `ROUGHNESS` near 0.05 and `NORMAL` to `GROUND_NORMAL`. Lowering `SNOW` alone leaves its colour: to thin what lies, mix `ALBEDO`, `ROUGHNESS` and `NORMAL` back towards the `DRY_` ones too.
- `EMISSION`, light the surface gives off, none at first. 1.0 shows as full screen brightness and more blooms.

It reads `DRY_ALBEDO`, `DRY_ROUGHNESS` and `DRY_NORMAL` (the surface before any weather), `WET` (0 to 1, how wet the ground still is), `RAIN` (how hard it rains now), `SNOWFALL` (how much `snow`, `ash`, `dust`, `sand` or `leaves` lies, whichever does), `OPEN` (0 under a roof to 1 in the open), `HOLLOW` (metres the ground dips, with `puddles` `hollows`), `WORLD_POSITION` (metres), `GROUND_NORMAL`, `CAMERA_POSITION` and `TIME` (seconds). `cashel_noise(vec2 at, float metres)` gives smooth patches from 0 to 1 that many metres wide. `cashel_rain_rings(vec2 at)` gives the rain's rings: how far they lean the water along x and z, then how much of a drawn line shows.

It runs only where rain, wet ground or something settled shows, so a dry day has none of it. It reads no pictures and can't `discard`. Build patterns from `WORLD_POSITION.xz`, since many surfaces have no `vUv`. Fade a pattern finer than a few centimetres with `distance(CAMERA_POSITION, WORLD_POSITION)`, or it shimmers far away.

Declare numbers as `uniform float frozen = 0.6;` and give each scene its own in the world's `weather_shader_uniforms`, such as `"frozen: 0.8, ice: 0.3 0.5 0.7"`. Scripts set them with `game.Lighting:SetShaderParameter("frozen", 0.8)` and tween them with `TweenService`, so puddles freeze over as night falls.

## Frozen puddles

Without code, `puddle_colour` `#a8bcc6`, `puddle_clearness` 0.1 and `puddle_edges` `hard` give flat, pale ice that still mirrors as water does. The shader adds white cracks and frost, and creeps over the water in patches as `frozen` goes from 0 to 1. Set `rain` 0.9 and `rain_drops` false for a still, frozen morning, and name `frozen_puddles` in the world's `weather_shader`:
```glsl shaders/frozen_puddles.glsl
uniform float frozen = 0.6;
uniform vec3 ice = vec3(0.4, 0.52, 0.6);
void weather() {
  vec2 at = WORLD_POSITION.xz;
  float sheet = smoothstep(0.3, 0.6, PUDDLE) * smoothstep(1.0 - frozen, 1.1 - frozen, cashel_noise(at, 0.8));
  float cracks = 1.0 - smoothstep(0.0, 0.04, abs(cashel_noise(at, 0.45) - 0.5));
  float frost = sheet * max(cracks, 0.5 * cashel_noise(at, 0.06));
  ALBEDO = mix(ALBEDO, mix(ice, vec3(0.9, 0.95, 1.0), frost), sheet);
  ROUGHNESS = mix(ROUGHNESS, 0.12 + 0.4 * frost, sheet);
  NORMAL = mix(NORMAL, GROUND_NORMAL, sheet);
  PUDDLE *= 1.0 - sheet;
}
```

## Snow in square blocks for pixel art

`settled_edges` `hard` alone cuts snow clean. This lays it in square blocks and two flat tones as well, with `block` the size of one of the game's pixels in metres:
```glsl shaders/pixel_snow.glsl
uniform float block = 0.125;
uniform vec3 lit = vec3(0.93, 0.97, 1.0);
uniform vec3 shade = vec3(0.7, 0.8, 0.95);
void weather() {
  if (SNOWFALL <= 0.0) { return; }
  vec2 at = floor(WORLD_POSITION.xz / block) * block;
  float grain = cashel_noise(at, 0.8);
  float covered = step(0.5, SNOW + (grain - 0.5) * 0.5);
  ALBEDO = mix(DRY_ALBEDO, mix(shade, lit, step(0.5, grain)), covered);
  NORMAL = mix(DRY_NORMAL, GROUND_NORMAL, covered);
  ROUGHNESS = mix(DRY_ROUGHNESS, 1.0, covered);
  SNOW = covered;
}
```

## Ash with embers

The world's `ash` at 0.8 with `settled_look` `layer` and a dark `settled_colour` gives the ash by settings. The shader makes embers glow and breathe in it:
```glsl shaders/ember_ash.glsl
uniform float embers = 0.5;
uniform vec3 glow = vec3(1.0, 0.28, 0.05);
void weather() {
  float bed = cashel_noise(WORLD_POSITION.xz, 0.6);
  float spark = cashel_noise(WORLD_POSITION.xz + vec2(3.7), 0.08);
  float hot = SNOW * smoothstep(1.0 - embers * 0.5, 1.0, bed) * smoothstep(0.55, 0.8, spark);
  float breathing = 0.6 + 0.4 * sin(TIME * 1.3 + bed * 20.0);
  ALBEDO *= 1.0 - 0.8 * hot;
  EMISSION = glow * (3.0 * hot * breathing);
}
```

## Checking one

The Studio checks the shader as it saves, with the line of any mistake, and allows about 4,096 operations a pixel. Then take_game_screenshot near and far, under a roof and with something bright behind a puddle. The frame report's `own_shaders` names the weather shader drawn, or says why the usual weather shows instead. Browsers that draw with WebGL2 and computers on the simple look always show the usual weather, so the game must read well without the shader. A shader edited while the game is being played shows the next time it is played; its numbers change at once. To see what it costs, use `with_and_without` and `measure_only_edits` in measure_game_frames to take `weather_shader` off.
