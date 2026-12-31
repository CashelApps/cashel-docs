---
title: "Third-person camera (camera.third_person)"
description: "Follows behind a player on an arm, looking the way they look, and pulls in when a wall is in the way so it never sees through it."
part: "game-files"
slug: "game-files/behaviours/camera-third-person"
order: 434
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Third-person camera (camera.third_person)

Follows behind a player on an arm, looking the way they look, and pulls in when a wall is in the way so it never sees through it. Switched to the player's eyes, it sees as the first-person camera does. Put it on the camera object, with no body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `ahead_from` | Ahead from | one of `facing`, `travel`, `auto` | `"facing"` |  | Where ahead is for a followed body with no look of its own. Facing takes the way the body faces, for an upright car or walker. Travel takes the way it moves over the ground, turning smoothly to it, and keeps that heading while it is slow or stopped, for a rolling ball or tumbling wreckage. Auto takes the way it faces while upright and the way it travels once it is on its side, its roof or tumbling, turning smoothly between them, for a car that can roll over or flip. Other names: `follow_mode`, `look_ahead_from`. |
| `bank_roll` | Follow target bank | number, 0 to 1 | `0.0` | yes | How much of the target's bank the outside view follows, from 0 (level horizon) to 1 (full roll). Other names: `target_bank`, `follow_roll`. Share of the target's roll, from 0 to 1. |
| `bob` | Bob | number, 0 to 3 | `1.0` | yes | Through the player's eyes (`view`) only. How much what it holds, and the player's own arms and hands in its view, bob with the player's steps, dipping at each footfall and swaying side to side, more running, and lift in a jump and dip on landing. 1 is the usual amount, 2 to 3 an arcade shooter's bounce, 0 none. Behind the player nothing bobs. |
| `collision` | Wall test | one of `line`, `swept` | `"line"` |  | How it keeps out of walls. Line, the default, tests one thin line straight back from its shoulder point. Swept moves a ball of probe_size from the middle of the player up to the point it looks at, out to the shoulder and back along the arm, so it never ends inside a wall or behind one. Only walls pull it in: posts, loose things and other characters are passed through, and fade when fade_in_way is on. Other names: `collision_test`, `wall_test`. |
| `collision_margin` | Room from walls | number, 0 to 5 | `0.2` |  | How far it keeps from a wall behind it, in metres. Used with collision line. Other name: `camera_radius`. Metres. |
| `distance` | Distance | number, 0 to 100 | `4.0` | yes | How far behind the player it sits, in metres. Other names: `arm_length`, `target_arm_length`, `camera_distance`, `zoom`. Metres. Unreal's `TargetArmLength` is in centimetres: divide by 100. |
| `eye_forward` | Eyes ahead | number, -2 to 2 | `0.0` |  | How far ahead of the player's middle it sees from through their eyes, in metres, the way the player faces: the front of a worn model's face, so looking down shows the body rather than the inside of its neck. |
| `eye_from` | Eye measured from | one of `origin`, `body` | `"origin"` |  | Where the eye's height is measured from. Origin puts it eye_height above the player object's origin, which is at the feet of a character with a model. Body puts it in the head of any character: nine tenths of the way up its collider, whatever its size and wherever its origin is. Use origin with eye_height from a made model's eyes; use body for any other character. |
| `eye_height` | Eye height | number, -10 to 10 | `0.0` |  | How far above the player object's origin (its feet, for a character with a model) it sees from through their eyes, in metres; not used when eye_from is body. 0 sees from Looks at height. |
| `first_person_fov` | Arms' field of view | number, 1 to 170 | `60.0` |  | The field of view, in degrees, the player's own arms and what they hold are drawn with while it sees through their eyes, whatever the camera's own: widening the camera to run or narrowing it to aim leaves them as they are. Lower draws them bigger. |
| `first_person_scale` | Arms' pull-in | number, 0.01 to 1 | `0.1` |  | How far the player's arms and what they hold reach out while it sees through their eyes, from 0.01 to 1: 1 leaves them as they are, and lower pulls them in, which keeps a rifle from reaching into a wall the player faces with no change to how they look. |
| `follows` | Follows | one of `player_1`, `player_2`, `player_3`, `player_4` | `"player_1"` |  | The player it follows. |
| `follows_seat` | Player seat | whole number, 0 to 1008 | `0` |  | A declared player seat to follow, including seats past the eighth. 0 uses the Follows choice. Other name: `seat_camera`. |
| `height` | Looks at height | number, -10 to 10 | `0.6` | yes | How far above the player's middle the point it looks at is, in metres. |
| `invert_y` | Upside-down look | yes or no | `false` |  | Moving the mouse up looks down, as some players prefer. |
| `lag` | Follow lag | number, 0 to 5 | `0.0` | yes | How long it takes to catch up with the player over the ground, in seconds, so the view glides after them rather than being bolted on. 0 follows at once. More than 0.3 can make people queasy. Other names: `camera_lag`, `camera_lag_speed`, `position_damping`. Seconds. From Unreal's `CameraLagSpeed`, use about 1 / speed. |
| `lag_max` | Most it falls behind | number, 0.1 to 100 | `1.5` |  | The farthest the point it follows may fall behind the player, in metres, so a fast player or car never leaves the picture. Other name: `camera_lag_max_distance`. Metres. Unreal's `CameraLagMaxDistance` is in centimetres: divide by 100. |
| `lag_up` | Follow lag up and down | number, 0 to 5 | `0.0` | yes | How long it takes to catch up with the player's height, in seconds, so a jump or a stair doesn't shake the view. 0 follows at once. |
| `lock_on` | Lock-on control | an input action's id | `""` |  | The control the player presses to lock on to the thing with health left nearest the middle of the view, within reach and in plain sight, and presses again to let go. Locked on, a walking player looks at it and walks round it, their weapon aims at it, and a hard flick of the mouse or right stick switches to the next one that way. It lets go when the thing leaves reach or its health runs out. Leave empty for no lock-on. |
| `lock_range` | Lock-on reach | number, 0 to 200 | `15.0` |  | How far from the player it locks on, in metres. Anything farther lets go. |
| `look_round` | Look round | yes or no | `true` |  | When what the player controls has no look of its own, such as a car driven with no seat, the mouse or look stick swings it round on its arm, drawn only and never steering, as its look speed and highest and lowest look say. It stays where the player leaves it, unless that object's seat_look_return swings it back behind after that many seconds. A walker's or a flyer's own look keeps its own settings. Turn it off when the game's scripts use the mouse there. |
| `max_polar_angle` | Lowest look | number, 0 to 180 | `150.0` |  | How low it can look, as degrees down from straight up. 180 lets it look straight down. Other names: `min_pitch`, `pitch_min`. Degrees down from straight above: write 90 minus the lowest pitch (a pitch below level is negative, so -60 becomes 150). |
| `min_distance` | Closest | number, 0 to 100 | `0.5` |  | The closest a wall can push it to the player, in metres. Used with collision line. |
| `min_polar_angle` | Highest look | number, 0 to 180 | `60.0` |  | How high it can look, as degrees down from straight up. 0 lets it look straight up. Other names: `max_pitch`, `pitch_max`. Degrees down from straight above: write 90 minus the highest pitch above level. |
| `pointer_speed` | Look speed | number, 0 to 10 | `1.0` | yes | How fast moving the mouse turns the view. 1 is the usual speed. Other names: `sensitivity`, `look_sensitivity`, `mouse_sensitivity`. 1 is the usual speed. |
| `position_lag` | Position lag | number, 0 to 5 | `0.0` | yes | Time in seconds for the camera arm to ease round its moving target, turning only: `lag` is what lets the player get ahead of it. 0 follows immediately. The arm still pulls in immediately at walls or the ground. |
| `probe_size` | Probe size | number, 0.02 to 1 | `0.2` |  | With collision swept: the radius of the ball it sweeps, in metres, which is how far it keeps from walls. Unreal's ProbeSize. It is never wider than the player's own body. Other names: `probe_radius`, `camera_probe`. Metres, with collision swept. Unreal's `ProbeSize` is in centimetres: divide by 100. |
| `return_lag` | Swing back | number, 0 to 5 | `0.3` | yes | How long it takes to swing back out once a wall is out of the way, in seconds. Other names: `smoothing`, `camera_smoothing`. Seconds to swing back out after a wall. |
| `rotation_lag` | Rotation lag | number, 0 to 5 | `0.0` | yes | Time in seconds for the view to ease into the turn or bank. 0 follows immediately. Other names: `camera_rotation_lag_speed`, `rotation_damping`. Seconds. From Unreal's `CameraRotationLagSpeed`, use about 1 / speed. |
| `separate_arms` | Separate arms | yes or no | `false` |  | The camera holds an arms model of its own, put under the camera object, as arcade shooters do, and the player's own arms are left out of the view while it sees through their eyes as their head is. Off draws the body's own arms. |
| `shoulder_offset` | Over the shoulder | number, -10 to 10 | `0.0` | yes | How far to the right of the player it sits, in metres. Negative looks over the left shoulder. Other names: `socket_offset`, `shoulder`. Metres to the right; only the sideways part of a socket offset. |
| `speed_fov` | Wider with speed | number, 0 to 60 | `0.0` | yes | How many degrees wider the view gets as the player reaches Full speed, so going fast feels fast: a little at first and most near full speed, easing back when they slow down or crash. It only ever widens, and a player who turns camera motion down sees less of it, or none. 0 never widens. |
| `speed_full` | Full speed | number, 0.5 to 500 | `40.0` |  | How fast the player goes, in metres a second, when the view is as wide and rumbles as hard as it gets. 70 is about 250 km/h; a sprint is about 8. |
| `speed_shake` | Rumble with speed | number, 0 to 1 | `0.0` | yes | How hard the view rumbles as the player reaches Full speed, from 0 (still) to 1 (a firm rumble of a few centimetres): a steady, smooth shake, as a fast car's camera has, growing the same way. It never moves what is aimed at, and a player who turns camera motion down sees less of it, or none. |
| `sway` | Sway | number, 0 to 3 | `1.0` | yes | Through the player's eyes (`view`) only. How much what it holds (its children), and the player's own arms and hands in its view, trail behind a quick turn and spring back, lean the way the player sidesteps and rise and fall as they breathe standing still. 1 is the usual amount, 0 holds them still; the camera itself never sways, nor does the aim. Behind the player nothing sways. |
| `vehicle_distance` | Distance in a vehicle | number, 0 to 100 | `6.0` | yes | How far behind it sits while the player rides in a vehicle, in metres, so the vehicle fits in view. 0 keeps the usual distance. |
| `vehicle_height` | Looks at height in a vehicle | number, -10 to 10 | `1.2` |  | How far above the player's middle the point it looks at is while they ride in a vehicle, in metres. |
| `view` | Switch view control | an input action's id | `""` |  | The control the player presses to switch between seeing from behind them and through their eyes, as a car game's cockpit view. Leave empty for no switch. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `follow_camera.arm` | keeps it; the object must carry it | its own object | Remembers how far out it is, to swing back smoothly. |
| `follow_camera.inside` | keeps it; the object must carry it | its own object | Remembers whether it sees through the player's eyes. |
| `follow_shoulder.out` | keeps it; the object must carry it (only with `collision` `swept`) | its own object | With collision swept: remembers how far out its shoulder is, to swing back out smoothly. |
| `follow_shoulder.heading` | keeps it; the object must carry it (only with `collision` `swept`) | its own object | With collision swept: remembers which way its arm points, for position_lag to ease from. |
| `follow_shoulder.tilt` | keeps it; the object must carry it (only with `collision` `swept`) | its own object | With collision swept: remembers how far its arm tilts, for position_lag to ease from. |
| `follow_lag.x` | changes it when carried | its own object | Remembers how far behind its player it is, to catch up smoothly. |
| `follow_lag.y` | changes it when carried | its own object | Remembers how far above or below its player it is, to catch up smoothly. |
| `follow_lag.z` | changes it when carried | its own object | Remembers how far behind its player it is, to catch up smoothly. |
| `look.yaw` | reads it when carried | the objects it acts on | Turns the way the player has turned to look. |
| `look.pitch` | reads it when carried | the objects it acts on | Looks as far up or down as the player looks. |
| `character.vx` | reads it when carried | the objects it acts on | Bobs what it holds with the player's steps. |
| `character.vy` | reads it when carried | the objects it acts on | Dips what it holds by how fast the player lands. |
| `character.vz` | reads it when carried | the objects it acts on | Bobs what it holds with the player's steps. |
| `character.grounded` | reads it when carried | the objects it acts on | Lifts what it holds in a jump and dips it on landing. |
| `lock_on.target` | changes it when carried | the objects it acts on | Remembers what the player has locked on to. |
| `lock_on.swing` | changes it when carried | the objects it acts on | Smooths how fast the player's look swings while locked on, so one hard flick switches once. |
| `health.points` | reads it when carried | the objects it acts on | Locks on only to what has health left, and lets go when it runs out. |
| `crouch.drop` | reads it when carried | the objects it acts on | Lowers the view with the crouching player. |
| `crouch.stand` | reads it when carried | the objects it acts on | Measures an eye from the standing body while crouching. |
