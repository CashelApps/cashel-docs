---
title: "Spawner (spawner)"
description: "Makes copies of another object every so often, such as enemies coming out of a cave."
part: "game-files"
slug: "game-files/behaviours/spawner"
order: 479
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Spawner (spawner)

Makes copies of another object every so often, such as enemies coming out of a cave.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `clear_spot` | Only in a clear place | yes or no | `false` |  | Puts each copy in the nearest clear place to where copies appear: standing on the ground or a platform and touching nothing solid, in 2D and 3D. When no place nearby is clear, it waits its time and tries again. Off, copies appear exactly where they are told to. |
| `every` | Every | number, 0.05 to 3600 | `3.0` | yes | The time between copies, in seconds. The first comes at once. |
| `most_alive` | Most at once | whole number, 1 to 100 | `3` |  | It waits while this many copies of the object are in play. Other names: `max_alive`, `max_count`. |
| `object` | Copies | an object in the scene | none |  | The object it makes copies of. |
| `offset` | Where copies appear | across and up, each -1000 to 1000 | `vec(0.0, 0.0)` |  | Where copies appear, measured from the spawner's middle, in tiles. |
| `offset_3d` | Where copies appear in 3D | x, y and z, each -1000 to 1000 | `vec3(0.0, 0.0, 0.0)` |  | In a 3D game, where copies appear, measured from the spawner's middle in metres. It turns with the spawner, so minus z is ahead of it. |
| `speed` | Starting speed | across and up, each -1000 to 1000 | `vec(0.0, 0.0)` |  | The speed each copy starts with, in tiles a second, if it has a dynamic body. |
| `speed_3d` | Starting speed in 3D | x, y and z, each -1000 to 1000 | `vec3(0.0, 0.0, 0.0)` |  | In a 3D game, the speed each copy starts with, in metres a second, if it has a moving body. It turns with the spawner, so minus z is the way the spawner faces. |
| `total` | Total | whole number, 0 to 100000 | `0` |  | How many copies it makes in all. 0 never stops. |
| `wave_of` | Feeds the waves of | an object in the scene | none |  | The object with the waves behaviour whose waves this spawner feeds: it makes copies only while a wave has copies still to come. A spawner on the same object as waves feeds it with nothing set here. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `spawner.wait` | keeps it; the object must carry it | its own object | Counts down to the next copy. |
| `spawner.made` | keeps it; the object must carry it | its own object | Counts the copies it has made. |
