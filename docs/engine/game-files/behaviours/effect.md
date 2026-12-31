---
title: "Effect (effect)"
description: "Makes this object a lasting effect, like poison, burning, a slow or a boost, that anything with status can carry."
part: "game-files"
slug: "game-files/behaviours/effect"
order: 443
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Effect (effect)

Makes this object a lasting effect, like poison, burning, a slow or a boost, that anything with `status` can carry. Keep the object out of play with `template` on. A `damage`, a `weapon` or a `creature`'s bite gives it with `gives`.

Other name: `status_effect`.

Other name: `buff`.

Other name: `debuff`.

Other name: `damage_over_time`.

Other name: `stun`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `a_second` | Points a second | number, -1000000 to 1000000 | `0.0` |  | Points one stack adds to the bar every second. Below 0 takes them, as poison does. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `by` | To | whole number, 0 to 1000 | `100` |  | What one stack scales it to, in percent: 60 is a slow to 60%, 150 a boost to 150%. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `damage_type` | Damage type | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `""` |  | A name like `fire` or `poison` for health this effect takes. The carrier's `resists` changes that loss. Empty gives plain damage. Armour and worn items do not absorb lasting effects. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `holds_still` | Holds still | yes or no | `false` |  | Whether its carrier is held still while it lasts, as a stun or a frozen body is: it can't walk, jump, fly, attack, grab or build, and whatever moves or attacks by itself stops too. It still falls, is pushed and is hurt, and a player still looks around. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `lasts` | Lasts | number, 0 to 3600 | `5.0` |  | How long it lasts, in seconds. 0 lasts until something takes it away. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `most_stacks` | Most stacks | whole number, 1 to 99 | `5` |  | The most stacks, or the most lengths of time, giving it again builds up. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `scales` | Scales | one of `nothing`, `move_speed`, `damage_dealt`, `damage_taken` | `"nothing"` |  | What it scales while it lasts: how fast its carrier moves (walking, running, swimming, climbing and flying, every mover's top speeds but not its jumps or falls), the damage its carrier deals, or the damage its carrier takes (before resistances and armour). The scale is kept in `status`, where a screen or script reads it too. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stacks` | Given again | one of `refresh`, `add_time`, `add_strength` | `"refresh"` |  | What giving it again does: refresh (its time starts again), add_time (its time is added, up to `most_stacks` times its length) or add_strength (one more stack, up to `most_stacks`, and its time starts again). Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stat` | Changes the bar | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar it changes every second while it lasts: `health`, or a bar the game names with `stat`. Empty changes none. Fixed while the game plays: others read it from the game itself, not from the one object. |
