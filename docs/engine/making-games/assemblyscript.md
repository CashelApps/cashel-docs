---
title: "AssemblyScript"
description: "AssemblyScript is a language much like TypeScript that a script may use instead of Luau."
part: "making-games"
slug: "making-games/assemblyscript"
order: 22
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AssemblyScript

AssemblyScript is a language much like TypeScript that a script may use instead of Luau. This guide gives its rules and the classes it can use. Read it when a script does heavy work or when you would rather write TypeScript.

AssemblyScript scripts: a script may be AssemblyScript, a TypeScript-like language, instead of Luau: a file `scripts/<id>.ts`, attached with `use_script` or named by a rule as a Luau script is, with modules it shares in `modules/<Name>.ts`. Write it with write_game_file or edit_game_file: the Studio compiles every AssemblyScript script the change leaves out of date with AssemblyScript 0.28.20 and saves the source, or saves nothing and answers with the compiler's message, file and line. A script imports the game's door as `import { game } from "../game"` and a module as `import { City } from "../modules/City"`; a module imports another as `"./Luau"`. Nothing else can be imported. Write a module before the scripts that use it, as a script can't compile against a module that isn't written yet. Compiled code is the Studio's own: no file holds it, and a problem about it is fixed by saving the script again. A script is load-checked as part of a finished scene that uses it; until then its write says it was not load-checked. Guides for scripts: `physics` (pushes, joints, anchors, gravity, collision groups and how hard things hit), `object data` (a game's own data on objects and models' glTF extras), `data assets` (a game's own kinds of data its scripts read by name: weapons, items, enemies, quests), `script speed` (measuring scripts and making a slow one faster), `show box` (swinging capes and hair after the animation, one-frame pieces and sounds, on the drawing computer only), `connectors` (a game reading and changing the person's live data through their connectors as it plays), `live inputs` (microphone, clock, phone tilt or webcam in a game played alone), `scenes` (a game of several stages: changing between a menu, levels and an end screen), `live settings` (a script changing an object's settings, model or material in play: power-ups, upgrades, harder waves), `regions` (far places in one game, each played from its own middle, and crossing between them: orbits, planets, caves); read one before using what it covers. Export `on_before_step`, `on_after_step` or `on_show` with `(dt: f64)` for a rule, or `(count: u32, dt: f64)` for an object's script. Read that group's handles with `game.hook_objects(count)`. The `physics` guide also lists the door's functions for pushing and joining bodies, and says when each step hook runs and what it may change. `on_show` can read the game and change how it looks and sounds for this player.

# The game API in AssemblyScript

`game.ts` gives an AssemblyScript game script Luau's `game` functions, version 258: the same names, the same arguments in the same order and the same results, so a script does in one language what it does in the other. Each function's doc comment in `game.ts` says what it does.

```ts
import { game } from "../game";

export function on_tick(self: u32, dt: f64): void {
  const p = game.position_xyz(self);
  if (game.number(self, "knock.down") > 0) return;
  game.set_position_xyz(self, p.x, p.y + dt, p.z);
}
```

## Rules

- **Hooks.** Export what the Luau script would define. An object's script: `on_tick(self: u32, dt: f64)`, `on_touch(self: u32, other: u32)`, `on_event(self: u32, source: u32)`. A rule: `on_tick(dt: f64)`, `on_touch(a: u32, b: u32)`, `on_event(source: u32, target: u32)`, `on_start()`. A Luau connection becomes its hook: `Touched` is `on_touch`, and `Heartbeat` and bound actions run in `on_tick`. A `ClickDetector` click is read in `on_tick` with `game.pick`, as a Luau script reads it, unless the object's `clickable` setting is on: then the engine raises `clicked` on it, heard in `on_event` with the clicking player's character as its source and the button as its note. A Luau script hears it the same way, in its `on_event`.
- **Step and show hooks (API 168).** Export `on_before_step`, `on_after_step` or `on_show` with `(dt: f64)` for a rule, or `(count: u32, dt: f64)` for an object's script. Pass `count` to `game.hook_objects(count)` to get the ordered `u32[]` for this call. The step hooks share Luau's physics rules and budget. `on_show` runs each frame and only changes this player's picture or sound.
- **Scene hooks (API 226).** A rule may export `on_scene_exit` and `on_scene_enter`, with no parameters: `game.scene_to()` says where the game goes, and `game.scene_from()` and `game.scene_carry()` where it came from and what that scene handed over.
- **Objects are `u32`**, as are the objects in a list: handles count up from 0. Test for no object with `== game.NONE`, never `< 0` or `> 0`. A spawned copy is an `f64`, as in Luau (a number below 0): keep it as one, never `<u32>`. So is a body `join` or a body's `set_` function takes: an object's handle or a copy.
- **Nil.** `game.NONE` (`u32.MAX_VALUE`, the same bits as -1) is no object, -1 no whole number, NaN no number, and null no text, list or class. Leave an optional argument out, or pass the same.
- **Several results** come back as a class whose fields are Luau's names for them: `Vec2` (x, y), `Vec3` (x, y, z), `Quat` (x, y, z, w), or one named after the function. When every result can be nil, the function gives null for Luau's nil, and a field that is nil reads `NONE`, -1, NaN, false or "".
- **Values.** Luau's `get`, `set` and `set_copy` are split by what the field holds: `number`, `flag` (true or false), `text` (an option) and `vector` read it, `set_number`, `set_flag`, `set_text` and `set_vector` change it, and `set_copy_…` set a copy's. One used on a field holding something else stops the script and names the right one.
- **Many objects in one call.** `get_many` and `set_many` are split the same way: `get_many_numbers`, `get_many_flags`, `get_many_texts` and `get_many_vectors` (the xs and the ys) read a field of each object in a list, and `set_many_numbers`, `set_many_flags`, `set_many_texts` and `set_many_vectors` change it; `set_many_vector3s` and `set_many_colours` change a 3D vector's or a colour's, as Luau's `set_many_values` does. Every list these, `set_positions` and `set_velocities` take holds a value for each object, in the objects' order: where Luau takes one value for all of them, give it for each. A `zs` left out is null.
- **`bone(object, bone)`** takes a bone's place, a whole number, or its name.
- **Events.** In `on_event`, `game.event_name()` is the event's name and `game.event_note()` its note.
- **`log(text)`** takes one text: build the line first.
- **Numbers as Luau has them.** Every number is an f64. Luau's `a % b` is `a - Math.floor(a / b) * b`, `a // b` is `Math.floor(a / b)`, `x ^ 2` is `x * x`, and a Luau list counts from 1. A `Vector3` keeps 32-bit floats: `Vector3.new(0, 1.4, 0).Y` is `<f64><f32>1.4`.
- **Nothing lasts between calls.** Keep what must last in a field.
- **AssemblyScript 0.28.20 can't read a call after `<` whose name is `get`, `set`, `type`, `from`, `of`, `is`, `as` or another such word** (`a < o.get(1)`): flip the comparison or read the value into a local first. No `game` function has such a name.

## Classes

- `Ending`: result: string, seconds: f64, says: string, goals_met: i32, goals: i32
- `Moments`: kept: i32, shown: i32
- `PackItem`: item: string, count: i32, uses_left: i32, worn_on: string
- `Vec2`: x: f64, y: f64
- `EventHit`: by: u32, x: f64, y: f64, z: f64, nx: f64, ny: f64, nz: f64
- `EventShot`: ox: f64, oy: f64, oz: f64, dx: f64, dy: f64, dz: f64
- `TouchHit`: speed: f64, x: f64, y: f64, z: f64
- `ComputeReading`: numbers: f64[], tick: f64, run: f64, batch: f64
- `Sound`: playing: bool, paused: bool, looped: bool, volume: f64, speed: f64, time: f64, length: f64, near: f64, far: f64, sound: string, kept: bool, gone: bool
- `Look`: x: i32, y: i32
- `Vec3`: x: f64, y: f64, z: f64
- `Quat`: x: f64, y: f64, z: f64, w: f64
- `FindPath`: status: string, points: Vec3[]
- `CastRay`: object: u32, x: f64, y: f64, z: f64, nx: f64, ny: f64, nz: f64, distance: f64
- `Track`: playing: bool, looped: bool, time: f64, length: f64, speed: f64, weight: f64, target: f64, engine: bool
- `Bone`: place: i32, parent: i32, name: string, x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64
- `Ik`: type: string, chain_root: string, end_effector: string, weight: f64, smooth_time: f64, enabled: bool, priority: i32, on: u32, x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64, bone: string
- `Colour`: red: f64, green: f64, blue: f64, transparency: f64
- `Light`: red: f64, green: f64, blue: f64, brightness: f64
- `Highlight`: on: bool, fill_red: f64, fill_green: f64, fill_blue: f64, fill_transparency: f64, outline_red: f64, outline_green: f64, outline_blue: f64, outline_transparency: f64, occluded: bool
- `Tint`: red: f64, green: f64, blue: f64
- `Emitter`: on: bool, rate: f64
- `Lighting`: value: f64, green: f64, blue: f64
- `Water`: red: f64, green: f64, blue: f64, transparency: f64, wave_size: f64, wave_speed: f64, foam: f64, foam_depth: f64
- `WaterAt`: height: f64, flow_x: f64, flow_z: f64, object: u32
- `GrowBranches`: points: Vec3[], parents: f64[], radii: f64[], tips: f64[], fingerprint: string
- `RegionOf`: name: string, x: f64, y: f64, z: f64
- `CrossGroup`: objects: u32[], refused: string | null
- `Pointer`: x: f64, y: f64, width: f64, held: i32, pressed: i32, released: i32, moved: bool
- `Pick`: object: u32, x: f64, y: f64, z: f64, from_x: f64, from_y: f64, from_z: f64, direction_x: f64, direction_y: f64, direction_z: f64, distance: f64
- `DigBlock`: columns: i32, volume: f64, x: f64, y: f64, z: f64, nx: f64, ny: f64, nz: f64, material: string | null, pieces: bool
- `Dig`: materials: string, volume: f64, x: f64, y: f64, z: f64, nx: f64, ny: f64, nz: f64, material: string | null, pieces: bool, columns: i32
- `GroundAt`: material: string, depth: f64
- `FindGround`: x: f64, y: f64, z: f64, material: string, distance: f64
- `TerrainAt`: height: f64, slope: f64, material: string, nx: f64, ny: f64, nz: f64, terrain: u32
- `TerrainRange`: low: f64, high: f64, steepest: f64, materials: i32
- `TerrainWater`: wetness: f64, water_distance: f64, water_depth: f64
- `TerrainColour`: r: f64, g: f64, b: f64
- `CutGrass`: cells: f64, grows: bool, full: bool
- `GrassCutShare`: share: f64, cells: f64
- `PickGrass`: x: f64, y: f64, z: f64, height: f64, width: f64, facing: f64, r: f64, g: f64, b: f64
- `FindScenery`: id: string, kind: string, x: f64, y: f64, z: f64
- `TakeScenery`: kind: string, x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64, sx: f64, sy: f64, sz: f64
- `SlideAt`: depth: f64, speed: f64, material: string
- `Effect`: seconds: f64, stacks: i32
- `FindSpot`: found: string, x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64, on: u32
- `CastRayMaterial`: object: u32, x: f64, y: f64, z: f64, nx: f64, ny: f64, nz: f64, distance: f64, material: string
- `CameraCframe`: x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64
- `Positions`: xs: f64[], ys: f64[], zs: f64[]
- `Nearest`: object: u32, distance: f64
- `VideoFrame`: playing: bool, looped: bool, volume: f64, time: f64, length: f64, video: string, width: i32, height: i32, gone: bool
- `UserData`: part: string, next: i32, more: bool
- `Doing`: plan: string, step: string, using: u32
- `CrowdCount`: count: i32, most: i32
- `CrowdNear`: crowd: u32, person: i32, x: f64, y: f64, z: f64
- `CrowdPerson`: x: f64, y: f64, z: f64, turn: f64, doing: string, kind: string, size: f64, red: f64, green: f64, blue: f64
- `WaterPhysics`: mode: string, thickness: f64, bounce: f64, wave_reach: f64, push: f64, splash_size: f64, cell_size: f64
- `WhiteWater`: spray: f64, foam_life: f64, kinds: string
- `NextBreakingWave`: seconds: f64, x: f64, y: f64, z: f64, height: f64, kind: string
- `Reacting`: word: string, at: u32, strength: f64
- `OrderOf`: order: string, state: string, target: u32, by: u32
- `DemandOf`: what: string, from: u32, force: string, answer: string, since: f64
- `LaneAt`: lane: i32, along: f64, across: f64
- `Lane`: id: string, length: f64, speed_limit: f64, width: f64, surface: string, uses: string, control: string, next: f64[], road: string
- `LanePoint`: x: f64, y: f64, z: f64, dx: f64, dy: f64, dz: f64
- `LaneAhead`: points: Vec3[], lanes: f64[], end_lane: i32, end_along: f64
- `LaneRoute`: points: Vec3[], lanes: f64[], length: f64
- `LaneLight`: light: string, seconds: f64
- `StreetAt`: name: string, street_class: string, length: f64, width: f64, open: bool, points: Vec3[]
- `PlanStreet`: ok: bool, length: f64, points: Vec3[], code: string | null, why: string | null
- `LayStreet`: ok: bool, name: string | null, code: string | null, why: string | null
- `RemoveStreet`: ok: bool, code: string | null, why: string | null
- `Point`: x: f64, y: f64, z: f64, qx: f64, qy: f64, qz: f64, qw: f64, bone: i32
- `Holder`: holder: u32, point: string, hand: string
- `LookedAt`: degrees: f64, metres: f64
- `BrainDials`: skill: f64, lead: f64, mistakes: f64, reaction: f64
- `Sounds`: names: string[], left: i32
- `FindBuildings`: names: string[], places: Vec3[], copies: bool[]
- `FindPathFor`: status: string, points: Vec3[], ways: string[]
- `GetManyVectors`: xs: f64[], ys: f64[]
- `FieldColour`: red: f64, green: f64, blue: f64, opacity: f64

Each other function, beside its Luau twin, is in the `assemblyscript functions` guide.
