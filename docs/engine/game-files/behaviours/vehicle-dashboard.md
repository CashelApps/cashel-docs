---
title: "Dashboard (vehicle.dashboard)"
description: "Keeps a physics car's speed, pedals and steering where the screen can show them, as a car game's speedometer: show them with text such as {car.dashboard.speed} km/h."
part: "game-files"
slug: "game-files/behaviours/vehicle-dashboard"
order: 488
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Dashboard (vehicle.dashboard)

Keeps a physics car's speed, pedals and steering where the screen can show them, as a car game's speedometer: show them with text such as {car.dashboard.speed} km/h. Put it on the car.

It has no settings.

| Shared state | Use | On | What for |
|---|---|---|---|
| `dashboard.speed` | keeps it; the object must carry it | its own object | Keeps its speed in kilometres an hour. |
| `dashboard.speed_mph` | keeps it; the object must carry it | its own object | Keeps its speed in miles an hour. |
| `dashboard.throttle` | keeps it; the object must carry it | its own object | Keeps how far the throttle is pressed, out of 100. |
| `dashboard.brake` | keeps it; the object must carry it | its own object | Keeps how far the brake is pressed, out of 100. |
| `dashboard.clutch` | keeps it; the object must carry it | its own object | Keeps how far the clutch is pressed, out of 100. |
| `dashboard.steer` | keeps it; the object must carry it | its own object | Keeps how far it steers, from -100 (full left) to 100 (full right). |
| `dashboard.handbrake` | keeps it; the object must carry it | its own object | Keeps whether the handbrake is on. |
| `dashboard.reversing` | keeps it; the object must carry it | its own object | Keeps whether it is going backwards. |
| `dashboard.rpm` | keeps it; the object must carry it | its own object | Keeps its engine speed in revolutions a minute. |
| `dashboard.gear` | keeps it; the object must carry it | its own object | Keeps the gear it is in: -1 reverse, 0 neutral, 1 and up forward. |
| `dashboard.fuel` | keeps it; the object must carry it | its own object | Keeps the fuel or charge it has left, out of 100; 100 when it never runs out. |
| `dashboard.turbo` | changes it when carried | its own object | Keeps its turbo or supercharger's boost in kilopascals above the air's pressure, 100 to a bar; 0 without one. |
| `dashboard.abs` | keeps it; the object must carry it | its own object | Keeps whether its anti-lock brakes let a brake off last tick. |
| `dashboard.traction` | keeps it; the object must carry it | its own object | Keeps whether its traction control cut the engine or braked a spinning wheel last tick. |
| `dashboard.stability` | keeps it; the object must carry it | its own object | Keeps whether its stability control braked a wheel last tick. |
| `dashboard.boost` | changes it when carried | its own object | Keeps how full its boost meter is, out of 100, when its dashboard state has the field; 0 when it has no boost. |
| `dashboard.boosting` | changes it when carried | its own object | Keeps whether its boost fired last tick, when its dashboard state has the field. |
