---
title: "Damage (damage)"
description: "Hurts what it touches: players, everything but players, or everyone."
part: "game-files"
slug: "game-files/behaviours/damage"
order: 439
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Damage (damage)

Hurts what it touches: players, everything but players, or everyone. Use it on enemies, spikes and projectiles. Touches come from physics, so it needs a body: an enemy's moving one (kinematic in 3D), or a spike's fixed one (static in 3D) with sensor on to be walked into.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `amount` | Damage | whole number, 0 to 999 | `1` |  | How much health each hit takes. |
| `damage_type` | Damage type | a lower-case name the game makes up, letters, digits and `_`, such as `head` or `damage_bonus`; empty for none | `""` |  | The type of its damage, a name the game makes up, like fire or poison: what `resists`, and worn things with `resists`, take a share of. Empty is plain damage, which nothing resists. |
| `gives` | Gives the effect | an object in the scene | none |  | The effect it gives: the object that carries `effect`. What takes it needs `status`. It is given to what it hurts; with `amount` 0 it only gives the effect, every tick it touches, as mud that slows does: it hurts nothing, pushes nothing and starts no safe time. A car or crate with `status` and no `health` is only given it, every tick it touches, whatever the `amount`; `hurts` `others` or `everyone` reaches one no player controls. |
| `hurts` | Hurts | one of `players`, `others`, `everyone`, `enemies`, `friends` | `"players"` |  | Who it hurts: players, everything but players, or everyone; enemies is everyone but its own team (a body with no team is hurt), and friends is only its own team. A team is `team.number`; 0 is none. |
| `stomp` | Can be stomped | yes or no | `false` |  | Landing on top of it hurts it instead, and bounces whoever landed. |
| `stomp_bounce` | Stomp bounce | number, 0 to 100 | `10.0` | yes | How fast a stomp bounces whoever landed, upward, in tiles (metres in 3D) a second. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `team.number` | reads it when carried | the objects it acts on | The side of whoever hurts and of what is hit, for `hurts` `enemies` and `friends` and the world's `friendly_fire`. |
| `armour.points` | changes it when carried | the objects it acts on | Wears down the armour of what it touches, when that armour takes touches. |
| `character.vx` | changes it when carried | the objects it acts on | Knocks a 3D character back. |
| `character.vy` | changes it when carried | the objects it acts on | Bounces a 3D character that stomps it. |
| `character.vz` | changes it when carried | the objects it acts on | Knocks a 3D character back. |
| `status.give` | changes it when carried | the objects it acts on | Gives its effect to what it hurts or touches. |
| `status.giver` | changes it when carried | the objects it acts on | Says who gave the effect. |
| `tally.hurt_by1` | changes it when carried | the objects it acts on | Puts whom the hit counts for first among the three hitters a body's tally keeps. |
| `tally.hurt_by2` | changes it when carried | the objects it acts on | Moves the hitter before down one. |
| `tally.hurt_by3` | changes it when carried | the objects it acts on | Moves the one before that down, dropping the oldest. |
| `tally.hurt_at1` | changes it when carried | the objects it acts on | Says when it was hit. |
| `tally.hurt_at2` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `tally.hurt_at3` | changes it when carried | the objects it acts on | Moves that hitter's tick down with it. |
| `status.damage_dealt` | reads it when carried | its own object | Deals that share of its `amount`, by its own `status`. A copy without one, such as the bullet a `shooter` fires or a trap a player sets down, deals by whoever made it. |
| `status.damage_dealt` | reads it when carried | the objects it acts on | A stomp deals that share of its 1 point, by whoever lands on it. |
