---
title: "ComputeReadBack"
description: "What a compute reads back to the game."
part: "game-files"
slug: "game-files/types/computereadback"
order: 197
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ComputeReadBack

What a compute reads back to the game.  A few frames after a run, between two ticks, the game's scripts hear `list`: a `compute_read` event fires and `game.compute_reading(id)` answers it, with the tick it was heard on, the run it came from and the batch of probes it answers. A replay plays each reading back as it was first heard, on any machine, with any graphics card or none. Only a game whose worlds play alone only (`offline_only`) may read back, and a compute that came from a plugin is read only by that plugin's own scripts.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `list` | `Key` | yes | The compute's own list it reads back, at most 1,024 numbers in all (its length times its numbers an item). A compute sums a picture up into such a list itself: no picture is read straight back. |
| `every` | whole number from 0 | no | How many of the compute's runs pass from one reading to the next, from 1 (every run, the default) to 600. |
| `optional` | true or false | no | Whether the game plays on where computes can't run, as on the old browsers' WebGL2, hearing `no_compute`. Left out, such a browser refuses to start the game, saying it needs WebGPU. A run with no renderer at all, as a test's or a replay's, plays on either way: a test hears `no_compute`, a replay what was recorded. |
| `probes` | `Key` or null | no | The compute's own list a script fills with points to ask about, with `game.compute_probes(id, numbers)`, at most 1,024 numbers: the compute's next run answers them, and the reading says which batch it answers. |
