---
title: "Scenes"
description: "A game may have several scenes, each a place of its own: a menu, a level, an interior, an end screen's stage."
part: "game-files"
slug: "game-files/scenes"
order: 397
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Scenes

- A game may have several scenes, each a place of its own: a menu, a level, an interior, an end screen's stage. One is in play at a time, and `game.load_scene` in a script changes to another: the old scene's objects, physics, copies and timers all go, the new one starts as its file has it, and only what was kept (`game.keep`), the player's save, the players themselves and what the script handed over cross with them. A world that should go on without a break is one scene with regions instead, and the same thing placed many times is a linked copy.
- `set_start_scene` chooses the scene the game starts on (from format 149); with no `scene`, and in a game that never chose, it starts on the first in the scene order. `game.json` holds it as `start_scene`, and the text form as `start-scene <id>` after the space. Deleting that scene takes the choice away.
- `describe_scene` says what a scene is for (from format 149): `kind`, a word of the game's own such as `menu`, `level` or `credits`, which scripts read from `game.scenes()`, and `description`, one plain line of up to 500 bytes. Each replaces what was there, and one left out is taken away. The scene's file holds them as `kind` and `description`, and the text form as `kind <word>` and `description "..."` lines under the scene's own.
- A game moves to format 149 when it first chooses a start scene or describes a scene, in the same change; taking them away keeps the format.
