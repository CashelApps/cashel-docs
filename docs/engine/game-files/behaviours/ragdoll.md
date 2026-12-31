---
title: "Ragdoll (ragdoll)"
description: "Lets a 3D character go limp into physics when it runs out of health or a heavy hit lands, its arms, legs and head folding and falling on their own from its model's bones, then brings it back to its feet."
part: "game-files"
slug: "game-files/behaviours/ragdoll"
order: 471
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Ragdoll (ragdoll)

Lets a 3D character go limp into physics when it runs out of health or a heavy hit lands, its arms, legs and head folding and falling on their own from its model's bones, then brings it back to its feet. It goes limp on its own object, keeping its player, its speed and what is joined to it, so a script can unjoin a skier's skis or a rider's board as it crashes. Its body must be a character's: one the game moves ("kinematic"), or a moving one ("dynamic", as a skier, a sledge rider or a rolling player is) kept upright by `lock_rotations`, as a walker's moving body is unless it says otherwise; a moving body free to turn tumbles already and is left as it is. A dynamic one is physics' again once it is back on its feet; until then a script leaves its speed alone. Give its health "stays" when out, and lives a wait before coming back, to see it fall.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `body` | Limbs kept in | one of `looks`, `game` | `"looks"` |  | `looks` moves its limbs on each screen alone, held to its one body, so the game plays, saves and rewinds the same with them. `game` makes them part of the game: saved, sent, replayed and rolled back, pushed where shots strike and bumped by other bodies, for a body that must block a door. It costs more each tick. |
| `death_fall` | Goes down for good by | one of `physics`, `clip` | `"physics"` |  | How it lies down out of health, with `on_death` on: one way, never both, so it never turns over twice. `physics` throws its body down as a heavy hit does, its limbs folding where they land, and plays its fall clip. `clip` keeps its body standing where it fell and plays its own clip of lying down: the first it has of `death`, `die`, `dead`, `ragdoll` and `knocked_down`, or one its `clip_roles` names `death` or `limp`, and a keyframe clip only if it ends and its `fill` is `forwards`, so it holds its last pose. It lies the same way every time with no limbs or tumbling to work out, but its body stays a standing capsule there, upright over the model lying in it: walkers bump into it and a fired or thrown copy (an arrow, a grenade) stops on it, though a gun's instant shot passes through it, as through any body out of health. A move graph plays that clip itself, from a state it enters on `ragdoll.down`. With no such clip, or thrown down already by a heavy hit, it goes down by physics. |
| `fall_clip` | Fall clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip it plays while physics has it limp, from going down until it is back on its feet. Empty, or one its model lacks, plays the first its model has of `fall` and `falling`. Physics lays its body down, so a clip that lays a body down itself (`death`, `die`, `dead`, `ragdoll`, `knocked_down`, or one its `clip_roles` names `death` or `limp`) never plays then, or the body would turn over twice: `death_fall` `clip` plays one instead, out of health. A move graph chooses its own clips instead. |
| `floppiness` | Floppiness | number, 0 to 1 | `0.6` | yes | How freely its joints swing while limp: 0 stiff, 1 loose as a rag doll. |
| `freeze_after` | Freeze after | number, 0 to 60 | `2.0` |  | How long its limbs lie still before they freeze into their pose and cost nothing more, in seconds; 0 keeps them moving. |
| `get_up_time` | Time getting up | number, 0 to 10 | `0.5` | yes | How long it takes to get back on its feet, in seconds. |
| `heavy_hit` | Heavy hit | whole number, 0 to 9999 | `0` |  | A weapon shot dealing at least this much damage before armour knocks it limp for a moment. Pellets hitting this body in one shot add together. 0 never does. |
| `kind` | Falls as | one of `limp`, `one_body` | `"limp"` |  | `limp` folds at its hips, knees, elbows and neck, a part for each main bone of its model, whatever its skeleton: a person, an animal or a toy. `one_body` tips over in one piece playing its fall clip, as a statue or a stiff toy does. |
| `limp_time` | Time limp | number, 0 to 60 | `1.5` |  | How long a heavy hit leaves it limp before it starts getting up, in seconds. |
| `on_death` | Limp when out of health | yes or no | `true` |  | It goes limp and stays down while it is out of health. |
| `push` | Push | number, 0 to 100 | `3.0` |  | How hard a hit that knocks it limp throws it, in metres a second, on top of the weapon's own knockback. |
| `weight` | Weight | number, 0.25 to 4 | `1.0` |  | How heavy its limbs are against a person of its size: what it weighs when it lands on another, or a car meets it. |
| `without_fall_clip` | Without a fall clip | one of `hold`, `rest` | `"hold"` |  | What it shows while limp when its model has no fall clip: `hold` keeps the frame it went down on, and `rest` fades to its model's rest pose. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `ragdoll.limp` | keeps it; the object must carry it | its own object | Counts down until it is back on its feet. |
| `ragdoll.down` | keeps it; the object must carry it | its own object | Whether it is down, out of health. |
| `health.points` | reads it when carried | its own object | Goes limp when its health runs out. |
