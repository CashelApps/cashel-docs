---
title: "Bars and effects"
description: "A bar is a number that runs down and fills up, such as stamina, mana, health that comes back or a shield that refills."
part: "making-games"
slug: "making-games/bars-and-effects"
order: 6
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Bars and effects

A bar is a number that runs down and fills up, such as stamina, mana, health that comes back or a shield that refills. An effect is something that lasts a while, such as poison, a slow or a potion. This guide makes both with settings alone, so no script is needed.

Bars and effects: numbers that run down and things that last, with no script.

A bar is `stat`, attached once for each bar: `name` (its points are kept as \<name>.points), `most`, `start`, `falls` and `rises` (points a second), `rises_after` (seconds after it last fell, by anything but its own falls, before it rises again), `empty_hurts` and `empty_hurts_by`. Anything spends a bar by lowering \<name>.points, and a screen shows it with {player.\<name>.points}.

Stamina for a sprint: `stat` with `name: stamina`, `rises: 10` and `rises_after: 1`, and the 3D mover's `run_spends: stamina` with `run_costs`.

Health that comes back: beside `health`, a `stat` with `name: mending`, `runs: health`, `rises: 5` and `rises_after: 4`. `runs` makes the bar's rules work on health's points and rise to health's own `most`; the bar's own `most` and `start` are not used. Health that has run out does not come back: `health` decides what happens at 0.

A shield that refills, in 3D: `armour` with `most: 50` and `absorbs: 100`, and a `stat` with `name: recharge`, `runs: armour`, `rises: 10` and `rises_after: 3`. Armour that is used up refills too.

Poison: an object kept out of play (`template` on) with `effect`: `stat: health`, `a_second: -2`, `lasts: 5`. Whatever can be poisoned carries `status` (it takes 37 of the 128 shared values an object holds). A `damage` or a `weapon` gives it with `gives`, and so does an `item` when it is eaten, but an effect that harms is never a reason to eat: a poisoned mushroom is eaten only for its food, and loses to food as good. A slow or a boost is an `effect` with `scales` and `by` in percent: `move_speed` paces how fast its carrier moves, `damage_dealt` scales the hits it deals, with its weapon, its touch, the shots its `shooter` fires and the traps it sets down, and `damage_taken` the hits it takes. Several effects given in one tick all take hold.

A stun, a freeze ray, a net: an `effect` with `holds_still: true` and `lasts`. Its carrier (with `status`) can't walk, jump, fly, attack, grab or build until it ends, and an enemy, a creature or a turret stops too; it still falls and is hurt, and a player still looks around. It is the same hold a match's `freeze` and a script use, which the `rounds and scores` guide has.

A potion, an antidote, a bandage: an `item` with `use: medicine` and `restores: mana` with `restores_by: 40` to fill a bar (up to its most), `gives` naming an effect it gives, or `ends` naming the effect it ends. A ring or an amulet: an item with `worn_on` and `worn_gives` naming an effect its wearer (with `status`) has from putting it on to taking it off, however long the effect itself lasts. The same effect given another way (a potion, a `gives`, a script) keeps that give's own time, so taking the ring off never cuts it short. The player's `pack` takes whichever thing helps most when its eat control is pressed, an antidote for an effect that harms before any food, and keeps a drink for a full bar, a boost it already has or an antidote with no poison to end.

A fire-proof coat: `damage_type: fire` on the `damage` or `weapon` that burns, and an `item` with `worn_on`, `resists: fire` and `resists_by: 80`. For something fire never hurts, `resists` on the object itself with `damage_type: fire` and `by: 100`.

A script reads and changes a bar as any state, with game.get(object, "stamina.points") and game.set, and hears `effect_started` and `effect_ended`.
