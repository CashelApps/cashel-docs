---
title: "Computes"
description: "A compute is a shader that does heavy maths on the graphics card instead of drawing, written in WGSL or GLSL."
part: "making-games"
slug: "making-games/computes"
order: 97
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Computes

A compute is a shader that does heavy maths on the graphics card instead of drawing, written in WGSL or GLSL. Use it for looks that need a simulation every frame, such as ocean waves, swirling smoke or settling snow. It changes only what is drawn, never the game's rules.

Computes: heavy maths on the graphics card, for drawing only: an ocean's waves worked out from wind, ripples, smoke that swirls, sparks, snow that settles, patterns that grow. Use one when a look needs a simulation every frame that a material, particles or a screen effect alone can't keep.

## Writing one

Write the compute shader first, `shaders/<id>.wgsl` with write_game_file, as WebGPU compute code, or in GLSL (below): one or more `@compute @workgroup_size(8, 8)` functions and its own `@group(0) @binding(n)` variables, each a picture it reads (`texture_2d<f32>`, with `textureLoad`, or `textureSampleLevel` and a `sampler`), a picture it writes (`texture_storage_2d<rgba16float, write>` with `textureStore`), a list (`var<storage, read_write> sparks: array<Spark>;` with `arrayLength`) or a block of values (`var<uniform> params: Params;`). Every loop counts with a fixed bound; `var<workgroup>` and `atomic` numbers can't be used yet.
A compute shader may be GLSL instead, `shaders/<id>.glsl`, which the Studio checks as it saves, with the line of the GLSL in any error: a GLSL compute shader (`layout(local_size_x = 8, local_size_y = 8) in;`, `layout(binding = 0, rgba16f) uniform writeonly image2D height_out;` written with `imageStore`, `uniform sampler2D`s read with `texture` or `texelFetch`, loose `uniform float`s, and a `buffer` block holding one list as `Spark items[];`), or a step drawn pixel by pixel as ShaderToy's Buffer A or three.js's `GPUComputationRenderer` write one: `void mainImage(out vec4 fragColor, in vec2 fragCoord)`, or a `main()` setting `gl_FragColor` from `gl_FragCoord`, reading `iChannel0` to `iChannel3` (or its own `sampler2D`s, declared or not) and `iTime`, `iTimeDelta`, `iFrame`, `iResolution` or `resolution`, which the engine fills. A step's GLSL is a compute shader only where a compute's step names it (a screen effect otherwise), runs once for each pixel of the picture it writes, `fragColor`, and binds by name as any shader does: `"bind": {"fragColor": "trail", "iChannel0": "trail"}`. A step that reads and writes one picture reads what the step before left, as ShaderToy's buffers read their last frame, and an `image2D` read with `imageLoad` and written with `imageStore` reads it the same way (`<name>_in`). `barrier()` and `shared` memory can't be used, as in WGSL, and each pixel's run has the same limits on work and picture reads as a WGSL compute.
Then `compute/<id>.json` (or the `set_compute` edit) says what it keeps and runs: {"pictures": {"height": {"size": [512, 512], "format": "rgba16float", "repeat": true}}, "values": {"wind": [0.6, 0.2]}, "steps": [{"shader": "ocean_waves"}]}. A picture is 1 to 2048 pixels a side, in `rgba16float`, `rgba8unorm`, `r32float`, `rgba32float`; a list holds `length` items (up to 1048576) of `numbers` 4-byte numbers each (up to 64); a game holds at most 32 computes, of which a browser runs 8, a Mac or PC graphics chip all; past that, some may not run (the `shaders` guide). A shader's variable is bound to the picture or list of its name, with or without `_in`, `_out`, `_prev`, `_next` and the like: `height_in` reads the picture as the step before left it and `height_out` writes what the next step reads, so a step never reads what it is writing; a step's `bind` names any other. A step runs over what it writes (`over` picks one, `groups` gives `[x, y, z]` by hand) and `times` runs it up to 64 times in a row. The engine fills a values block's `time`, `delta` (or `dt`), `frame`, `resolution` and `camera_position`, and `values` gives the rest: scale every step of a simulation by `delta`, so it moves the same at any frame rate and however often it runs. A compute is one of the game's rules, as its scripts are: the request that writes or changes one names `rules` in `affects.parts`.
`run` is `frames` (every `every` frames, 1 to 600), `once` (on the first frame that draws a 3D scene) or `asked`; computes run on frames that draw a 3D scene. `budget_ms` (0.05 to 16, 2 unless set) is the graphics card time it may take a frame: over it, a compute may run less often, or not at all, with its plain look showing; the frame report says why. On a computer that can't keep up, computes may run less often. Leave it out while making the game, then `/tune` it: tune_game_settings, given a playtest run, tries a few budgets for each compute, of 0.25, 0.5, 1, 2, 4, 8 ms, over the run's route and keeps the smallest that still runs it at its own rate, which leaves a slower computer the most frame time (a dearer one it offers as a trade); `settings` naming `compute/<id>` tunes one alone (the `tune` guide).

## What reads it

What a compute works out is for drawing, unless it reads back to the game (below): no rule, script or save reads it, so the game plays the same with it on, off or broken, and a boat floats on the water's own physics (the `water physics` guide), never on a compute's waves. A screen effect reads a compute's picture the way it reads an object mask, as `uniform sampler2D <compute>_<picture>;` (`ocean_height`; 4 pictures by name at most): `texture` smooths across it from 0 to 1, (0, 0) being the compute's pixel (0, 0) at the bottom left, `texelFetch` reads one of its pixels, `textureSize` gives its own size, and it reads 0 before the compute first runs and while it is off. A read with `texture` counts as 4 of the 256 picture reads an effect may make a pixel, one with `texelFetch` as 1. A surface shader, on a material or as a water's `water_shader`, reads one the same way, 4 of its 16 reads a pixel, and a game's surface shaders read 4 such pictures in all; natively only: in a browser it reads 0, the plain look, and `own_shaders` says why.

## Reading one back to the game

A game played alone can hear a few numbers a compute works out, such as how much of a floor is still dirty, where a flow is strongest or what the water's height is under a list of spots, without the game ever waiting for the graphics card. Give the compute's file `read_back`: {"lists": {"left": {"length": 1, "numbers": 4}, "spots": {"length": 8, "numbers": 4}}, "steps": [{"shader": "count_dirt", "over": "left"}], "read_back": {"list": "left", "probes": "spots"}}. `list` is the compute's own list it reads back, at most 1024 numbers (its length times its numbers an item), and a game's computes read back at most 4096 numbers in all: sum a picture up into such a list in a step, as no picture is read straight back. `probes`, if given, is the list a script fills with spots to ask about, with `game.compute_probes("dirt", {x1, z1, x2, z2})`, which answers the batch's number; the compute's next run sees the newest batch. `every` reads every so many runs (1, every run, unless set). Only a game whose worlds all set `offline_only` may read back, as a reading comes from one computer's graphics card and an online game must play the same on every one: ask the person before turning it on, and until it is on the game's check names the compute and its scripts hear `no_compute`. A compute the game reads runs every time it is due, so a heavy one can lower the frame rate: keep it small, and run it less often with `every`. One over its `budget_ms` shows so in the frame report, and if it stops running the game hears `failed`.
A frame or two after a run, between two ticks, the game hears its reading: the `compute_read` event fires, its note the compute's id, and from then on `game.compute_reading("dirt")` answers the newest reading's numbers (a list), the tick it was heard on, the run it came from and the probe batch it answers, or nil before the first. When a reading is lost, `game.compute_error("dirt")` says why: `late` (it came back too slowly), `skipped` (readings came faster than the game could take them; read less often with `every`), `no_compute` (computes can't run here) or `failed` (the compute or its reading failed, or it was switched off); the game plays on. Write the game so a lost reading changes nothing much: keep the last one heard, and never stop on `no_compute`. A compute copied in from a plugin is heard only by that plugin's scripts. Every reading heard goes into the replay, so a replay plays the same on any computer, with any graphics card or none.
Without WebGPU, on the old browsers, a game that reads back refuses to start and says it needs WebGPU; with `"optional": true` in `read_back` it plays on there, hearing `no_compute`. A game that draws no 3D scene runs no computes, so its scripts hear `no_compute` too. A playtest runs no graphics card, so each compute that reads back hears `no_compute` once, as a run with no renderer does; to try the game with readings, give playtest_game `compute_readings`, each a compute's id with the `numbers` its list holds after a run (missing ones are 0) or the `error` the game hears instead, `at` the game second it is first heard (0 unless set) and `every` to hear it again so many seconds apart, until that compute's next one: [{"compute": "dirt", "numbers": [0.4], "at": 1, "every": 0.5}, {"compute": "dirt", "numbers": [0], "at": 6}]. The report says what stood in: check what the game did with each reading (the floor counted clean, the door opened), never the numbers a graphics card would read, and every replay of the run hears the same. take_game_screenshot and stills draw the computes too, and never feed what they read to the game.

## Particles from a list

A compute's list can be drawn as particles straight from the graphics card: up to 1048576 sparks, embers, raindrops, snowflakes or a swarm; if you know Unity's VFX Graph or Unreal's Niagara, this is the nearest thing. Give an object a `particle_emitter` recipe for the look and set its `particle_list` to the list's name (`embers.sparks`, or `embers_sparks`): each item is one particle, and the emitter starts none of its own. Write the compute first: a `particle_list` naming a list the game doesn't keep, or set without a `particle_emitter`, is refused.
The list's `points` say where in each item its parts begin, counting its numbers from 0: `place` (3 numbers, metres), `size` (1, metres across), `colour` (4: red, green, blue as linear light, then opacity), `age` and `life` (1 each, seconds), `velocity` (3, metres a second) and `turn` (1, degrees). Left out, an item's first 3 numbers are its place, the 4th its size and the next 4 its colour, as far as its items hold them. Each part an item holds is its own; the recipe gives the rest along its curves at the item's age over its life (`size`, `squash`, `transparency`, `colour`, `rotation` and `rot_speed`, the flipbook), so a spark holding its place, age, velocity and life shrinks, fades and reddens as the recipe says. An item older than its life, of no size or opacity, or holding a NaN, isn't drawn: a simulation ends a particle by ageing it past its life. An item with an age and no life lives as long as the recipe's `lifetime` draws for it. The recipe also gives the texture, `orientation` (`velocity_parallel` streaks a spark along its velocity), `light_emission`, `light_influence`, `brightness` and `z_offset`, and with `locked_to_part` the places are in the object's own place and turn, so one compute's sparks rise from wherever the fire stands; what launches particles (`rate`, `speed`, the shape) isn't read. Overlapping ones may draw in any order, and no shadows fall on them: glowing ones (`light_emission` 1) look the same in any order. In play a list is drawn from the frame after its compute first runs, never while it is off or on WebGL2 browsers, and the frame report's `particles.listed.not_drawn` says why; Medium and lower graphics draw fewer of them. take_game_screenshot runs the game's computes over the two seconds before its moment first, so sparks a compute moves show as they would part way through play. A game moves to format 87 when a list first names its `points`.
Worked sparks from a campfire, `shaders/embers.wgsl`:
```wgsl shaders/embers.wgsl
struct Spark { place: vec3f, age: f32, velocity: vec3f, life: f32 }
struct Params { delta: f32, time: f32 }
@group(0) @binding(0) var<uniform> params: Params;
@group(0) @binding(1) var<storage, read_write> sparks: array<Spark>;
fn hash(n: u32) -> f32 {
  var x = n * 747796405u + 2891336453u;
  x = ((x >> ((x >> 28u) + 4u)) ^ x) * 277803737u;
  return f32((x >> 22u) ^ x) / 4294967295.0;
}
@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) id: vec3u) {
  let i = id.x;
  if i >= arrayLength(&sparks) { return; }
  var s = sparks[i];
  s.age += params.delta;
  if s.age >= s.life {
    let n = i * 4u + u32(params.time * 60.0) * 7919u;
    s.place = vec3f(0.0, 0.2, 0.0);
    s.velocity = vec3f(hash(n) - 0.5, 1.5 + 2.0 * hash(n + 1u), hash(n + 2u) - 0.5);
    s.age = 0.0;
    s.life = 0.6 + hash(n + 3u);
  }
  s.velocity += vec3f(0.0, -2.5, 0.0) * params.delta;
  s.place += s.velocity * params.delta;
  sparks[i] = s;
}
```
A list starts at nothing, so every spark starts its first life on the first run. `compute/embers.json`: {"lists": {"sparks": {"length": 4096, "numbers": 8, "points": {"age": 3, "velocity": 4, "life": 7}}}, "steps": [{"shader": "embers"}]}. Its recipe, `embers` with set_particle_emitter: {"size": [[0, 0.06], [1, 0]], "colour": [[0, "#ffd890ff"], [1, "#ff3a0aff"]], "light_emission": 1, "orientation": "velocity_parallel", "locked_to_part": true}; then an object at the fire with `particle_emitter` `embers` and `particle_list` `embers.sparks`: an object starts one recipe, so not the flames' own, and a copy made in play doesn't yet bring the objects its original holds, so spawn it beside the flames.

## Moving water by one

A water's `water_lift` names a picture (`ocean_height`) whose red moves its surface up by that many metres (below 0, down) over its own waves, so a compute's swell or ripples shape the water and not only its light: its depth, shadows and reflections follow. It is laid as `vWorldPosition.xz / water_lift_size` reads it (64 m a copy unless set), and with `water_lift_sideways` its green and blue push the surface along x and z too, as a choppy sea's crests lean. It never moves more than `water_lift_reach` metres (2 unless set). `water_lift_shortest` is its shortest wave (an eighth of the size unless set): give the picture's real one, as a longer number can let far water shimmer. Write the height in metres round 0, so a compute that hasn't run moves nothing, and keep it small where boats are: they float on the water's own waves. It moves water on the full look, on computers and in WebGPU browsers alike; on the simple look (WebGL2 browsers and some older computers), before its compute first runs or with it off, the water keeps its own shape, and the frame report's `water` says why.

## A worked ocean

A worked ocean, every frame, coming round at its edges so it tiles. `shaders/ocean_waves.wgsl`:
```wgsl shaders/ocean_waves.wgsl
struct Params { time: f32, wind: vec2f }
@group(0) @binding(0) var<uniform> params: Params;
@group(0) @binding(1) var height: texture_storage_2d<rgba16float, write>;
fn wave(k: vec2f, p: vec2f, t: f32) -> vec3f {
  let phase = dot(k, p) - t * sqrt(9.8 * length(k) * 6.2831853 / 48.0);
  return vec3f(sin(phase), k * cos(phase)) / dot(k, k);
}
@compute @workgroup_size(8, 8)
fn main(@builtin(global_invocation_id) id: vec3u) {
  let p = (vec2f(id.xy) + 0.5) / vec2f(textureDimensions(height)) * 6.2831853;
  let t = params.time;
  let w = wave(vec2f(1.0, 0.0), p, t) + wave(vec2f(1.0, 2.0), p, t) + wave(vec2f(-2.0, 1.0), p, t) + wave(vec2f(3.0, 1.0), p, t);
  textureStore(height, vec2i(id.xy), vec4f(0.5 + 0.4 * w.x * length(params.wind), 0.5 + 0.2 * w.yz, 1.0));
}
```
Whole-number wave directions (`vec2f(1.0, 2.0)`) keep it seamless, and each wave runs at deep water's own speed for its length on a 48 m tile. `compute/ocean.json`: {"pictures": {"height": {"size": [256, 256], "repeat": true}}, "values": {"wind": [0.6, 0.2]}, "run": "frames", "steps": [{"shader": "ocean_waves"}]}. The sea's `water_shader`, `shaders/ocean_surface.glsl`:
```glsl shaders/ocean_surface.glsl
uniform sampler2D ocean_height;
varying vec3 vWorldPosition;
void main() {
  vec4 o = texture2D(ocean_height, vWorldPosition.xz / 48.0);
  if (o.a > 0.5) {
    csm_DiffuseColor.rgb *= mix(0.6, 1.3, o.r);
    cashel_foam = max(cashel_foam, smoothstep(0.82, 0.95, o.r));
  }
}
```
It reads the height at the world's place, 48 metres to a tile, darkening the troughs, lifting the crests and foaming their tops, and while the compute is off (`o.a` is 0) leaves the engine's own look; a toon or pixel-art sea steps `o.r` with `floor` instead. Keep the engine's own water under it: the waves the sea is drawn with are the compute's, but a boat floats and swimmers swim on the water's own physics. Each write of a shader or a compute's file says at once whether every compute can run and why not; one that can't is kept, and what reads it shows its plain look. The frame report's `own_shaders` lists each compute's `run_ms`, `frame_ms`, `every` and `bytes`: measure frames with and without it.
