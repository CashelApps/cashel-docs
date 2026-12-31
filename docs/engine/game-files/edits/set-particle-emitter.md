---
title: "set_particle_emitter"
description: "Create or replace a particle emitter recipe for a 2D or 3D game."
part: "game-files"
slug: "game-files/edits/set-particle-emitter"
order: 65
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_particle_emitter

Create or replace a particle emitter recipe for a 2D or 3D game. Objects use it through their `particle_emitter` setting. Write Roblox `ParticleEmitter` settings in snake_case.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `definition` | `ParticleEmitter` | yes | The whole recipe. |
| `emitter` | `EmitterId` | yes | The recipe. |
