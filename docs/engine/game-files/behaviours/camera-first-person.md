---
title: "First-person camera (camera.first_person)"
description: "Sees through a player's eyes, looking the way they look."
part: "game-files"
slug: "game-files/behaviours/camera-first-person"
order: 431
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# First-person camera (camera.first_person)

Sees through a player's eyes, looking the way they look. The player's own head is left out of the view but still casts its shadow, and their arms and what they hold are drawn through a lens of their own. Put it on the camera object, with no body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `ahead_from` | Ahead from | one of `facing`, `travel`, `auto` | `"facing"` |  | Where ahead is for a followed body with no look of its own. Facing takes the way the body faces, for an upright car or walker. Travel takes the way it moves over the ground, turning smoothly to it, and keeps that heading while it is slow or stopped, for a rolling ball or tumbling wreckage. Auto takes the way it faces while upright and the way it travels once it is on its side, its roof or tumbling, turning smoothly between them, for a car that can roll over or flip. |
| `bob` | Bob | number, 0 to 3 | `1.0` | yes | How much what it holds, and the player's own arms and hands in its view, bob with the player's steps, dipping at each footfall and swaying side to side, more running, and lift in a jump and dip on landing. 1 is the usual amount, 2 to 3 an arcade shooter's bounce, 0 none. |
| `eye_forward` | Eyes ahead | number, -2 to 2 | `0.0` |  | How far ahead of the player's middle its eyes are, in metres, the way the player faces: the front of a worn model's face, so looking down shows the body rather than the inside of its neck. |
| `eye_from` | Eye measured from | one of `origin`, `body` | `"origin"` |  | Where the eye's height is measured from. Origin puts it eye_height above the player object's origin, which is at the feet of a character with a model. Body puts it in the head of any character: nine tenths of the way up its collider, whatever its size and wherever its origin is. Use origin with eye_height from a made model's eyes; use body for any other character. |
| `eye_height` | Eye height | number, -10 to 10 | `0.7` |  | How far above the player object's origin (its feet, for a character with a model) its eyes are, in metres; not used when eye_from is body. |
| `first_person_fov` | Arms' field of view | number, 1 to 170 | `60.0` |  | The field of view, in degrees, the player's own arms and what they hold are drawn with, whatever the camera's own: widening the camera to run or narrowing it to aim leaves them as they are. Lower draws them bigger. |
| `first_person_scale` | Arms' pull-in | number, 0.01 to 1 | `0.1` |  | How far the player's arms and what they hold reach out, from 0.01 to 1: 1 leaves them as they are, and lower pulls them in, which keeps a rifle from reaching into a wall the player faces with no change to how they look. |
| `follows` | Follows | one of `player_1`, `player_2`, `player_3`, `player_4` | `"player_1"` |  | The player whose eyes it sees through. |
| `follows_seat` | Player seat | whole number, 0 to 1008 | `0` |  | A declared player seat to follow, including seats past the eighth. 0 uses the Follows choice. |
| `head_bob` | Head bob | number, 0 to 3 | `0.0` | yes | How much the drawn eye dips and sways with grounded steps, even when it holds nothing. Starts off. The player's camera motion choice can reduce it. |
| `invert_y` | Upside-down look | yes or no | `false` |  | Moving the mouse up looks down, as some players prefer. |
| `look_round` | Look round | yes or no | `true` |  | When what the player controls has no look of its own, such as a car driven with no seat, the mouse or look stick turns the view round it, drawn only and never steering, as its look speed and highest and lowest look say. It stays where the player leaves it, unless that object's seat_look_return swings it back ahead after that many seconds. A walker's or a flyer's own look keeps its own settings. Turn it off when the game's scripts use the mouse there. |
| `max_polar_angle` | Lowest look | number, 0 to 180 | `150.0` |  | How low it can look, as degrees down from straight up. 180 lets it look straight down. Other names: `min_pitch`, `pitch_min`. Degrees down from straight above: write 90 minus the lowest pitch (a pitch below level is negative, so -60 becomes 150). |
| `min_polar_angle` | Highest look | number, 0 to 180 | `60.0` |  | How high it can look, as degrees down from straight up. 0 lets it look straight up. Other names: `max_pitch`, `pitch_max`. Degrees down from straight above: write 90 minus the highest pitch above level. |
| `pointer_speed` | Look speed | number, 0 to 10 | `1.0` | yes | How fast moving the mouse turns the view. 1 is the usual speed. Other names: `sensitivity`, `look_sensitivity`, `mouse_sensitivity`. 1 is the usual speed. |
| `separate_arms` | Separate arms | yes or no | `false` |  | The camera holds an arms model of its own, put under the camera object, as arcade shooters do, and the player's own arms are left out of the view as their head is. Off draws the body's own arms. |
| `speed_fov` | Wider with speed | number, 0 to 60 | `0.0` | yes | How many degrees wider the view gets as the player reaches Full speed, so going fast feels fast: a little at first and most near full speed, easing back when they slow down or crash. It only ever widens, and a player who turns camera motion down sees less of it, or none. 0 never widens. |
| `speed_full` | Full speed | number, 0.5 to 500 | `40.0` |  | How fast the player goes, in metres a second, when the view is as wide and rumbles as hard as it gets. 70 is about 250 km/h; a sprint is about 8. |
| `speed_shake` | Rumble with speed | number, 0 to 1 | `0.0` | yes | How hard the view rumbles as the player reaches Full speed, from 0 (still) to 1 (a firm rumble of a few centimetres): a steady, smooth shake, as a fast car's camera has, growing the same way. It never moves what is aimed at, and a player who turns camera motion down sees less of it, or none. |
| `sway` | Sway | number, 0 to 3 | `1.0` | yes | How much what it holds (its children), and the player's own arms and hands in its view, trail behind a quick turn and spring back, lean the way the player sidesteps and rise and fall as they breathe standing still. 1 is the usual amount, 0 holds them still; the camera itself never sways, nor does the aim. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `look.yaw` | reads it when carried | the objects it acts on | Turns the way the player has turned to look. |
| `look.pitch` | reads it when carried | the objects it acts on | Looks as far up or down as the player looks. |
| `character.vx` | reads it when carried | the objects it acts on | Bobs what it holds with the player's steps. |
| `character.vy` | reads it when carried | the objects it acts on | Dips what it holds by how fast the player lands. |
| `character.vz` | reads it when carried | the objects it acts on | Bobs what it holds with the player's steps. |
| `character.grounded` | reads it when carried | the objects it acts on | Lifts what it holds in a jump and dips it on landing. |
| `crouch.drop` | reads it when carried | the objects it acts on | Lowers the view with the crouching player. |
| `crouch.stand` | reads it when carried | the objects it acts on | Measures an eye from the standing body while crouching. |
