---
title: "Holdable (holdable)"
description: "Is carried whole by a pack: picked up into its character's hand, stowed on its back or hips, swapped, dropped and thrown, keeping its own object and everything on it."
part: "game-files"
slug: "game-files/behaviours/holdable"
order: 454
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Holdable (holdable)

Is carried whole by a `pack`: picked up into its character's hand, stowed on its back or hips, swapped, dropped and thrown, keeping its own object and everything on it. A model with a `grip` node is held by it; nudge one without along the point's own axes: x to its left, y up, z forward, the way the hand's point points.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `clips` | Clip set | the start of clip names, such as `rifle` for `rifle_idle` and `rifle_fire`; empty for none | `""` |  | The start of its holder's clip names: torch plays torch_idle, torch_equip, torch_holster and torch_use. Missing clips are skipped. A weapon's own clip set takes precedence. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `draw_clip` | Take out clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being taken out, with a `grab` marker. Empty uses the pack's. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `drop_clip` | Drop clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being dropped or set down, with a `release` marker. Empty uses the pack's. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `hand_point` | Held in | a point of the model, by name: `rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight`, `hat`, or a bone's or marker's name | `""` |  | The point it is held on, such as `leftGrip` for a shield. Empty uses the pack's hand point. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `hand_position` | Held nudge | x, y and z, each -2 to 2 | `vec3(0.0, 0.0, 0.0)` |  | How far it sits from the point it is held on, in metres along the point's axes: x to its left, y up, z forward. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `hand_turn` | Held turn | x, y and z, each -360 to 360 | `vec3(0.0, 0.0, 0.0)` |  | How it is turned on the point it is held on, in degrees about the point's x, y and z, turned about y first, then x, then z. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `mask` | Clip set bones | one of `none`, `upper_body`, `arms`, `left_arm`, `right_arm`, `head`, `legs` | `"right_arm"` |  | The bones its clip set moves in the main hand. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `other_mask` | Clip set bones in the other hand | one of `none`, `upper_body`, `arms`, `left_arm`, `right_arm`, `head`, `legs` | `"left_arm"` |  | The bones its clip set moves in the other hand. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `other_use` | Other hand use control | an input action's id | `"use_other"` |  | The control that plays its use clip in the other hand. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `pick_up_clip` | Pick up clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being picked up, instead of its holder's `pack`'s, so a heavy crate comes up in both arms: a clip its holder's model has, or a keyframe clip of the game's. It is in the hand from the clip's `grab` marker on. Empty uses the pack's; `none` is picked up at once. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `pick_up_low_clip` | Pick up off the ground clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being picked up from below its holder's knees. Empty uses its own `pick_up_clip`, or else the pack's. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stow_clip` | Put away clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being put away, such as a sword going over the shoulder, with a `stow` marker. Empty uses the pack's. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stow_point` | Stowed on | one or more points of the model, by name, with commas between, each a spot for one thing: `back`, `hipLeft`, `hipRight`, a bone's or marker's name, or a point of something its character wears; empty for none | `""` |  | The point it hangs on while carried but not in hand, such as `hipRight` for a pistol in a holster. Several names with commas between, such as `hipRight, hipLeft`, are several spots: it goes on the first that nothing else its holder carries whole hangs on, and shares the first when all are taken. A point of something its holder wears counts, such as a holster's own `holster` point. Empty uses the pack's stow point. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stow_position` | Stowed nudge | x, y and z, each -2 to 2 | `vec3(0.0, 0.0, 0.0)` |  | How far it sits from the point it is stowed on, in metres along the point's axes: x to its left, y up, z forward. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `stow_turn` | Stowed turn | x, y and z, each -360 to 360 | `vec3(0.0, 0.0, 0.0)` |  | How it is turned on the point it is stowed on, in degrees about the point's x, y and z, such as 45 about z to sling a rifle across the back. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `throw_clip` | Throw clip | one of its model's clips, by name; empty for the usual names | `""` |  | Its own clip for being thrown, such as a grenade going overarm or a bowling ball underarm, with a `release` marker. Empty uses the pack's. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `use` | Use control | an input action's id | `"use_held"` |  | The control that plays its use clip in the main hand. Fixed while the game plays: others read it from the game itself, not from the one object. |
