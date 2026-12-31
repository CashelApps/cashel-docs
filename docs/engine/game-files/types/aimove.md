---
title: "AiMove"
description: "A declared game input and how much it likes it, optionally gated by a sense."
part: "game-files"
slug: "game-files/types/aimove"
order: 143
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiMove

A declared game input and how much it likes it, optionally gated by a sense.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `action` | `ActionId` | yes | An existing input action with at least one runtime control binding. |
| `description` | text | yes | Plain words explaining this action to the model. |
| `utility` | whole number | yes | How much it likes this move, a whole number; its `preferences` entry for the action is added to it. |
| `aim` | `AiAim` or null | no | In 3D games, aim at a visible target through ordinary look controls and press this action only after reacting and settling on the target. |
| `in_hand` | list of `ObjectId` | no | Take one of these out before pressing this action: the first of them it carries, whole in 3D (a `holdable` thing its `pack` carries, such as a rifle on its back) or as a tool or weapon in its pack's slots, as `["sniper", "rifle"]` picks a long gun for a far shot. With an `aim` and a target in sight, and every one of them it carries a `weapon`, it picks among them by how far the target is: the first listed that does full damage there (a gun within its `range` and short of where its damage starts to fall, a swing within its `reach`, a projectile within its `range`, a throw within its `range` and as far as its arc carries), else the one keeping the most damage, else the one reaching furthest. So `["shotgun", "rifle"]` takes the shotgun out close and the rifle far, and a target at the edge between the two has it swap once, not back and forth. It presses its pack's hand control naming the one it wants, as a player's loadout button does, and this action once it is in hand. While it carries none of them the move is not chosen. A copy of a listed object counts as that object. At most 8; empty uses whatever it holds. |
| `navigation` | `AiNavigation` or null | no | In 3D games, walk to a last-sensed target with ordinary movement controls and press this action only after arriving. Omit for an immediate action. |
| `when` | `AiSenseRule` or null | no | When present, the move is legal only while this perceived fact holds. |
| `when_feeling` | map of whole number | no | What its score gains from the character's feelings: for each feeling of its `life` named, this much at a full feeling and its share of that below, so `{"anger": 40, "fear": -60}` has an angry character choose it sooner and a frightened one later. Each from -1,000,000 through 1,000,000. |
