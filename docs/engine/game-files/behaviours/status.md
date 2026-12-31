---
title: "Status (status)"
description: "Lets lasting effects take hold of this object, with or without health: up to eight at a time, each with its time left and its stacks."
part: "game-files"
slug: "game-files/behaviours/status"
order: 483
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Status (status)

Lets lasting effects take hold of this object, with or without `health`: up to eight at a time, each with its time left and its stacks. It hears `effect_started` and `effect_ended`, each with the effect's object id as its note. A screen shows one with a text like {player.status.seconds1}. Its own three percents say how fast it moves, how hard it hits and how much it is hurt with no effect on it, for a character that is stronger or grows stronger as it plays.

Other name: `status_effects`.

Other name: `buffs`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `damage_dealt` | Deals | whole number, 0 to 1000 | `100` |  | The damage it deals with no effect on it, in percent: 150 is half as much again, by its weapons, its touches, its bites and what scripts do in its name. What its effects scale starts from here. |
| `damage_taken` | Takes | whole number, 0 to 1000 | `100` |  | The damage it takes with no effect on it, in percent, before its resistances and armour: 80 is a fifth less, 25 makes its health last four times as long. What its effects scale starts from here. |
| `move_speed` | Moves at | whole number, 0 to 1000 | `100` |  | How fast it moves with no effect on it, in percent of its movers' own speeds: 120 is a fifth faster. What its effects scale starts from here. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `status.kind1` | keeps it; the object must carry it | its own object | The effect in slot 1: one plus its number in play, 0 for none. |
| `status.kind2` | keeps it; the object must carry it | its own object | The effect in slot 2: one plus its number in play, 0 for none. |
| `status.kind3` | keeps it; the object must carry it | its own object | The effect in slot 3: one plus its number in play, 0 for none. |
| `status.kind4` | keeps it; the object must carry it | its own object | The effect in slot 4: one plus its number in play, 0 for none. |
| `status.kind5` | keeps it; the object must carry it | its own object | The effect in slot 5: one plus its number in play, 0 for none. |
| `status.kind6` | keeps it; the object must carry it | its own object | The effect in slot 6: one plus its number in play, 0 for none. |
| `status.kind7` | keeps it; the object must carry it | its own object | The effect in slot 7: one plus its number in play, 0 for none. |
| `status.kind8` | keeps it; the object must carry it | its own object | The effect in slot 8: one plus its number in play, 0 for none. |
| `status.until1` | keeps it; the object must carry it | its own object | The tick slot 1's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until2` | keeps it; the object must carry it | its own object | The tick slot 2's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until3` | keeps it; the object must carry it | its own object | The tick slot 3's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until4` | keeps it; the object must carry it | its own object | The tick slot 4's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until5` | keeps it; the object must carry it | its own object | The tick slot 5's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until6` | keeps it; the object must carry it | its own object | The tick slot 6's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until7` | keeps it; the object must carry it | its own object | The tick slot 7's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.until8` | keeps it; the object must carry it | its own object | The tick slot 8's effect ends; 0 lasts until taken away, and 4294967295 while a worn item gives it. |
| `status.stacks1` | keeps it; the object must carry it | its own object | Slot 1's stacks. |
| `status.stacks2` | keeps it; the object must carry it | its own object | Slot 2's stacks. |
| `status.stacks3` | keeps it; the object must carry it | its own object | Slot 3's stacks. |
| `status.stacks4` | keeps it; the object must carry it | its own object | Slot 4's stacks. |
| `status.stacks5` | keeps it; the object must carry it | its own object | Slot 5's stacks. |
| `status.stacks6` | keeps it; the object must carry it | its own object | Slot 6's stacks. |
| `status.stacks7` | keeps it; the object must carry it | its own object | Slot 7's stacks. |
| `status.stacks8` | keeps it; the object must carry it | its own object | Slot 8's stacks. |
| `status.seconds1` | keeps it; the object must carry it | its own object | Whole seconds slot 1's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds2` | keeps it; the object must carry it | its own object | Whole seconds slot 2's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds3` | keeps it; the object must carry it | its own object | Whole seconds slot 3's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds4` | keeps it; the object must carry it | its own object | Whole seconds slot 4's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds5` | keeps it; the object must carry it | its own object | Whole seconds slot 5's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds6` | keeps it; the object must carry it | its own object | Whole seconds slot 6's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds7` | keeps it; the object must carry it | its own object | Whole seconds slot 7's effect has left, for showing; 0 for one that lasts until taken away. |
| `status.seconds8` | keeps it; the object must carry it | its own object | Whole seconds slot 8's effect has left, for showing; 0 for one that lasts until taken away. |
| `tally.hurt_by1` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `tally.hurt_by2` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `tally.hurt_by3` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `tally.hurt_at1` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `tally.hurt_at2` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `tally.hurt_at3` | changes it when carried | its own object | A harmful effect it takes counts for whoever gave it, as a hit does. |
| `status.move_speed` | keeps it; the object must carry it | its own object | How fast it moves, in percent, as its effects scale it. |
| `status.damage_dealt` | keeps it; the object must carry it | its own object | The damage it deals, in percent, as its effects scale it. |
| `status.damage_taken` | keeps it; the object must carry it | its own object | The damage it takes, in percent, as its effects scale it. |
| `status.give` | keeps it; the object must carry it | its own object | One plus the number in play of an effect a hit gave it, waiting to be taken in; 0 for none. |
| `status.giver` | keeps it; the object must carry it | its own object | One plus the number in play of whoever gave the waiting effect; 0 for nobody. |
| `controls.stunned` | changes it when carried | its own object | Holds it still while an effect with `holds_still` is on it. |
| `controls.held` | changes it when carried | its own object | Yes while anything holds it still. |
| `controls.off` | changes it when carried | its own object | Held still by the game's own rules. |
| `controls.off_until` | changes it when carried | its own object | The tick it is held still until. |
