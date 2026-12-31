---
title: "ComputeStep"
description: "One step of a compute: one compute shader run over a picture or list."
part: "game-files"
slug: "game-files/types/computestep"
order: 199
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ComputeStep

One step of a compute: one compute shader run over a picture or list.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `shader` | `ShaderId` | yes | The game's compute shader it runs. |
| `bind` | map of `Key` | no | Shader names bound by hand: the shader's variable to the compute's picture or list. A variable named as a picture or list is, with or without a usual prefix or suffix (such as `_in`, `_out`, `_prev`, `_next`, `_texture`, `prev_` or `next_`), needs no entry. |
| `entry` | text or null | no | Which of the shader's `@compute` functions it runs. Left out, the shader's only one. |
| `groups` | 3 × whole number from 0 or null | no | How many groups it runs along x, y and z, as WebGPU's `dispatchWorkgroups` takes them, in place of `over`. |
| `over` | `Key` or null | no | The picture or list it covers: the step runs enough groups to reach every pixel or item. Left out, the one picture or list the step writes. |
| `times` | whole number from 0 | no | How many times in a row it runs, from 1 (the default), each time reading what the time before wrote. |
