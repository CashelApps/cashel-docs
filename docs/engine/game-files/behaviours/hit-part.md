---
title: "Hit part (hit_part)"
description: "One part of a body a weapon can hit: a box, ball or capsule placed on the body, with its own share of damage."
part: "game-files"
slug: "game-files/behaviours/hit-part"
order: 452
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Hit part (hit_part)

One part of a body a weapon can hit: a box, ball or capsule placed on the body, with its own share of damage. A body may carry several. They count when the body's hit zones are judged `from` `parts`, and beside the parts made from its bones when judged `from` `bones`, where a hit part a shot strikes wins over a bone's.

Other name: `hitbox_part`.

Other name: `weak_spot`.

Other name: `weak_point`.

Other name: `body_part`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `bone` | Bone | one of the model's hit bones by exact or standard name, or empty | `""` |  | The model's hit bone it rides, by its exact or standard name. Its `position` and `rotation` are then in that bone's space. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `grow` | Grow | number, 0 to 0.5 | `0.0` |  | Metres added all round, to make it easier to hit. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `percent` | Damage share | whole number, 0 to 1000 | `100` | yes | The share of a weapon's damage it takes, in percent. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `position` | Position | x, y and z, each -1000 to 1000 | `vec3(0.0, 0.0, 0.0)` |  | Its middle, metres, in the body's own space before the body's scale. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `rotation` | Rotation | x, y and z, each -360 to 360 | `vec3(0.0, 0.0, 0.0)` |  | Its turn, degrees about x, y and z, read as an object's rotation is. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `shape` | Shape | one of `box`, `sphere`, `capsule` | `"box"` |  | Its shape. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `size` | Size | x, y and z, each 0.01 to 100 | `vec3(0.5, 0.5, 0.5)` |  | Metres. A box: width, height, depth. A sphere: x is its diameter. A capsule: x is its diameter and y its whole height, ends included, along its own y. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `zone` | Zone | one of `head`, `body`, `limb` | `"body"` |  | What `combat.zone` says when it is struck. Fixed while the game plays: others read it from the game itself, not from the one object. |
