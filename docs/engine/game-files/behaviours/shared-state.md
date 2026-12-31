---
title: "Shared state"
description: "A game needn't declare these: putting a behaviour on an object brings the state it keeps, declared as below and carried by that object."
part: "game-files"
slug: "game-files/behaviours/shared-state"
order: 495
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Shared state

A game needn't declare these: putting a behaviour on an object brings
the state it keeps, declared as below and carried by that object.
A declaration is optional, written with a `declare_state` edit,
and an object carries a component with `state <component>` under it. Every field in the tables below is a
whole number or yes or no, counted in ticks where it is a time, so every
player and every save agree on it. A game's own declared state may also
hold text, a colour, or a number or vector kept to a step (see Field kinds
in the game files).

| Component | Field | Name | Kind | Default |
|---|---|---|---|---|
| `aim` (Aim) | `blocked` | Shot blocked | yes or no | `false` |
| `aim` (Aim) | `spread` | Shot spread | whole number, 0 to 4500 | `0` |
| `aiming` (Aim pose) | `follow` | Body follows its look | whole number, 0 to 100 | `100` |
| `build` (Building piece) | `placed` | Placed in play | yes or no | `false` |
| `build` (Building piece) | `owner` | Built by player | whole number, 0 to 65535 | `0` |
| `build` (Building piece) | `across` | Cell across | whole number, -1000000 to 1000000 | `0` |
| `build` (Building piece) | `along` | Cell along | whole number, -1000000 to 1000000 | `0` |
| `build` (Building piece) | `storey` | Storey | whole number, 0 to 63 | `0` |
| `build` (Building piece) | `place` | Place in its cell | whole number, 0 to 4 | `0` |
| `build` (Building piece) | `ground_mm` | Ground floor height, mm | whole number, -10000000 to 10000000 | `0` |
| `build` (Building piece) | `support` | How well held up | whole number, 0 to 100 | `0` |
| `build` (Building piece) | `fallen` | Time since it fell | whole number, 0 to 1000000 | `0` |
| `build` (Building piece) | `raft` | Raft it is part of | whole number, 0 to 2147483647 | `0` |
| `build` (Building piece) | `preview_for` | Preview for player | whole number, 0 to 65535 | `0` |
| `build` (Building piece) | `unpaid` | Still to be paid for | whole number, 0 to 10000 | `0` |
| `build_tool` (Building tool) | `choice` | Piece chosen | whole number, 0 to 6 | `0` |
| `build_tool` (Building tool) | `refused` | Why the last piece was refused | whole number, 0 to 20 | `0` |
| `build_tool` (Building tool) | `placed` | Pieces placed | whole number, 0 to 1000000 | `0` |
| `build_tool` (Building tool) | `away` | Put away | yes or no | `false` |
| `build_tool` (Building tool) | `asked` | Preview asked for | yes or no | `false` |
| `character` (Character movement) | `vx` | Speed across, in mm/s | whole number, -1000000 to 1000000 | `0` |
| `character` (Character movement) | `vy` | Speed up, in mm/s | whole number, -1000000 to 1000000 | `0` |
| `character` (Character movement) | `vz` | Speed along, in mm/s | whole number, -1000000 to 1000000 | `0` |
| `character` (Character movement) | `grounded` | On the ground | yes or no | `false` |
| `character` (Character movement) | `grace` | Ledge grace left | whole number, 0 to 255 | `0` |
| `character` (Character movement) | `waiting` | Jump press waiting | whole number, 0 to 255 | `0` |
| `dashboard` (Dashboard) | `speed` | Speed (km/h) | whole number, 0 to 10000 | `0` |
| `dashboard` (Dashboard) | `speed_mph` | Speed (mph) | whole number, 0 to 10000 | `0` |
| `dashboard` (Dashboard) | `throttle` | Throttle | whole number, 0 to 100 | `0` |
| `dashboard` (Dashboard) | `brake` | Brake | whole number, 0 to 100 | `0` |
| `dashboard` (Dashboard) | `clutch` | Clutch | whole number, 0 to 100 | `0` |
| `dashboard` (Dashboard) | `steer` | Steering | whole number, -100 to 100 | `0` |
| `dashboard` (Dashboard) | `handbrake` | Handbrake on | yes or no | `false` |
| `dashboard` (Dashboard) | `reversing` | Reversing | yes or no | `false` |
| `dashboard` (Dashboard) | `rpm` | Engine speed (rpm) | whole number, 0 to 100000 | `0` |
| `dashboard` (Dashboard) | `gear` | Gear | whole number, -1 to 10 | `1` |
| `dashboard` (Dashboard) | `fuel` | Fuel left | whole number, 0 to 100 | `100` |
| `dashboard` (Dashboard) | `abs` | Anti-lock brakes working | yes or no | `false` |
| `dashboard` (Dashboard) | `traction` | Traction control working | yes or no | `false` |
| `dashboard` (Dashboard) | `stability` | Stability control working | yes or no | `false` |
| `dashboard` (Dashboard) | `boost` | Boost left | whole number, 0 to 100 | `0` |
| `dashboard` (Dashboard) | `boosting` | Boost firing | yes or no | `false` |
| `dashboard` (Dashboard) | `turbo` | Turbo boost (kPa) | whole number, 0 to 1000 | `0` |
| `creature` (Creature) | `mood` | Doing | whole number, 0 to 13 | `0` |
| `creature` (Creature) | `timer` | Time doing it | whole number, 0 to 10000000 | `0` |
| `creature` (Creature) | `target` | Watching | whole number, 0 to 2147483647 | `0` |
| `creature` (Creature) | `goal_x` | Heading to, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `goal_y` | Heading to, up | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `goal_z` | Heading to, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `home_x` | Home, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `home_y` | Home, up | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `home_z` | Home, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `homed` | Has a home | yes or no | `false` |
| `creature` (Creature) | `unseen` | Time since its quarry was seen | whole number, 0 to 1000000 | `0` |
| `creature` (Creature) | `cooldown` | Time until it can attack | whole number, -1000000 to 1000000 | `0` |
| `creature` (Creature) | `hunger` | Hunger | whole number, 0 to 100 | `0` |
| `creature` (Creature) | `thirst` | Thirst | whole number, 0 to 100 | `0` |
| `creature` (Creature) | `felt` | Health it last felt | whole number, 0 to 1000000000 | `0` |
| `creature` (Creature) | `foe` | Who hurt it | whole number, 0 to 2147483647 | `0` |
| `creature` (Creature) | `foe_age` | Time since it was hurt | whole number, 0 to 100000000 | `0` |
| `creature` (Creature) | `danger_x` | Danger met, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `danger_z` | Danger met, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `danger_age` | Time since it met danger | whole number, 0 to 100000000 | `0` |
| `creature` (Creature) | `knows` | Places it knows | whole number, 0 to 15 | `0` |
| `creature` (Creature) | `water_x` | Water, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `water_z` | Water, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `food_x` | Food, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `food_z` | Food, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `search_x` | Searching round, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `search_z` | Searching round, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `searched` | Places searched | whole number, 0 to 100 | `0` |
| `creature` (Creature) | `stuck` | Time stuck | whole number, 0 to 1000000 | `0` |
| `creature` (Creature) | `order` | Order | whole number, 0 to 5 | `0` |
| `creature` (Creature) | `order_x` | Order's place, across | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `order_z` | Order's place, along | whole number, -200000000 to 200000000 | `0` |
| `creature` (Creature) | `order_target` | Order's object | whole number, 0 to 2147483647 | `0` |
| `crafting` (Crafting) | `making` | Making | whole number, 0 to 2147483647 | `0` |
| `crafting` (Crafting) | `ticks` | Time making | whole number, 0 to 100000000 | `0` |
| `workbench` (Workbench) | `ready` | Can make now | whole number, 0 to 2147483647 | `0` |
| `air_jumps` (Air jumps) | `used` | Air jumps used | whole number, 0 to 9 | `0` |
| `fine_speed` (Fine speed) | `up` | Speed up, in nm/s | whole number, -1000000000000 to 1000000000000 | `0` |
| `crouch` (Crouching) | `low` | Body lowered | yes or no | `false` |
| `crouch` (Crouching) | `on` | Crouch switched on | yes or no | `false` |
| `crouch` (Crouching) | `drop` | Body lowering | whole number, 0 to 10000 | `0` |
| `crouch` (Crouching) | `stand` | Standing height | whole number, 0 to 100000 | `0` |
| `armour` (Armour) | `points` | Armour | whole number, 0 to 9999 | `0` |
| `checkpoint` (Checkpoints) | `order` | Last checkpoint in order | whole number, 0 to 999 | `0` |
| `checkpoint` (Checkpoints) | `lap` | Laps done | whole number, 0 to 999 | `0` |
| `checkpoint` (Checkpoints) | `reached` | Checkpoints reached | whole number, 0 to 2147483647 | `0` |
| `combat` (Hits taken) | `hit_by` | Last hit by | whole number, 0 to 2147483647 | `0` |
| `combat` (Hits taken) | `last_hit` | Last hit's damage | whole number, 0 to 99999 | `0` |
| `combat` (Hits taken) | `zone` | Part last hit | whole number, 0 to 3 | `0` |
| `controls` (Controls) | `off` | Controls off | yes or no | `false` |
| `controls` (Controls) | `off_until` | Controls off until | whole number, 0 to 4294967295 | `0` |
| `controls` (Controls) | `stunned` | Stunned | yes or no | `false` |
| `controls` (Controls) | `held` | Held still | yes or no | `false` |
| `crime` (Crime) | `driver` | Driven by | whole number, 0 to 4294967295 | `0` |
| `crime` (Crime) | `by` | Done by | whole number, 0 to 4294967295 | `0` |
| `beat` (Story beat) | `at` | Story beat | whole number, 0 to 2147483647 | `0` |
| `beat` (Story beat) | `since` | Beat started at | whole number, 0 to 2147483647 | `0` |
| `beat` (Story beat) | `was` | Beat before | whole number, 0 to 2147483647 | `0` |
| `beat` (Story beat) | `told` | Beat told | yes or no | `false` |
| `beat` (Story beat) | `greets` | Speaks first | yes or no | `false` |
| `dialogue` (Dialogue) | `line` | Line showing | whole number, 0 to 12 | `0` |
| `director` (Director) | `off` | Held quiet | yes or no | `false` |
| `director` (Director) | `next_at` | Next try at | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `started` | Situations started | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `turn` | Tries made | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `run_1` | Situation 1 | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `since_1` | Situation 1 since | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `away_1` | Situation 1 left alone | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `x_1` | Situation 1 x | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `y_1` | Situation 1 y | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `z_1` | Situation 1 z | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `run_2` | Situation 2 | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `since_2` | Situation 2 since | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `away_2` | Situation 2 left alone | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `x_2` | Situation 2 x | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `y_2` | Situation 2 y | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `z_2` | Situation 2 z | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `run_3` | Situation 3 | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `since_3` | Situation 3 since | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `away_3` | Situation 3 left alone | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `x_3` | Situation 3 x | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `y_3` | Situation 3 y | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `z_3` | Situation 3 z | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `run_4` | Situation 4 | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `since_4` | Situation 4 since | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `away_4` | Situation 4 left alone | whole number, 0 to 2147483647 | `0` |
| `director` (Director) | `x_4` | Situation 4 x | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `y_4` | Situation 4 y | whole number, -100000000 to 100000000 | `0` |
| `director` (Director) | `z_4` | Situation 4 z | whole number, -100000000 to 100000000 | `0` |
| `enemy` (Enemy movement) | `direction` | Walking direction | whole number, -1 to 1 | `1` |
| `enemy` (Enemy movement) | `walked` | Time walked this way | whole number, 0 to 1000000 | `0` |
| `facing` (Facing) | `x` | Facing across | whole number, -1 to 1 | `1` |
| `facing` (Facing) | `y` | Facing up or down | whole number, -1 to 1 | `0` |
| `follow_camera` (Third-person camera) | `arm` | Distance now | whole number, 0 to 1000000 | `0` |
| `follow_camera` (Third-person camera) | `inside` | Through the eyes | yes or no | `false` |
| `follow_lag` (Third-person camera's lag) | `x` | Behind across | whole number, -10000000 to 10000000 | `0` |
| `follow_lag` (Third-person camera's lag) | `y` | Behind in height | whole number, -10000000 to 10000000 | `0` |
| `follow_lag` (Third-person camera's lag) | `z` | Behind along | whole number, -10000000 to 10000000 | `0` |
| `follow_roads` (Following roads) | `on` | Road or lane followed | whole number, -1000000 to 1000000 | `0` |
| `follow_roads` (Following roads) | `along` | How far along it | whole number, 0 to 2000000000000 | `0` |
| `follow_roads` (Following roads) | `speed` | Speed now | whole number, 0 to 1000000000 | `0` |
| `follow_roads` (Following roads) | `way` | Which way along | whole number, -1 to 1 | `1` |
| `follow_roads` (Following roads) | `turns` | Ways chosen | whole number, 0 to 2000000000 | `0` |
| `follow_shoulder` (Third-person camera shoulder) | `out` | Shoulder now | whole number, 0 to 1000000 | `0` |
| `follow_shoulder` (Third-person camera shoulder) | `heading` | Arm heading | whole number, -18000 to 18000 | `0` |
| `follow_shoulder` (Third-person camera shoulder) | `tilt` | Arm tilt | whole number, -9000 to 9000 | `0` |
| `gather` (Gathering) | `work` | Work done | whole number, 0 to 100000 | `0` |
| `gather` (Gathering) | `taken` | Times gathered | whole number, 0 to 2000000000 | `0` |
| `gather` (Gathering) | `regrow` | Time to grow back | whole number, 0 to 100000000 | `0` |
| `health` (Health) | `points` | Health | whole number, 0 to 999 | `3` |
| `health` (Health) | `safe` | Time left unhurtable | whole number, 0 to 7200 | `0` |
| `heat` (Heat) | `fuel` | Seconds left to burn | whole number, 0 to 604800 | `0` |
| `hot` (Hot things) | `heat` | Heat, °C | whole number, -100 to 3000 | `20` |
| `inventory` (Inventory) | `keys` | Keys | whole number, 0 to 99 | `0` |
| `inventory` (Inventory) | `items` | Things collected | whole number, 0 to 9999 | `0` |
| `lamps` (Lamps) | `headlights` | Headlights | whole number, 0 to 3 | `0` |
| `lamps` (Lamps) | `indicators` | Indicators | whole number, 0 to 3 | `0` |
| `lamps` (Lamps) | `fog_front` | Front fog lamps | yes or no | `false` |
| `lamps` (Lamps) | `fog_rear` | Rear fog lamps | yes or no | `false` |
| `lamps` (Lamps) | `flash` | Flashing | yes or no | `false` |
| `lamps` (Lamps) | `beacon` | Beacons | yes or no | `false` |
| `lamps` (Lamps) | `braking` | Braking | yes or no | `false` |
| `lamps` (Lamps) | `reversing` | Reversing | yes or no | `false` |
| `lean` (Leaning out) | `out` | Leaning out | whole number, -1000 to 1000 | `0` |
| `lean` (Leaning out) | `wanted` | Asked to lean out | yes or no | `false` |
| `lives` (Lives) | `left` | Lives left | whole number, 0 to 99 | `3` |
| `lives` (Lives) | `wait` | Time before coming back | whole number, 0 to 100000 | `0` |
| `lock_on` (Lock-on) | `target` | Locked on to | whole number, 0 to 2147483647 | `0` |
| `lock_on` (Lock-on) | `swing` | Look swing | whole number, -10000000 to 10000000 | `0` |
| `look` (Looking) | `yaw` | Turned | whole number, -18000 to 18000 | `0` |
| `look` (Looking) | `pitch` | Looking up or down | whole number, -9000 to 9000 | `0` |
| `loot` (Loot) | `wait` | Time until it fills | whole number, 0 to 100000000 | `0` |
| `loot` (Loot) | `fills` | Times filled | whole number, 0 to 2000000000 | `0` |
| `match` (Match) | `phase` | Phase | whole number, 0 to 5 | `0` |
| `match` (Match) | `round` | Round | whole number, 0 to 9999 | `0` |
| `match` (Match) | `until` | Phase ends | whole number, 0 to 4294967295 | `0` |
| `match` (Match) | `seconds` | Seconds left | whole number, 0 to 3600 | `0` |
| `match` (Match) | `live_at` | Round went live | whole number, 0 to 4294967295 | `0` |
| `match` (Match) | `entered` | Sides that entered | whole number, 0 to 8 | `0` |
| `match` (Match) | `won1` | Rounds won by side 1 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won2` | Rounds won by side 2 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won3` | Rounds won by side 3 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won4` | Rounds won by side 4 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won5` | Rounds won by side 5 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won6` | Rounds won by side 6 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won7` | Rounds won by side 7 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `won8` | Rounds won by side 8 | whole number, 0 to 9999 | `0` |
| `match` (Match) | `winner` | Round's winner | whole number, 0 to 8 | `0` |
| `match` (Match) | `champion` | Match's winner | whole number, 0 to 8 | `0` |
| `match` (Match) | `give` | Give the round | whole number, -2 to 8 | `0` |
| `match` (Match) | `points1` | Side 1's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points2` | Side 2's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points3` | Side 3's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points4` | Side 4's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points5` | Side 5's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points6` | Side 6's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points7` | Side 7's points | whole number, 0 to 2147483647 | `0` |
| `match` (Match) | `points8` | Side 8's points | whole number, 0 to 2147483647 | `0` |
| `momentum` (Momentum) | `rest_across` | Speed across kept | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `rest_along` | Speed along kept | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `lag_across` | Easing across | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `lag_along` | Easing along | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `push_across` | Easing rate across | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `push_along` | Easing rate along | whole number, -1000000000 to 1000000000 | `0` |
| `momentum` (Momentum) | `heading` | Facing, fine | whole number, -18000000 to 18000000 | `0` |
| `momentum` (Momentum) | `lead` | Turn easing | whole number, -36000000 to 36000000 | `0` |
| `momentum` (Momentum) | `spin` | Turn easing rate | whole number, -1000000000 to 1000000000 | `0` |
| `mission` (Mission) | `status` | Mission status | whole number, 0 to 4 | `0` |
| `mission` (Mission) | `which` | Mission held | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `step` | Mission step | whole number, 0 to 63 | `0` |
| `mission` (Mission) | `started` | Mission started at | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `step_started` | Step started at | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `skipped` | Cutscene skipped at | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `met` | Goals met | whole number, 0 to 15 | `0` |
| `mission` (Mission) | `since_1` | Goal 1 held since | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `since_2` | Goal 2 held since | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `since_3` | Goal 3 held since | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `since_4` | Goal 4 held since | whole number, 0 to 2147483647 | `0` |
| `mission` (Mission) | `crew_1` | Crew member 1 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_2` | Crew member 2 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_3` | Crew member 3 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_4` | Crew member 4 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_5` | Crew member 5 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_6` | Crew member 6 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_7` | Crew member 7 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `crew_8` | Crew member 8 | whole number, 0 to 4294967295 | `0` |
| `mission` (Mission) | `ended` | Mission ended at | whole number, 0 to 2147483647 | `0` |
| `needs` (Needs) | `food` | Food | whole number, 0 to 100 | `100` |
| `needs` (Needs) | `water` | Water | whole number, 0 to 100 | `100` |
| `needs` (Needs) | `warmth` | Warmth | whole number, 0 to 100 | `100` |
| `orbit` (Orbit camera) | `around` | How far round | whole number, -18000 to 18000 | `0` |
| `orbit` (Orbit camera) | `down` | How far down | whole number, 0 to 18000 | `0` |
| `orbit` (Orbit camera) | `distance` | Distance | whole number, 0 to 10000000 | `0` |
| `orbit` (Orbit camera) | `drift_around` | Drift round | whole number, -1000000 to 1000000 | `0` |
| `orbit` (Orbit camera) | `drift_down` | Drift down | whole number, -1000000 to 1000000 | `0` |
| `out` (Out of the round) | `at` | Went out at | whole number, 0 to 4294967295 | `0` |
| `platformer` (Platformer movement) | `grace` | Ledge grace left | whole number, 0 to 255 | `0` |
| `platformer` (Platformer movement) | `waiting` | Jump press waiting | whole number, 0 to 255 | `0` |
| `platformer` (Platformer movement) | `air_jumps` | Air jumps used | whole number, 0 to 9 | `0` |
| `platformer` (Platformer movement) | `ladder` | Ladder held | whole number, 0 to 4294967295 | `0` |
| `picked` (Picked target) | `chasing` | Chasing | whole number, 0 to 2147483647 | `0` |
| `picked` (Picked target) | `shooting` | Shooting at | whole number, 0 to 2147483647 | `0` |
| `police` (Police) | `target` | After | whole number, 0 to 4294967295 | `0` |
| `police` (Police) | `close` | Holding since | whole number, 0 to 2147483647 | `0` |
| `police` (Police) | `chain` | Arresting | whole number, 0 to 2 | `0` |
| `police` (Police) | `step` | Arrest step | whole number, 0 to 7 | `0` |
| `police` (Police) | `step_at` | Step since | whole number, 0 to 2147483647 | `0` |
| `progress` (Progress) | `level` | Levels finished | whole number, 0 to 99 | `0` |
| `progress` (Progress) | `finished` | Finished the game | yes or no | `false` |
| `projectile` (Projectile) | `age` | Time flying | whole number, 0 to 100000 | `0` |
| `race` (Race) | `known` | On the course | yes or no | `false` |
| `race` (Race) | `distance` | Centimetres raced | whole number, -2147483647 to 2147483647 | `0` |
| `race` (Race) | `laps` | Laps done | whole number, 0 to 9999 | `0` |
| `race` (Race) | `position` | Position | whole number, 0 to 9999 | `0` |
| `race` (Race) | `of` | Racers | whole number, 0 to 9999 | `0` |
| `race` (Race) | `place` | Finishing place | whole number, 0 to 9999 | `0` |
| `race` (Race) | `wrong_way` | Wrong way | yes or no | `false` |
| `ragdoll` (Ragdoll) | `limp` | Time left limp | whole number, 0 to 100000 | `0` |
| `ragdoll` (Ragdoll) | `down` | Down | yes or no | `false` |
| `ranks` (Ranks) | `count` | Left standing | whole number, 0 to 2000 | `60` |
| `ranks` (Ranks) | `files` | In a row | whole number, 0 to 500 | `0` |
| `ranks` (Ranks) | `shape` | Shape | whole number, 0 to 6 | `0` |
| `ranks` (Ranks) | `spread` | Spread | whole number, 10 to 1000 | `100` |
| `ranks` (Ranks) | `doing` | Doing | whole number, 0 to 3 | `0` |
| `ranks` (Ranks) | `against` | Fighting | whole number, 0 to 4294967295 | `0` |
| `ranks` (Ranks) | `beat` | Beat | whole number, 0 to 1000000 | `0` |
| `reacts` (Reactions) | `last` | Last reacted | whole number, 0 to 4294967295 | `0` |
| `reacts` (Reactions) | `about` | Last went for | whole number, 0 to 4294967295 | `0` |
| `respawn` (Save point) | `at` | Save point reached | whole number, 0 to 2147483647 | `0` |
| `respawn` (Save point) | `now` | Asked to come back | yes or no | `false` |
| `score` (Score) | `points` | Points | whole number, 0 to 999999 | `0` |
| `score` (Score) | `lives_given` | Extra lives given | whole number, 0 to 999999 | `0` |
| `shooter` (Shooter) | `wait` | Time until the next shot | whole number, 0 to 100000 | `0` |
| `spawner` (Spawner) | `wait` | Time until the next copy | whole number, 0 to 1000000 | `0` |
| `spawner` (Spawner) | `made` | Copies made | whole number, 0 to 1000000 | `0` |
| `start_point` (Start point) | `on` | Start point on | yes or no | `true` |
| `start_point` (Start point) | `team` | Start point's team | whole number, 0 to 9999 | `0` |
| `status` (Status) | `kind1` | Effect 1 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind2` | Effect 2 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind3` | Effect 3 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind4` | Effect 4 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind5` | Effect 5 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind6` | Effect 6 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind7` | Effect 7 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `kind8` | Effect 8 | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until1` | Effect 1 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until2` | Effect 2 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until3` | Effect 3 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until4` | Effect 4 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until5` | Effect 5 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until6` | Effect 6 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until7` | Effect 7 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `until8` | Effect 8 ends | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `stacks1` | Effect 1 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks2` | Effect 2 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks3` | Effect 3 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks4` | Effect 4 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks5` | Effect 5 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks6` | Effect 6 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks7` | Effect 7 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `stacks8` | Effect 8 stacks | whole number, 0 to 99 | `0` |
| `status` (Status) | `seconds1` | Effect 1 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds2` | Effect 2 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds3` | Effect 3 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds4` | Effect 4 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds5` | Effect 5 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds6` | Effect 6 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds7` | Effect 7 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `seconds8` | Effect 8 seconds left | whole number, 0 to 3600 | `0` |
| `status` (Status) | `move_speed` | Move speed | whole number, 0 to 1000 | `100` |
| `status` (Status) | `damage_dealt` | Damage dealt | whole number, 0 to 1000 | `100` |
| `status` (Status) | `damage_taken` | Damage taken | whole number, 0 to 1000 | `100` |
| `status` (Status) | `give` | Effect given | whole number, 0 to 4294967295 | `0` |
| `status` (Status) | `giver` | Effect given by | whole number, 0 to 4294967295 | `0` |
| `swim` (Swimming) | `swimming` | Swimming | yes or no | `false` |
| `swim` (Swimming) | `depth` | Depth under water | whole number, 0 to 1000000 | `0` |
| `swim` (Swimming) | `under` | Time under water | whole number, 0 to 1000000 | `0` |
| `tally` (Tally) | `was_out` | Counted out | yes or no | `false` |
| `tally` (Tally) | `lost` | Lost a life | yes or no | `false` |
| `tally` (Tally) | `hurt_by1` | Hitter 1 | whole number, 0 to 2147483647 | `0` |
| `tally` (Tally) | `hurt_by2` | Hitter 2 | whole number, 0 to 2147483647 | `0` |
| `tally` (Tally) | `hurt_by3` | Hitter 3 | whole number, 0 to 2147483647 | `0` |
| `tally` (Tally) | `hurt_at1` | Hitter 1's tick | whole number, 0 to 4294967295 | `0` |
| `tally` (Tally) | `hurt_at2` | Hitter 2's tick | whole number, 0 to 4294967295 | `0` |
| `tally` (Tally) | `hurt_at3` | Hitter 3's tick | whole number, 0 to 4294967295 | `0` |
| `tally` (Tally) | `place` | Place | whole number, 0 to 9999 | `0` |
| `tally` (Tally) | `of` | Placed players | whole number, 0 to 9999 | `0` |
| `team` (Team) | `number` | Team | whole number, 0 to 9999 | `0` |
| `timer` (Timer) | `ticks` | Time run | whole number, 0 to 1000000 | `0` |
| `timer` (Timer) | `seconds` | Seconds left | whole number, 0 to 3600 | `0` |
| `trader` (Trader) | `sold` | Sold | whole number, 0 to 2000000000 | `0` |
| `vehicle` (Vehicle) | `speed` | Speed | whole number, -1000000 to 1000000 | `0` |
| `vehicle` (Vehicle) | `fall` | Falling speed | whole number, 0 to 1000000 | `0` |
| `waves` (Waves) | `wave` | Wave | whole number, 0 to 100000 | `0` |
| `waves` (Waves) | `to_come` | Copies to come | whole number, 0 to 100000 | `0` |
| `waves` (Waves) | `alive` | Copies left | whole number, 0 to 65536 | `0` |
| `waves` (Waves) | `cleared` | Waves cleared | whole number, 0 to 100000 | `0` |
| `waves` (Waves) | `waited` | Time waited | whole number, 0 to 1000000 | `0` |
| `waves` (Waves) | `seconds` | Seconds to the next wave | whole number, 0 to 3600 | `0` |
| `waves` (Waves) | `go` | Start the next wave | yes or no | `false` |
| `waves` (Waves) | `done` | Every wave cleared | yes or no | `false` |
| `wanted` (Wanted) | `stars` | Wanted stars | whole number, 0 to 5 | `0` |
| `wanted` (Wanted) | `seen` | Last seen by the police at | whole number, 0 to 2147483647 | `0` |
| `wanted` (Wanted) | `caught` | Times arrested | whole number, 0 to 9999 | `0` |
| `wanted` (Wanted) | `caught_at` | Last arrested at | whole number, 0 to 2147483647 | `0` |
| `wanted` (Wanted) | `last_x` | Last seen, across | whole number, -2000000000 to 2000000000 | `0` |
| `wanted` (Wanted) | `last_z` | Last seen, along | whole number, -2000000000 to 2000000000 | `0` |
| `weapon` (Weapon) | `ammo` | Rounds loaded | whole number, 0 to 9999 | `0` |
| `weapon` (Weapon) | `reserve` | Spare rounds | whole number, 0 to 99999 | `0` |
| `weapon` (Weapon) | `wait` | Time until it is ready | whole number, 0 to 100000 | `0` |
| `weapon` (Weapon) | `reloading` | Time left reloading | whole number, 0 to 100000 | `0` |
| `weapon` (Weapon) | `kick` | Recoil | whole number, 0 to 9000 | `0` |
| `weapon` (Weapon) | `swing` | Time until the swing lands | whole number, 0 to 100000 | `0` |
| `weapon` (Weapon) | `swing_lag` | Swing judged fairly online (ticks) | whole number, 0 to 65535 | `0` |
| `weapon` (Weapon) | `shots` | Shots fired | whole number, 0 to 2147483647 | `0` |
| `weapon` (Weapon) | `burst` | Shots left in the burst | whole number, 0 to 32 | `0` |
| `weapon` (Weapon) | `charge` | Charge | whole number, 0 to 100000 | `0` |
| `weapon` (Weapon) | `kick_side` | Sideways recoil | whole number, -9000 to 9000 | `0` |
| `weapon` (Weapon) | `bloom` | Spread from firing | whole number, 0 to 4500 | `0` |
| `weapon` (Weapon) | `spray` | Shots in this spray | whole number, 0 to 100000 | `0` |
