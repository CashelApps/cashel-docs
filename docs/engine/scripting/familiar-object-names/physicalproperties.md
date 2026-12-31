---
title: "PhysicalProperties"
description: "What a body is made of, as Roblox's: a part's CustomPhysicalProperties."
part: "scripting"
slug: "scripting/familiar-object-names/physicalproperties"
order: 99
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PhysicalProperties

What a body is made of, as Roblox's: a part's `CustomPhysicalProperties`. It can't be changed: make another.

- `PhysicalProperties.new(density: number, friction: number, elasticity: number, frictionWeight: number?, elasticityWeight: number?)`: What a body is made of: its density in grams a cubic centimetre (water is 1, wood about 0.6, steel 7.8), from 0.0001 to 100; how much it grips, from 0 for ice to 10; and how much it bounces, from 0 to 1. The weights, 1 when left out, are kept on the value only: two bodies touching grip and bounce by the average of theirs.
- `.Density` (number): Grams a cubic centimetre.
- `.Friction` (number): How much it grips.
- `.Elasticity` (number): How much it bounces.
- `.FrictionWeight` (number): As it was made; 1 when left out.
- `.ElasticityWeight` (number): As it was made; 1 when left out.
