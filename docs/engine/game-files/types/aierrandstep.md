---
title: "AiErrandStep"
description: "One step of an errand, given as an ordinary order (the one a script's game.order gives) once the step before it is done."
part: "game-files"
slug: "game-files/types/aierrandstep"
order: 135
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiErrandStep

One step of an errand, given as an ordinary order (the one a script's `game.order` gives) once the step before it is done.

One of: `walk` (Walk to this object of its scene.); `use` (Use this object of its scene by its own steps, queueing as a use does: its life's uses.); `carry` (Walk to this holdable object of its scene and take it in hand.); `walk_any` (Walk to the nearest thing of this kind or group it sees (from format 150): `{"walk_any": "bench"}`. A kind is an id without the number on its end, `bench` for `bench_2`, and a group is a word of the things' `ai_groups`. Seeing none ends the errand.); `use_any` (Use the nearest thing of this kind or group it sees that is open, has room and takes it (from format 150). It takes a need its `life` has too, `{"use_any": "hunger"}`: the nearest thing that meets it.); `carry_any` (Walk to the nearest holdable thing of this kind or group it sees and take it in hand (from format 150).); `give` (Walk back to whoever asked and put what it carries in their hand.); `return` (Walk back to whoever asked.).
