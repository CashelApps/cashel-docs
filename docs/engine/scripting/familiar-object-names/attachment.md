---
title: "Attachment"
description: "A point and an axis on a part, where a constraint joins it, as Roblox's: Instance.new(\"Attachment\", part), made in a call."
part: "scripting"
slug: "scripting/familiar-object-names/attachment"
order: 100
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Attachment

A point and an axis on a part, where a constraint joins it, as Roblox's: `Instance.new("Attachment", part)`, made in a call. Moving one moves the joints the call made with it. One from a constraint a lookup found is where that joint holds its part, and can't move. A model's bones, which `FindFirstChildOfClass("Attachment")` finds, move with its animation and join nothing.

- `.Position` (Vector3, settable): Where it is in its part's own space, metres: (0, 0, 0) is the part's middle.
- `.Axis` (Vector3, settable): The way a hinge turns or a slider slides, in its part's own space: (1, 0, 0) until set.
- `.Orientation` (Vector3, settable): Its turn in its part's own space, degrees: setting it points its `Axis` along the turned x axis.
- `.WorldPosition` (Vector3, settable): Where it is in the world, metres.
- `.WorldAxis` (Vector3): Its `Axis` in the world.
- `.Parent` (Part?, settable): The part it is on.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): `Attachment`.
- `:Destroy()`: Takes it off its part, and the joints the call made with it out of play.
- `:IsA(class: string)`: True for `"Attachment"` and `"Instance"`.
- `.WorldCFrame` (CFrame): A model's named point's: a model's named points are Attachments too, and `obj:FindFirstChild("muzzle")` inside a call finds one its maker named (`muzzle`, `grip`, `sight`) or a standard character point (`rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight`, `hat`), which every skeleton has. It has `Name`, `Parent`, `ClassName`, `WorldCFrame`, `WorldPosition`, `IsA` and `GetFullName`, and can't be changed: what hangs on it is moved with a `Tool`'s `Grip`. This is where the point is in the world this tick and how it is turned, posed with its model as a bone's `TransformedWorldCFrame` is, the same on every player's machine. A point of a thing held in a hand is where the hand holds it: `rifle:FindFirstChild("muzzle").WorldCFrame` is where a shot leaves the barrel, whatever the character is doing. Read it inside a call; a tick's scripts read at most 1,024 posed bones and points. `TransformedWorldCFrame` reads the same. `game.point`.
- `:GetFullName()`: A model's named point's: its object's name, a dot and its own name.
