---
title: "ParticleEmitter"
description: "An object's particle emitter, as Roblox's: part:FindFirstChildOfClass(\"ParticleEmitter\"), found in a call or while the script loads."
part: "scripting"
slug: "scripting/familiar-object-names/particleemitter"
order: 75
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ParticleEmitter

An object's particle emitter, as Roblox's: `part:FindFirstChildOfClass("ParticleEmitter")`, found in a call or while the script loads. An object has one when the Game document gives it a `particle_emitter` recipe, which holds its look; `Instance.new` can't make one. A script turns it on and off, sets its rate and starts bursts, over `game.emitter`, `game.set_emitter` and `game.emit_particles`, on the first 4,096 emitters by uid. What it does is game state: saved, rolled back and the same on every player's machine, so a campfire lit by a script burns for everyone. How many particles a burst starts, and on which tick, is the same every run; where each one flies is only drawn.

- `.Enabled` (boolean, settable): Whether it emits on its own: as the recipe's `enabled` until set.
- `.Rate` (number, settable): Particles it starts a second while enabled, from 0 to 10,000: as the recipe's `rate` until set.
- `:Emit(count: number?)`: Starts a burst of `count` particles, 16 when left out, a whole number from 0 to 10,000, at the end of the tick, enabled or not. A tick starts at most 64 bursts across every emitter; past them `Emit` does nothing. Not in the start-up step.
- `.Parent` (Part): The object it emits from.
- `.Name` (string): `ParticleEmitter`.
- `.ClassName` (string): `ParticleEmitter`.
- `:IsA(class: string)`: True for `"ParticleEmitter"` and `"Instance"`.
