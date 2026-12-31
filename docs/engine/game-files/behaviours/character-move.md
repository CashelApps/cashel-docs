---
title: "Character movement (character.move)"
description: "Walks, runs, crouches and jumps in 3D for the player who controls it, looking around with the mouse or the right stick."
part: "game-files"
slug: "game-files/behaviours/character-move"
order: 436
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Character movement (character.move)

Walks, runs, crouches and jumps in 3D for the player who controls it, looking around with the mouse or the right stick. Needs a kinematic body, best with a capsule collider; one showing a model that sets no collider size stands on a capsule as wide as the model's narrower side and as tall as the model, from the model's feet up.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acceleration` | Acceleration | number, 0 to 500 | `40.0` | yes | How quickly it speeds up and stops on the ground, in metres a second each second. With a feel other than snappy it is how quickly it speeds up, its feel's unless set, and `braking` is how quickly it stops. Other names: `accel`, `ground_acceleration`, `grip`. |
| `acceleration_smoothing` | Start smoothing | number, 0 to 2 | `0.0` | yes | How long its speeding up takes to close half the gap to the speed it is easing to, in seconds, so a start leans in yet reaches its top speed no later, easing into it over about this long. 0 has none. Unless set, its feel's: 0 when snappy. |
| `aim` | Aim control | an input action's id | `"aim"` |  | The control held to aim, when it faces `aim`: it turns to where it looks while this, or the aim or fire control of a weapon it holds, is held. |
| `air_control` | Control in the air | number, 0 to 1 | `0.3` | yes | How much of its grip it keeps in the air, from 0 (none) to 1 (the same as on the ground). |
| `air_jump_height` | Air jump height | number, 0 to 20 | `0.0` | yes | How high each jump in the air goes, in metres, from where it is pressed. 0 means its jump height. |
| `air_jumps` | Jumps in the air | whole number, 0 to 9 | `0` |  | Extra jumps it can make before it lands again, as a double jump: each sets its rising speed afresh, whether it was still rising or falling. Landing on anything, moving or still, gives them back. |
| `animate` | Plays animations | yes or no | `true` |  | Plays its model's idle, walk, run and jump animations as it moves, and double_jump for a jump in the air, when the model has them, as Roblox's Animate script does; and its crouch and crouch_walk crouching, land or land_hard touching down, turn_left and turn_right turning on the spot, swim and tread in water, and its ladder clip by how far up a ladder it is. |
| `avoidance_horizon` | AI time horizon | number, 0.1 to 5 | `2.0` |  | Seconds ahead this AI walker anticipates nearby walkers. Longer gives it time to slow early but can make it hesitate in a busy doorway. |
| `avoidance_margin` | AI personal space | number, 0 to 1 | `0.02` |  | Extra metres to try to leave between walkers. The larger request wins. Keep it small for narrow paths. This leaves the actual collider alone. |
| `avoidance_priority` | AI passing priority | number, 0.1 to 10 | `1.0` |  | Higher values make nearby AI walkers yield more to this one. Equal priorities split the effort. Walkers still give way to a person playing. |
| `back` | Back control | an input action's id | `"back"` |  | The control that walks back. |
| `backs_up` | Backs up | yes or no | `true` |  | When it faces `aim`, the back control, alone or with left or right, walks it backwards at a walk still facing where it looks, rather than turning it round to run at the camera. |
| `braking` | Braking | number, 0 to 1000 | `0.0` | yes | How quickly it slows when its control is let go or eased, in metres a second each second. 0, as unless set, is its feel's: as quick as it speeds up when snappy. |
| `braking_smoothing` | Stop smoothing | number, 0 to 2 | `0.0` | yes | The same for slowing down, in seconds, so a stop coasts out. 0 has none. Unless set, its feel's: 0 when snappy. |
| `climb` | Climbs | yes or no | `false` |  | Pulls itself up onto a ledge or high step it walks or jumps into that is taller than its step height and no taller than its highest climb, hands on the edge and a foot on the wall or a step, and climbs ladders rung by rung: walking into a ladder takes it, from its foot, its side in the air or its top, where it turns round and steps down onto it. Pushing towards the ladder climbs up and away climbs down, faster with run held, and holding crouch slides down it. At the top it gets off onto what the ladder leads to, at the bottom onto the ground, and jump lets go, leaping sideways or backwards when it pushes that way. It plays its model's mantle or ladder animation when it has one. Anything solid can be climbed onto unless its climb_hold says none; ladders, steps and handles are marked with climb_hold. Off unless set. |
| `climb_height` | Highest climb | number, 0 to 5 | `1.6` | yes | The tallest ledge it pulls itself up onto, in metres above its feet, when it climbs. Jumping, it reaches as high above where its feet are in the air. |
| `climb_out_height` | Highest climb out | number, 0 to 5 | `0.6` |  | The tallest edge it pulls itself up onto out of the water, in metres above the surface, when it swims. |
| `climb_speed` | Climbing speed | number, 0.1 to 20 | `2.0` | yes | How fast it pulls itself up onto a ledge, in metres a second, when it climbs, and steps up into a tall vehicle's seat, whether climb is on or not. |
| `climb_walls` | Climbs walls | one of `off`, `marked`, `anywhere` | `"off"` |  | When it climbs, which cliffs, walls, buildings, trees and rocks it also climbs freely, hand over hand, up, down and across: anywhere takes any solid face too steep to walk up, and marked only takes what the game marks, an object with climb_hold wall, a material with climbable yes, or a wall where its hands reach small handles or steps standing on it. A climb_hold or climbable of the thing itself always decides over this. Walking or jumping straight into such a face it takes hold; the controls then go up, down and sideways, round corners too; at the top it pulls up onto what is there, at the bottom it steps off, and jump lets go, leaping the way it pushes. Its hands and feet find their own holds on the face. A ledge it can pull straight up onto it still does. It plays its model's ladder animation, and still swims, hangs and takes ladders. A script that tires it turns climb_walls off (game.set_setting) and it lets go. |
| `coyote_time` | Ledge grace | number, 0 to 1 | `0.1` | yes | How long after walking off a ledge a jump still works, in seconds. Other names: `coyote_frames`, `ledge_grace`. Seconds: divide a count of frames by 60. |
| `crouch` | Crouch control | an input action's id | `"crouch"` |  | The control held to crouch and creep. |
| `crouch_height` | Crouched height | number, 0 to 10 | `0.0` |  | How tall its body is while crouched, in metres, when crouch_lowers is on. 0 is six tenths of its standing height. Lower goes under more and hides behind lower cover; higher keeps more of the body's look. |
| `crouch_lowers` | Crouch lowers the body | yes or no | `false` |  | Whether crouching makes its body shorter, so it goes under low things, hides behind cover and is harder to hit. Off, crouching only slows it. |
| `crouch_mode` | Crouch control | one of `hold`, `toggle` | `"hold"` |  | Hold crouches while the control is held, which suits shooters and stealth; toggle switches with each press, which suits a pad with few spare buttons. |
| `crouch_speed` | Crouching speed | number, 0 to 50 | `2.0` | yes | Its top speed while crouching, in metres a second. |
| `crouch_time` | Crouch time | number, 0 to 2 | `0.15` |  | Seconds its eye and its look take to ease down into a crouch or up out of one. 0 is a snap; 0.3 is slow and heavy. |
| `directional_acceleration` | Slide | number, 0 to 1 | `0.0` | yes | How much of its speeding up goes along the way asked rather than straight at the speed asked, from 0 to 1: 0 stops what it had sideways as it turns, 1 keeps it and slides round. Unless set, its feel's: 0 when snappy. |
| `facing` | Faces | one of `look`, `movement`, `aim` | `"look"` |  | Where it looks, for a first-person game; the way it moves, for a third-person game where the camera looks around it; or aim, for a third-person shooter: the way it moves, turning to where it looks while it aims, fires, is locked on or backs up. |
| `fall_gravity` | Fall gravity | number, 1 to 5 | `1.0` | yes | How many times stronger gravity pulls while it falls than while it rises, the fall multiplier of platformers. 1 falls as it rose; 1.6 feels tighter but carries a jump less far. |
| `feel` | Feel | one of `world`, `snappy`, `balanced`, `weighty` | `"world"` |  | How it speeds up, slows and turns: world, as unless set, is the world's `movement_feel`; snappy answers at once with the same grip both ways; balanced leans into a start, eases to a stop and holds some speed through a bend; weighty takes longer to start and stop and coasts to rest. Each movement number it sets itself still wins. |
| `forward` | Forward control | an input action's id | `"forward"` |  | The control that walks forward. |
| `hang` | Hangs from ledges | yes or no | `false` |  | When it climbs, also hangs by its hands from ledges: jumping or falling into a wall, it catches an edge near where its hands reach and hangs there, its feet on the wall or its legs hanging where there is no wall below, instead of pulling straight up onto it (lower ledges it still pulls up onto); crouched at an edge, walking off it turns round and lowers onto it. Hanging, pushing left or right moves along the edge hand over hand, onto the next object's edge and round corners, keeping on the way it went while the push stays the same; pushing towards the wall pulls up onto the top when there is room to stand, jump lets go pushing off the wall and crouch drops. Holding crouch in the air falls past edges. It plays its model's hang, shimmy_left and shimmy_right animations when it has them. Off unless set. |
| `hang_gravity` | Hang gravity | number, 0.1 to 1 | `1.0` | yes | How much of gravity pulls during hang_time. |
| `hang_reach` | Hang reach | number, 0.5 to 1.6 | `1.05` |  | How high above its feet its hands hold a ledge it hangs from, as a share of its height, when it hangs: 1.05 suits a body of human build, its arms up and all but straight; set it lower for one whose arms are short for its height, as a cartoon's are, to how high its hands reach straight up, so its hands meet the edge. |
| `hang_time` | Hang time | number, 0 to 0.5 | `0.0` | yes | Seconds near the top of a jump in which gravity pulls less, the apex hang that gives time to steer. 0 is none. |
| `invert_y` | Upside-down look | yes or no | `false` |  | Moving the mouse up looks down, as some players prefer. |
| `jump` | Jump control | an input action's id | `"jump"` |  | The control that jumps. (Needed control on a player-controlled object.) |
| `jump_buffer` | Early jump | number, 0 to 1 | `0.12` | yes | How long before landing a jump press still counts, in seconds. Other names: `jump_buffer_time`, `jump_buffer_frames`. Seconds: divide a count of frames by 60. |
| `jump_height` | Jump height | number, 0 to 20 | `1.2` | yes | How high a jump goes, in metres. 0 means it can't jump. Scripts may also change it in play as a Humanoid's `JumpHeight`. |
| `ladder_fast_speed` | Fast ladder speed | number, 0.1 to 20 | `2.2` | yes | How fast it climbs up and down a ladder with the run control held, in metres a second, when it climbs. Never slower than ladder_speed: set it no higher than that for one that doesn't hurry. |
| `ladder_slide_speed` | Ladder slide speed | number, 0 to 20 | `4.0` | yes | How fast it slides down a ladder with crouch held, hands and feet on its rails, in metres a second, when it climbs. 0 for one that never slides. |
| `ladder_speed` | Ladder speed | number, 0.1 to 20 | `1.2` | yes | How fast it climbs up and down a ladder, in metres a second, when it climbs. It goes rung by rung, whatever the ladder's rungs are apart. |
| `left` | Left control | an input action's id | `"left"` |  | The control that steps left. |
| `max_fall_speed` | Fastest fall | number, 0 to 200 | `50.0` | yes | The fastest it falls, in metres a second. |
| `max_polar_angle` | Lowest look | number, 0 to 180 | `180.0` |  | How low it can look, as degrees down from straight up. 180 lets it look straight down. Other names: `min_pitch`, `pitch_min`. Degrees down from straight above: write 90 minus the lowest pitch (a pitch below level is negative, so -60 becomes 150). |
| `max_slope` | Steepest slope | number, 0 to 89 | `45.0` | yes | The steepest slope it walks up, in degrees. It slides down anything steeper. Scripts may also change it in play as a Humanoid's `MaxSlopeAngle`. |
| `min_polar_angle` | Highest look | number, 0 to 180 | `0.0` |  | How high it can look, as degrees down from straight up. 0 lets it look straight up. Other names: `max_pitch`, `pitch_max`. Degrees down from straight above: write 90 minus the highest pitch above level. |
| `passing_bias` | AI passing preference | number, 0 to 1 | `0.3` |  | How strongly to lean towards the traffic side when meeting someone head on, as a share of walking speed. Zero removes the lean and keeps collision avoidance. |
| `plane` | Keeps to | one of `free`, `x`, `z` | `"free"` |  | The line it keeps to, for a side-scroller or 2.5D game: free goes any way; x goes only along x, its right control towards +x as seen from +z; z goes only along z, its right control towards -z as seen from +x. It still jumps and falls, forward and back do nothing, and it stays on the line through wherever it starts or is put, whatever slope, push or moving floor it meets. |
| `pointer_speed` | Look speed | number, 0 to 10 | `1.0` | yes | How fast moving the mouse turns the view. 1 is the usual speed. Other names: `sensitivity`, `look_sensitivity`, `mouse_sensitivity`. 1 is the usual speed. |
| `push_mass` | Pushing weight | number, 0 to 10000 | `0.0` |  | How heavy it is when it walks into loose objects with a dynamic body, in kilograms: it shoves crates and rolls balls away, the lighter they are the further, as Unreal's characters push physics objects. 0 lets them stop it like walls. |
| `right` | Right control | an input action's id | `"right"` |  | The control that steps right. |
| `run` | Run control | an input action's id | `"run"` |  | The control held to run. |
| `run_costs` | Running costs | number, 0 to 1000000 | `10.0` | yes | Points a second running takes from that bar. It stops running when the bar is empty, and starts again once the bar holds a second's worth. |
| `run_speed` | Running speed | number, 0 to 50 | `7.0` | yes | Its top speed while the run control is held, in metres a second. Other name: `sprint_speed`. Metres a second in 3D, tiles a second in 2D. |
| `run_spends` | Running spends | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar running takes from, such as stamina. Empty runs for free. |
| `shimmy_speed` | Shimmy speed | number, 0.05 to 10 | `0.6` | yes | How fast it moves along a ledge it hangs from, in metres a second, when it hangs. |
| `short_hop` | Short hop | number, 0 to 1 | `1.0` | yes | How much rising speed it keeps when the jump control is let go early, so a quick tap is a smaller hop: variable jump height. 1 keeps it all; 0.5 is usual for a platformer. |
| `snap_to_ground` | Step down | number, 0 to 2 | `0.2` | yes | How far down in metres a walking character follows a drop. Set it near the stair rise for smooth descents or lower for a quicker fall off a ledge. Zero turns it off. Jumps and falls still land on contact. |
| `step_height` | Step height | number, 0 to 2 | `0.3` | yes | The tallest step it climbs without jumping, in metres. Getting into a vehicle's seat, it steps up onto the vehicle's step first when the seat is higher than this above where it stands, whether climb is on or not. |
| `swim_depth` | Swims at | number, 0.05 to 1 | `0.55` |  | How much of its height is under the water while it swims along, lying in it, from 0.05 to 1: 0.55 floats a person with their hips just under the surface, as a front crawl lies. A dog paddling with its back out floats higher. |
| `swim_look` | Swims where it looks | yes or no | `false` |  | Swimming forward goes the way it looks, up or down as well as along, as in a first-person diving game; off, only jump and crouch swim up and down. |
| `swim_rise` | Floats up | number, 0 to 10 | `0.8` | yes | How fast it floats back up to the surface under water when its player swims neither up nor down, in metres a second. 0 stays at the depth it is. |
| `swim_run_speed` | Fast swimming speed | number, 0 to 50 | `4.5` | yes | Its top speed swimming with the run control held, in metres a second. |
| `swim_speed` | Swimming speed | number, 0 to 50 | `2.5` | yes | Its top speed swimming, along the water and up and down, in metres a second. |
| `swims` | Swims | yes or no | `true` |  | Floats and swims in any water: once the water is as deep as its shoulders it floats at the surface, treads water standing still and swims along when pushed, at swim_speed (swim_run_speed with run held), carried by the water's current and lifted by its waves. Holding jump swims up to the surface and holding crouch dives; let go under water and it floats back up at swim_rise. In water too shallow to float in it stands and walks up the shore, and swimming into an edge no more than climb_out_height above the water it pulls itself out onto it, whether climb is on or not; with climb on it takes a ladder in the water too. It plays its model's swim clip swimming along and its tread clip treading water, when the model has them. Off, it sinks and walks along the bottom. |
| `tread_depth` | Floats at | number, 0.05 to 1 | `0.8` |  | How much of its height is under the water while it treads water, from 0.05 to 1: 0.8 floats a person with their shoulders at the surface. |
| `turn_smoothing` | Turn smoothing | number, 0 to 2 | `0.0` | yes | How long its body's turn takes to close half the gap to where it is turning, in seconds, so a turn eases in and out. 0 has none. Unless set, its feel's: 0 when snappy. |
| `turn_speed` | Turning speed | number, 0 to 3600 | `720.0` | yes | How fast it turns to face the way it moves, in degrees a second, when it faces its movement or `aim`, and to where it looks as it starts to aim. With a feel other than snappy, its feel's unless set. |
| `turn_strength` | Turn strength | number, 0 to 100 | `0.0` | yes | How quickly the way it is going swings round to the way asked without losing speed, so it holds its speed through a bend: what is left of the swing halves every 1 ÷ this many seconds (a sixth of a second at 6). 0 never swings, so a sharp turn dips through slower speeds. Unless set, its feel's: 0 when snappy. |
| `walk_speed` | Walking speed | number, 0 to 50 | `4.0` | yes | Its top speed walking, in metres a second. Scripts may also change it in play as a Humanoid's `WalkSpeed`. |
| `wall_speed` | Wall climbing speed | number, 0.05 to 10 | `0.8` | yes | How fast it climbs along a wall, in metres a second, when it climbs walls. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `character.vx` | keeps it; the object must carry it | its own object | Remembers its speed across. |
| `character.vy` | keeps it; the object must carry it | its own object | Remembers its rising or falling speed. |
| `character.vz` | keeps it; the object must carry it | its own object | Remembers its speed along. |
| `character.grounded` | keeps it; the object must carry it | its own object | Remembers whether it stood on something. |
| `character.grace` | keeps it; the object must carry it | its own object | Counts down the ledge grace after it leaves the ground. |
| `character.waiting` | keeps it; the object must carry it | its own object | Remembers an early jump press until it lands. |
| `air_jumps.used` | changes it when carried | its own object | Counts the jumps it has made in the air since it landed, for `air_jumps`. |
| `fine_speed.up` | changes it when carried | its own object | Keeps its exact upward speed, so a weak pull still counts. |
| `crouch.low` | changes it when carried | its own object | Says whether its body is lowered, for cameras, scripts and move graphs. |
| `crouch.on` | changes it when carried | its own object | Remembers whether crouch is switched on. |
| `crouch.drop` | changes it when carried | its own object | Says how far its top is lowered, for cameras and scripts. |
| `crouch.stand` | changes it when carried | its own object | Remembers how tall it stands. |
| `swim.swimming` | changes it when carried | its own object | Says whether it is swimming, for scripts and move graphs. |
| `swim.depth` | changes it when carried | its own object | Says how far under the water the top of it is, for a script counting down its breath. |
| `look.yaw` | keeps it; the object must carry it | its own object | Remembers which way it has turned to look. |
| `look.pitch` | keeps it; the object must carry it | its own object | Remembers how far up or down it looks. |
| `progress.finished` | reads it when carried | its own object | Stops it once it has finished the game. |
| `lock_on.target` | reads it when carried | its own object | Looks at, faces and walks round what its player has locked on to. |
| `<run_spends>.points` | changes it when carried | its own object | The bar running takes from. |
| `status.move_speed` | reads it when carried | its own object | Walks, runs, crouches, climbs and swims at that share of its speeds, while a lasting effect slows or speeds it; its acceleration, jumps and falls stay the same. |
| `controls.held` | reads it when carried | its own object | Its player's controls do nothing while it is held still, though they still look around; it still falls and is pushed. |
| `momentum.rest_across` | changes it when carried | its own object | With a feel, remembers the last of its speed across, so a slow stop comes fully to rest. |
| `momentum.lag_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
| `momentum.push_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
| `momentum.rest_along` | changes it when carried | its own object | With a feel, remembers the last of its speed along, so a slow stop comes fully to rest. |
| `momentum.lag_along` | changes it when carried | its own object | With a feel, part of how it eases its speed along; saved with the game. |
| `momentum.push_along` | changes it when carried | its own object | With a feel, part of how it eases its speed along; saved with the game. |
| `momentum.heading` | changes it when carried | its own object | With a feel, remembers exactly the way it faces, so a slow turn eases fully round. |
| `momentum.lead` | changes it when carried | its own object | With a feel, part of how it eases its turn; saved with the game. |
| `momentum.spin` | changes it when carried | its own object | With a feel, part of how it eases its turn; saved with the game. |
