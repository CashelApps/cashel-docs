---
title: "Explosion"
description: "A blast, as Roblox's: Instance.new(\"Explosion\"), set its Position, BlastRadius and BlastPressure, then its Parent to workspace to set it off, once, as the call's batch ends, after its breaks."
part: "scripting"
slug: "scripting/familiar-object-names/explosion"
order: 71
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Explosion

A blast, as Roblox's: `Instance.new("Explosion")`, set its `Position`, `BlastRadius` and `BlastPressure`, then its `Parent` to `workspace` to set it off, once, as the call's batch ends, after its breaks. Every object with a body within the radius is pushed away, the pressure at the centre falling to nothing at the edge, and a breakable object pushed past its strength breaks instead. A tick sets off at most 16 blasts. Each object it breaks says so with `Broken`.

- `.Position` (Vector3, settable): Where it goes off; the world's centre until set.
- `.BlastRadius` (number, settable): How far it reaches, metres: 4 until set, up to 1,000.
- `.BlastPressure` (number, settable): Its push at the centre, newton-seconds: 500 until set, up to 1,000,000. Glass breaks at 3, brick at 40 and metal at 150, unless the object's `breakable` setting says otherwise.
- `.Parent` (any, settable): Setting it to `workspace` sets the blast off, once; it then reads `workspace`. Nil until then.
- `.Name` (string, settable): A name for the script's own use.
- `.ClassName` (string): `Explosion`.
- `.Hit`, refuses: Stops with an error: what a blast reaches is worked out as the batch ends, after the call, and a script connects only while it loads. Connect to the `Broken` event of the objects it may break instead.
