---
title: "Brain (brain)"
description: "Gives it a brain, one of the game's small networks trained for the game's own goal (such as grip or drift for AI drivers, or winning fights for AI fighters), and the dials that tune how well it does: skill, how much the brain leads, mistakes and reaction time."
part: "game-files"
slug: "game-files/behaviours/brain"
order: 427
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Brain (brain)

Gives it a brain, one of the game's small networks trained for the game's own goal (such as grip or drift for AI drivers, or winning fights for AI fighters), and the dials that tune how well it does: skill, how much the brain leads, mistakes and reaction time. It never replaces its own behaviour: the brain only nudges what that behaviour does, and only where the behaviour lets it.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `lead` | How much the brain leads | number, 0 to 1 | `1.0` | yes | How far its brain may nudge what its own behaviour does, from 0 (not at all: exactly as it behaves without one) to 1 (as far as the brain was trained to). 1 unless set. Fixed while the game plays: who thinks with which brain is worked out as the game opens. |
| `mistakes` | Mistakes | number, 0 to 3 | `1.0` | yes | How often it slips up below full skill: 0 never, 1 as often as its skill makes it, up to 3 for three times as often. It never slips up at skill 1. 1 unless set. Fixed while the game plays: who thinks with which brain is worked out as the game opens. |
| `network` | Brain | one of the game's brains, by its id (`networks/<id>.json`); empty for none | `""` |  | Which of the game's brains it takes: the id of one of its networks/\<id>.json, of its own kind (a car's AI driver takes a driver brain, an AI character that aims and fights a fighter brain). With none (as unless set) it acts by hand alone, with the dials below. Fixed while the game plays: who thinks with which brain is worked out as the game opens. |
| `reaction` | Slower to react | number, 0 to 1 | `0.0` | yes | How much later than its own behaviour it reacts to what happens ahead, in seconds, on top of what its skill adds. 0 unless set. Fixed while the game plays: who thinks with which brain is worked out as the game opens. |
| `skill` | Skill | number, 0 to 1 | `1.0` | yes | How well it does, from 0 (easy to beat) to 1 (as well as it can, extremely hard to beat). Below 1 it eases its own driving or moving, makes human mistakes now and then and lets its brain lead less. The game's own AI skill unless set (for AI drivers, the world's driver_skill; for AI fighters, their aiming move's own skill), and 1 with none. Fixed while the game plays: who thinks with which brain is worked out as the game opens. |
