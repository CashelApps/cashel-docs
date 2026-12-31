---
title: "TerrainSample"
description: "The ground at one place: what Terrain:Sample returns, read from the ground as the call has it, the same on every machine."
part: "scripting"
slug: "scripting/familiar-object-names/terrainsample"
order: 88
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TerrainSample

The ground at one place: what `Terrain:Sample` returns, read from the ground as the call has it, the same on every machine.

- `.Height` (number): The ground's height there.
- `.Position` (Vector3): The place on the ground: the x and z asked about, at its height.
- `.Normal` (Vector3): The way the ground faces, one long.
- `.Slope` (number): How steep it is, degrees from level.
- `.Material` (any): Its `Enum.Material`, from the nearest sample; `Air` is a hole.
- `.Instance` (Part?): The terrain's object.
- `.Wetness` (number): How much rain gathers there, 0 to 1, as `game.terrain_water` says. On a big terrain a water read can cost more: up to about 0.15 µs for each of its samples.
- `.WaterDistance` (number): Metres along the ground to water; 0 under it and `math.huge` when there is none.
- `.WaterDepth` (number): How deep water stands there; 0 when dry.
