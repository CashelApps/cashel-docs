---
title: "ComputeList"
description: "One list of numbers a compute keeps on the graphics card."
part: "game-files"
slug: "game-files/types/computelist"
order: 194
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ComputeList

One list of numbers a compute keeps on the graphics card.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `length` | whole number from 0 | yes | How many items it holds. |
| `numbers` | whole number from 0 | no | How many numbers one item holds, each 32 bits: 4 for a `vec4f`, 8 for a struct of two. Left out, 4. WGSL rounds a struct up to its widest member, so a struct of a `vec3f` and a `f32` is 4 and one of two `vec3f` is 8. |
| `points` | `ListPoints` or null | no | Which of its items' numbers an object's `particle_list` draws as points: where each part starts. Left out, an item's first three numbers are its place, the fourth its size and the next four its colour, as far as its items hold them. |
