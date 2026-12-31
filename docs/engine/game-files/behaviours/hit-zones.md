---
title: "Hit zones (hit_zones)"
description: "Splits a character's body into its head, body, and arms and legs, so a weapon's hit on each takes its own share of health: a head shot hurts more."
part: "game-files"
slug: "game-files/behaviours/hit-zones"
order: 453
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Hit zones (hit_zones)

Splits a character's body into its head, body, and arms and legs, so a weapon's hit on each takes its own share of health: a head shot hurts more.

Other name: `hitbox`.

Other name: `hitboxes`.

Other name: `hurtbox`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `body` | Body damage | whole number, 0 to 1000 | `100` |  | How much of a weapon's damage a hit on the body takes, in percent. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `from` | Judged from | one of `height`, `parts`, `bones` | `"height"` |  | What a hit is judged against: `height` is the body's collider with the part guessed from how high the hit lands; `parts` is the body's own `hit_part`s, and a shot that meets none of them misses. `bones` is each main bone of the body's model, struck where its surface is drawn and moving with its animation. The world's `hit_boxes` can judge a whole game one way: `bones` judges `height` from the bones, and `simple` judges every body's `hit_zones` from its height. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `grow` | Grow | number, 0 to 0.5 | `0.0` | yes | Metres added round every part made from bones, to make hits more forgiving. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `head` | Head damage | whole number, 0 to 1000 | `200` | yes | How much of a weapon's damage a hit on the head takes, in percent. Other name: `headshot_multiplier`. A multiple becomes a percent: headshot_multiplier 2 is head 200. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `head_grow` | Head grow | number, 0 to 0.5 | `0.0` | yes | Metres added round head parts made from bones, on top of `grow`. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `head_height` | Head | number, 0 to 0.5 | `0.15` |  | How much of its height, from the top, is its head, as a share from 0 to 0.5. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `leg_height` | Legs | number, 0 to 0.9 | `0.45` |  | How much of its height, from the bottom, is its legs, as a share from 0 to 0.9. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `limbs` | Arm and leg damage | whole number, 0 to 1000 | `75` |  | How much of a weapon's damage a hit on an arm or leg takes, in percent. A shot at the side of the body, out past most of its width, strikes an arm. Fixed while the game plays: others read it from the game itself, not from the one object. |
