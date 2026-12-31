---
title: "AiPlayer"
description: "One AI character, bound to an object and an input seat in one scene."
part: "game-files"
slug: "game-files/types/aiplayer"
order: 154
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiPlayer

One AI character, bound to an object and an input seat in one scene.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | Human-readable character name, on one line. |
| `object` | `ObjectId` | yes | Its body/sensory origin; must belong to `scene`. |
| `scene` | `SceneId` | yes | Only this scene activates the character. |
| `detail` | `AiDetail` or null | no | The level of the game's ladder (the world's `ai_detail`) this character is held at on every machine, whatever level the machine plays at: a hero the story needs keeps a model's lines at every level, and a passer-by never costs a model call even at the top. Absent, it plays at the machine's level. |
| `instructions` | text | no | Authored goals and guidance, sent to its decision model. |
| `life` | `AiLife` or null | no | Its living routine: needs that fall by the hour and are met by what objects offer (their `offers` settings), a day plan, and a small fight tree. Absent, it lives by its moves and routine alone. |
| `model_enabled` | true or false | no | Whether the character may ask its decision model for its moves, within the game's limits; the game never waits for an answer. Which model it asks is set in the Studio, never in the game. |
| `movement` | `AiMovement` or null | no | Authored walking routine and nearby group; absent keeps action-driven movement. |
| `moves` | list of `AiMove` | no | The only controls this character can choose. An empty list stays idle. |
| `personality` | text | no | Authored character description and traits, sent to its decision model. |
| `population` | `AiPopulation` or null | no | A town's people: with this, the declaration is not one character but what many people share. Its `object` is a template, never in play itself, and its `life` is how each of them lives. Each lives out their day without a body in the world, and a 3D game draws them, dressed by the `crowd_tints`, `crowd_sizes` and `crowd_clips` settings of its `object`. Absent, it is one character. |
| `preferences` | map from text matching `^[A-Za-z0-9_-]{1,64}$` to whole number | no | A bonus or penalty for each declared move, making it pick that move more or less often. The personality text never changes these numbers. |
| `seat` | whole number from 0 | no | Zero (the default) gives this body its own independent AI controls. A seat from 1 through 1,008 is one of the game's player seats, the one its body's `player` names: the character plays that seat while no person holds it and stands aside while one does. |
| `senses` | `AiSenses` | no | Human-style observation ranges; no omniscient world-state access. |
| `talk` | `AiTalk` | no | How it talks when someone speaks to it: what it knew before the game, what it never says, and how its lines are checked. Absent, it says only what it saw, heard, did or was told. |
| `thinking_pace_ticks` | whole number from 0 | no | How many ticks it waits between choosing its next move; 1 through 3,600. Default 30. |
