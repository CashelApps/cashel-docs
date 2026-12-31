---
title: "Boats"
description: "This guide makes boats, ships, submarines and cars that drive into water."
part: "making-games"
slug: "making-games/boats"
order: 122
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Boats

This guide makes boats, ships, submarines and cars that drive into water. Read it before adding anything that floats.

Boats, ships and submarines: a boat is a physics vehicle like a car, `vehicle` `boat` on a `dynamic` body facing -z, that a `water` object floats by its weight. Never place or push a boat from a script, each tick or as a `kinematic` body: a script sails one through its own helm with `game.drive`, as the end of this guide shows.

### The hull, its weight and its draft

Give the hull a `collider`, `hull` to collide by its model's own shape (the `colliders` guide) or a `box` round the hull, its `collider_size` and `collider_offset` putting the box's top at the deck, and its `mass`: a model collides only by its `collider`, and a boat with none weighs nothing, hangs still as the waves pass through it and lets what lands on it fall through the deck. A box is fuller than a real hull, so a hull box of about 350 kilograms a cubic metre floats at a real boat's draft. Place the boat with its deck at the water and it starts at rest at its waterline, worked out from its boxes and weight, as any floating thing placed touching the surface does (`float_start`). Set its `centre_of_mass` at the waterline amidships, lower for a sailing boat's keel: with its weight spread evenly through its boxes it rolls much further on a swell. Make a cabin a held object with a `part` body, a box with a low `density` (about 100).

### Propellers, rudders and the helm

A boat holds its working parts as a car holds its wheels: objects with no body, placed where each is and facing the way the boat goes. A `propeller` (or water jet) goes under the water at the stern, with `propeller_power` in kilowatts (the boat's `engine_power` shared out unless set) and `propeller_steer` degrees for an outboard motor or a jet ski's jet, which steers by swinging; a `rudder` goes just behind it, with `fin_area` in square metres (about 0.1 for a small boat, 10 for a ship); a submarine has a `dive_plane` each side at the bow or stern, and a hydrofoil a `foil` under its hull. Put a driver `seat` at the helm (on a jet ski at the rider's hip over the saddle, with handlebars and a `footrest` across its footwells as the `bikes` guide gives a motorbike, one by each seat): forward drives it ahead, back runs its propellers astern to stop it and then backs it, left and right steer, and with nobody at the helm it drifts with the wind, waves and current. Its hull slides along easily and sideways hardly at all (`hull_keel`, 1 unless set; less for a raft) and drags harder past its hull speed; `hull_planing_speed` (about 8 for a speedboat) lifts a fast hull onto the water.

### Flooding, sinking and being put back

An open boat floods when the water comes over its deck or it capsizes, and enough water aboard sinks it; `hull_pump` takes water out. With `vehicle_reset` `put_back` a boat that lies capsized for a second, or whose whole hull stays under the water for a second (a submarine never), raises `vehicle_crashed` (text `upset` or `water`) and a second later is put back level and still where it last floated upright, emptied of the water it took on, raising `vehicle_put_back`; `event` only raises it. A hole its rules made (`leak`) still lets water in until the game mends it on `vehicle_put_back`. An amphibious car is put back afloat where it last swam, or on its wheels where it last drove.

### Submarines, sails and amphibious cars

A submarine has `hull_sealed` and `ballast`, the water its tanks hold, more than the water its hull pushes aside less its weight: holding the game's `dive` action (or crouch) floods them, `rise` (or jump) blows them, and let go under the water it holds its depth. A car holding a `propeller` is amphibious: it drives into the water, swims, and climbs out up a ramp on its wheels. For the game's rules, declare a `car` state with `ballast` (0 to 1), `flooded` (kilograms aboard), `leak` (kilograms a second a hole lets in) and `depth` (metres under the surface) number fields: the engine shows each as it plays, and a script that sets `leak`, `ballast` or `flooded` changes the boat. A sail is the hull's own `sail_area`, with the world's `wind_physics` on; for now it catches the wind only while nobody sits at the helm. Playtest it with the route agent's `steer` set to `keys`, and take_game_screenshot it at speed and turning: sitting at its waterline, propeller and rudder under the surface, nothing sunk through the deck.

### A boat a script sails

A boat the game's own rules sail (a ferry, a patrol boat, a rival, a fishing boat on its rounds) is the same physics boat, its script taking its helm with `game.drive`, never pushing or placing its hull: the throttle drives its propellers, from -1 astern to 1 ahead, and the steering swings its rudder, from -1 to port to 1 to starboard, so it turns, heels and slows as the water lets it. A call holds what it gives until a later one changes it, and `game.drive(boat)` lets go, to drift. Like every numbered `game.` function that takes an object, it takes `script.Parent` or any other object the script holds, and a player in the boat's driver's seat sails it over the script. Its buoys are any objects the script finds by name in `workspace`, such as the Buoy1, Buoy2 and Buoy3 this one sails round in turn; tune its 15 (how near a buoy counts as reached) and its 0.4 (how far it slows for a turn) to the boat:

```luau
-- scripts/boat.luau: the boat sails round its buoys in turn, steering for each with its rudder.
local boat = script.Parent
-- How many buoys it sails round: Buoy1, Buoy2 and Buoy3.
local BUOYS = 3

game:GetService("RunService").Heartbeat:Connect(function(dt)
    -- The buoy it heads for is kept on the boat, 0 until it is set: a
    -- script keeps nothing of its own from one tick to the next.
    local heading_for = math.max(boat:GetAttribute("buoy") or 0, 1)
    local buoy = workspace["Buoy" .. heading_for]
    local to = buoy.Position - boat.Position
    to = Vector3.new(to.X, 0, to.Z)
    if to.Magnitude < 15 then
        -- Reached it: on to the next, and round again after the last.
        boat:SetAttribute("buoy", heading_for % BUOYS + 1)
        return
    end
    local way = to.Unit
    -- Positive while the buoy lies to starboard: full rudder once it is
    -- about 30 degrees off the bow.
    local steer = math.clamp(boat.CFrame.RightVector:Dot(way) * 2, -1, 1)
    -- Ahead at full while it points near the buoy, slower through a turn.
    local throttle = if boat.CFrame.LookVector:Dot(way) > 0.7 then 1 else 0.4
    game.drive(boat, throttle, steer)
end)
```
