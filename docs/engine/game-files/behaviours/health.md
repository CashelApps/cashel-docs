---
title: "Health (health)"
description: "Loses health to things that hurt it, can't be hurt again for a moment after each hit, and is knocked back."
part: "game-files"
slug: "game-files/behaviours/health"
order: 450
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Health (health)

Loses health to things that hurt it, can't be hurt again for a moment after each hit, and is knocked back.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `knockback` | Knockback | number, 0 to 100 | `8.0` | yes | How hard touch damage pushes it away, in tiles (metres in 3D) a second. Weapons use their own knockback instead. An enemy stops walking while it can't be hurt, so the push shows; a 3D one with a kinematic body slides back, easing to a stop as that time runs out. |
| `most` | Most health | whole number, 1 to 999 | `3` |  | The most health it can have. Healing and coming back after a lost life fill it to here. Lowered in play, its health comes down to it. Other names: `max_health`, `hp`. Scripts may also change it in play as a Humanoid's `MaxHealth`. |
| `safe_time` | Safe after a hit | number, 0 to 30 | `1.0` | yes | How long it can't be hurt again after a hit, in seconds. Weapons hit it all the same. Other names: `invincibility`, `iframes`. Seconds safe after a hit. |
| `when_out` | When out of health | one of `remove`, `stay` | `"remove"` |  | What happens when its health runs out and it has no lives to lose: it leaves play, or it stays. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `health.points` | keeps it; the object must carry it | its own object | Its health. |
| `health.safe` | keeps it; the object must carry it | its own object | Counts down the time it can't be hurt. |
| `combat.hit_by` | changes it when carried (3D games only) | its own object | Says who last hit this body, including an AI with no player slot. |
| `combat.last_hit` | changes it when carried (3D games only) | its own object | Says how hard this body was last hit. |
| `combat.zone` | changes it when carried (3D games only) | its own object | Says which part of this body was last hit. |
| `status.damage_taken` | reads it when carried | its own object | Takes that share of every hit, from a touch, a stomp, a weapon or a bite, before its resistances and armour. |
