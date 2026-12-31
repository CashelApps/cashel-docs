---
title: "Seats"
description: "A seat is a place on an object where a character can sit, such as a car's driver seat or a chair."
part: "scripting"
slug: "scripting/seats"
order: 16
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Seats

A seat is a place on an object where a character can sit, such as a car's driver seat or a chair. These calls sit a character down, stand them up, say who sits where and take a vehicle's controls. Use them for vehicles, mounts and anything players ride.

## `game.sit(rider, seat)`

Seats `rider` in `seat`, as Roblox's `Seat:Sit`, by the rules a player pressing the seat's control gets in by: the rider rides at the seat, touches nothing, and in a driver's seat drives what the seat is on with its player's controls. It happens as the batch's calls end, so reads in this batch still show where everyone sat as the batch began. The engine then raises `seated` on the rider, with the seat as its source, and `occupied` on the seat, with the rider as its source: heard in this tick's events, or the next tick's when asked while hearing events. A seat an earlier request took stays taken, and the rider can't sit in what the seat is on. A tick asks for at most 32 seat changes, with `leave`.

Takes:

- `rider` (object): who gets in: a 3D object with a body, such as a player's character
- `seat` (object): a seat: an object with a `seat` setting

Returns `asked` (boolean): true when it asked: the seat was free and the rider sat nowhere as the batch began, neither leaving play; false otherwise, or when the tick has asked for 32 seat changes.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before anyone is in play to seat; or the object does not exist (see `exists`); or `seat` is not a seat, is `rider` itself, or `rider` is flat or has no body.

Added in script API 22.

## `game.leave(rider)`

Gets `rider` out of its seat at once, as setting Roblox's `Humanoid.Sit` to false does: it stands where it fits beside, behind, in front of or on top of the vehicle, and stays in when nowhere fits. The seat's door, if it has one, is flung open, to swing shut on its own over a second. Out of a moving vehicle it never stands in the vehicle's path or on top of it, and keeps the vehicle's speed across the ground, whatever the seat's `seat_exit_speed` and `seat_dive` say; a car left without its driver coasts on until it stops. It happens as the batch's calls end; the engine then raises `unseated` on the rider, with the seat as its source, and `vacated` on the seat, with the rider as its source. A tick asks for at most 32 seat changes, with `sit`.

Takes:

- `rider` (object): who gets out

Returns `asked` (boolean): true when it asked: the rider sat in a seat as the batch began; false otherwise, or when the tick has asked for 32 seat changes.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before anyone is in play to seat; or the object does not exist (see `exists`).

Added in script API 22.

## `game.seat_of(object)`

The seat an object sits in, as Roblox's `Humanoid.SeatPart`, as the batch began.

Takes:

- `object` (object): the object

Returns `seat` (object or nil): its seat; nothing when it sits nowhere.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 22.

## `game.rider_of(seat)`

Who sits in a seat, as Roblox's `Seat.Occupant`, as the batch began.

Takes:

- `seat` (object): the seat

Returns `rider` (object or nil): its rider; nothing when it is empty or is not a seat.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 22.

## `game.seat_kind(object)`

What kind of seat an object is: `driver`, whose rider drives what it is on, as Roblox's `VehicleSeat`, or `passenger`, as Roblox's `Seat`.

Takes:

- `object` (object): the object

Returns `kind` (text or nil): `driver` or `passenger`; nothing when it is not a seat.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 22.

## `game.drive(vehicle, [throttle], [steer], [brake], [handbrake], [gear], [clutch], [boost], [dive])`

The game's own code takes any of a 3D vehicle's controls: the throttle, the steering, the brake, the handbrake, the gear, the clutch, the boost and a submarine's dive, as a player's keys and the vehicle's AI driver do. The vehicle's physics still decides what happens: a car pressed hard into a bend slides, a bike leans and is kept upright by its rider, a boat turns by its rudder and a lorry pulls its trailer. The controls a call gives are the code's from this tick's driving on, until a later call changes them; each one it leaves out or gives as nil is let go, and the vehicle's AI driver, if it has one, drives it again. So steer from code and leave the pedals to the driver to keep the gap to the car ahead, or give every control to drive it all. A player in its driver's seat drives it all over the code; the code drives over the AI driver. The handbrake and the boost are held only while true. A number out of its range is brought into it. An engine that is off starts when the code presses the throttle, as an AI driver's does. It takes effect as the batch's calls end, and is saved with the game, comes back with a rollback and reaches every player; in a big shared world only the server's scripts drive. When the object is not a vehicle the engine drives, the game's problems say so. It costs about 0.7 µs of work.

Takes:

- `vehicle` (object): the 3D vehicle
- `throttle` (number, optional): from -1 (full back) to 1 (full ahead)
- `steer` (number, optional): from -1 (full left) to 1 (full right)
- `brake` (number, optional): from 0 to 1
- `handbrake` (boolean, optional): held while true
- `gear` (integer, optional): a whole number from -1 (reverse) through 0 (neutral) to 10; only a manual gearbox takes it, as an automatic one picks its own
- `clutch` (number, optional): from 0 (engaged) to 1 (fully down)
- `boost` (boolean, optional): held while true
- `dive` (number, optional): a submarine's: from -1 (full up) to 1 (full down)

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, before play begins; or the object does not exist (see `exists`); or the object is flat; or a number is not a number or not finite, a flag is not true or false, or the gear is not a whole number from -1 to 10; or this tick already made as many changes as it may.

Added in script API 87.
