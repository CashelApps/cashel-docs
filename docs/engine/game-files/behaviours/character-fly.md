---
title: "Flying (character.fly)"
description: "Flies in 3D for the player who controls it, the way it looks, rising and sinking on two controls, sliding along anything it hits."
part: "game-files"
slug: "game-files/behaviours/character-fly"
order: 435
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Flying (character.fly)

Flies in 3D for the player who controls it, the way it looks, rising and sinking on two controls, sliding along anything it hits. Needs a kinematic body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acceleration` | Speeding up | number, 0 to 500 | `20.0` | yes | How quickly it reaches its speed and stops, in metres a second each second. Other names: `accel`, `ground_acceleration`, `grip`. |
| `back` | Back control | an input action's id | `"back"` |  | The control that flies back. |
| `boost` | Boost control | an input action's id | `"run"` |  | The control held to fly fast. |
| `boost_speed` | Boost speed | number, 0 to 500 | `15.0` | yes | Its top speed while boosting, in metres a second. |
| `down` | Sink control | an input action's id | `"crouch"` |  | The control that sinks. (Needed control on a player-controlled object.) |
| `fly_speed` | Flying speed | number, 0 to 200 | `6.0` | yes | Its top speed, in metres a second. |
| `forward` | Forward control | an input action's id | `"forward"` |  | The control that flies forward. |
| `invert_y` | Upside-down look | yes or no | `false` |  | Moving the mouse up looks down, as some players prefer. |
| `left` | Left control | an input action's id | `"left"` |  | The control that flies left. |
| `max_polar_angle` | Lowest look | number, 0 to 180 | `180.0` |  | How low it can look, as degrees down from straight up. 180 lets it look straight down. Other names: `min_pitch`, `pitch_min`. Degrees down from straight above: write 90 minus the lowest pitch (a pitch below level is negative, so -60 becomes 150). |
| `min_polar_angle` | Highest look | number, 0 to 180 | `0.0` |  | How high it can look, as degrees down from straight up. 0 lets it look straight up. Other names: `max_pitch`, `pitch_max`. Degrees down from straight above: write 90 minus the highest pitch above level. |
| `pointer_speed` | Look speed | number, 0 to 10 | `1.0` | yes | How fast moving the mouse turns the view. 1 is the usual speed. Other names: `sensitivity`, `look_sensitivity`, `mouse_sensitivity`. 1 is the usual speed. |
| `right` | Right control | an input action's id | `"right"` |  | The control that flies right. |
| `up` | Rise control | an input action's id | `"jump"` |  | The control that rises. (Needed control on a player-controlled object.) |

| Shared state | Use | On | What for |
|---|---|---|---|
| `character.vx` | keeps it; the object must carry it | its own object | Remembers its speed across. |
| `character.vy` | keeps it; the object must carry it | its own object | Remembers its rising or sinking speed. |
| `character.vz` | keeps it; the object must carry it | its own object | Remembers its speed along. |
| `look.yaw` | keeps it; the object must carry it | its own object | Remembers which way it has turned to look. |
| `look.pitch` | keeps it; the object must carry it | its own object | Remembers how far up or down it looks. |
| `progress.finished` | reads it when carried | its own object | Stops it once it has finished the game. |
| `status.move_speed` | reads it when carried | its own object | Flies at that share of its speed and boost, while a lasting effect slows or speeds it. |
| `controls.held` | reads it when carried | its own object | Its player's controls do nothing while it is held still, though they still look around. |
