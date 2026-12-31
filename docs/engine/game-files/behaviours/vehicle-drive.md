---
title: "Driving (vehicle.drive)"
description: "Drives like an arcade car for the player who controls it: speeds up, brakes, reverses and steers, turning only while it rolls and faster as it speeds up, to half its top speed, with no wheel objects, tyres or springs."
part: "game-files"
slug: "game-files/behaviours/vehicle-drive"
order: 489
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Driving (vehicle.drive)

Drives like an arcade car for the player who controls it: speeds up, brakes, reverses and steers, turning only while it rolls and faster as it speeds up, to half its top speed, with no wheel objects, tyres or springs. Needs a kinematic body with a collision shape: its built-in shape, or a collider such as box when it shows a model. For real handling with wheels, tyres and springs, or for traffic that drives along lanes, make a physics car instead: vehicle set to car on a dynamic body holding its wheels. Never put it on a physics car: a car's dynamic body ignores it, so its settings change nothing there. Take it off and tune the car instead.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acceleration` | Acceleration | number, 0 to 200 | `8.0` | yes | How quickly it speeds up, in metres a second each second. Other names: `accel`, `ground_acceleration`, `grip`. |
| `back` | Brake control | an input action's id | `"back"` |  | The control that brakes, then reverses. |
| `braking` | Braking | number, 0 to 500 | `20.0` | yes | How quickly the brake slows it, in metres a second each second. |
| `drag` | Rolling to a stop | number, 0 to 200 | `3.0` | yes | How quickly it slows with nothing pressed, in metres a second each second. |
| `forward` | Accelerate control | an input action's id | `"forward"` |  | The control that drives forward. |
| `left` | Steer left control | an input action's id | `"left"` |  | The control that steers left. |
| `max_speed` | Top speed | number, 0 to 200 | `20.0` | yes | Its top speed forward, in metres a second. |
| `reverse_speed` | Reversing speed | number, 0 to 100 | `5.0` | yes | Its top speed backwards, in metres a second. |
| `right` | Steer right control | an input action's id | `"right"` |  | The control that steers right. |
| `turn_rate` | Steering | number, 0 to 720 | `90.0` | yes | How fast it turns at speed, in degrees a second. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `vehicle.speed` | keeps it; the object must carry it | its own object | Remembers its speed. |
| `vehicle.fall` | keeps it; the object must carry it | its own object | Remembers how fast it falls. |
| `look.yaw` | changes it when carried | its own object | Turns its look with it, so a third-person camera stays behind. |
| `progress.finished` | reads it when carried | its own object | Stops it once it has finished the game. |
| `status.move_speed` | reads it when carried | its own object | Drives at that share of its top speeds forwards and in reverse, while a lasting effect slows or speeds it. |
| `controls.held` | reads it when carried | its own object | Its driver's controls do nothing while it is held still, so it rolls to a stop. |
