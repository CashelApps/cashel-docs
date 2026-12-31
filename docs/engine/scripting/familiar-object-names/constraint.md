---
title: "Constraint"
description: "A joint between two parts, as Roblox's constraints, made in a call with Instance.new: a WeldConstraint holds its Part0 and Part1 fast, and a HingeConstraint (a door), BallSocketConstraint (a shoulder), PrismaticConstraint (a drawer), RopeConstraint or SpringConstraint joins the parts its…"
part: "scripting"
slug: "scripting/familiar-object-names/constraint"
order: 101
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Constraint

A joint between two parts, as Roblox's constraints, made in a call with `Instance.new`: a `WeldConstraint` holds its `Part0` and `Part1` fast, and a `HingeConstraint` (a door), `BallSocketConstraint` (a shoulder), `PrismaticConstraint` (a drawer), `RopeConstraint` or `SpringConstraint` joins the parts its `Attachment0` and `Attachment1` are on, turning or sliding along `Attachment0`'s `Axis`. The joint is made once it has both ends and a `Parent`, comes into play as the tick ends, and is saved with the game and comes back with a rollback; it goes when either part leaves play, or with `Destroy`. A change to it lands as the tick ends. `part:GetJoints()` and `part:FindFirstChildOfClass("HingeConstraint")` find joints in play, the scene's too. A tick makes, removes or changes joints at most 512 times. Joints that are there from the start go in the scene, with its `joint_kind` setting. In a 2D game each joins two flat parts, but for `BallSocketConstraint`: a hinge does its job there, turning in the plane.

- `.Enabled` (boolean, settable): Whether it holds: true until set.
- `.Active` (boolean): Whether its joint is in play and holding.
- `.Parent` (any, settable): Where it is kept: setting it to a part or `workspace` makes the joint once both ends are set, and to nil removes it.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): Its class, such as `HingeConstraint`.
- `.Part0` (Part?, settable): A `WeldConstraint`'s first part: a part in play or a copy the call has placed.
- `.Part1` (Part?, settable): A `WeldConstraint`'s second part.
- `.Attachment0` (Attachment?, settable): Any other constraint's first `Attachment`: its point, and the axis a hinge turns about or a slider slides along.
- `.Attachment1` (Attachment?, settable): Its second `Attachment`: the joint pulls it to the first.
- `.LimitsEnabled` (boolean, settable): A hinge's or a slider's: whether it stops at its limits.
- `.LowerAngle` (number, settable): A hinge's lowest angle, degrees from -180 to 180: -45 until set. `UpperAngle` is its highest, 45 until set.
- `.UpperAngle` (number, settable): A hinge's highest angle.
- `.LowerLimit` (number, settable): A slider's lowest place, metres from where it was made: 0 until set. `UpperLimit` is its highest, 5 until set.
- `.UpperLimit` (number, settable): A slider's highest place.
- `.Length` (number, settable): A rope's longest, metres: how far apart its attachments are when it is made, until set.
- `.FreeLength` (number, settable): How long a spring rests, metres: how far apart its attachments are when it is made, until set.
- `.Stiffness` (number, settable): How hard a spring pulls, newtons a metre: 100 until set.
- `.Damping` (number, settable): How much a spring damps, newton seconds a metre: 5 until set.
- `.CurrentAngle` (number): A hinge's angle now, degrees, as the batch began.
- `.CurrentPosition` (number): A slider's place now, metres, as the batch began.
- `.CurrentDistance` (number): How far apart a rope's attachments are now, metres.
- `.CurrentLength` (number): How long a spring is now, metres.
- `:Destroy()`: Takes its joint out of play as the tick ends.
- `:IsA(class: string)`: True for its class, `"Constraint"` and `"Instance"`.
