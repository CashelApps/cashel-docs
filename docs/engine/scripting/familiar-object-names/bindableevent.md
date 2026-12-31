---
title: "BindableEvent"
description: "An event with arguments, as Roblox's: Instance.new(\"BindableEvent\") with a Name, made in each script that fires or hears it, since scripts share no memory: two with the same Name, any case, are the same event."
part: "scripting"
slug: "scripting/familiar-object-names/bindableevent"
order: 103
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# BindableEvent

An event with arguments, as Roblox's: `Instance.new("BindableEvent")` with a `Name`, made in each script that fires or hears it, since scripts share no memory: two with the same `Name`, any case, are the same event. `Fire(...)` in a rule hands its arguments to the functions connected to `Event` in the game's rules; fired from an object's script, to those in the rules and in that object's own script, not in other objects' scripts. The arguments are numbers, text, booleans, nil, tables of them, `Vector3`, `Color3` and objects, up to 1,024 bytes in all; a function can't be sent. Each `Fire` is one of the tick's 64 events, heard the same tick, and the same on every machine and after a rollback.

- `.Name` (string, settable): The event's name, `BindableEvent` until set. Set before `Event` is read: it can't change after.
- `.ClassName` (string): `BindableEvent`.
- `.Parent` (any, settable): Where the script keeps it; it changes nothing.
- `.Event` (event): Hears, with its arguments, each `Fire` of an event with this `Name` that reaches this script: in a rule every one, in an object's script its own. Connect while the script loads.
- `:Fire(...any)`: Sends the arguments to the functions connected to `Event` in the rules and, fired from an object's script, in that script.
- `:IsA(class: string)`: True for `"BindableEvent"` and `"Instance"`.
