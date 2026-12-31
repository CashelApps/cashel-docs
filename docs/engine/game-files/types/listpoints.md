---
title: "ListPoints"
description: "Which of a list's numbers drawing reads as points: the number of an item each part starts at, counting from 0, as an object's particle_list draws the list's items with its particle emitter's look."
part: "game-files"
slug: "game-files/types/listpoints"
order: 267
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ListPoints

Which of a list's numbers drawing reads as points: the number of an item each part starts at, counting from 0, as an object's `particle_list` draws the list's items with its particle emitter's look. Each part an item holds is its own, in place of the recipe's; what it doesn't hold comes from the recipe, over each item's life when it holds its `age` and `life`. If you know Unreal's Niagara attribute bindings or Unity's VFX Graph standard attributes, this is the same idea: the compute says what its numbers mean, and every object drawing the list reads them so: sparks of eight numbers each, a place, an age, a velocity and a life, are `{"length": 100000, "numbers": 8, "points": {"age": 3, "velocity": 4, "life": 7}}`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `age` | whole number from 0 or null | no | How long it has lived, one number, seconds: what its flipbook and turning speed play by. |
| `colour` | whole number from 0 or null | no | Its colour, four numbers: red, green and blue as linear light, and its opacity from 0 to 1, in place of the recipe's `colour` and `transparency`. One of no opacity isn't drawn. |
| `life` | whole number from 0 or null | no | How long it lives, one number, seconds. With `age`, the recipe's curves over a life read each item at its own age over its life, and one whose age isn't from 0 to its life isn't drawn: a simulation hides an item by giving it no life. |
| `place` | whole number from 0 | no | Where the item is, three numbers, metres: in the world, or in its object's own place and turn when the recipe is `locked_to_part`. Left out, the first three. |
| `size` | whole number from 0 or null | no | How wide it is drawn, one number, metres, in place of the recipe's `size`. One drawn 0 wide or less isn't drawn. |
| `turn` | whole number from 0 or null | no | Its turn on screen, one number, degrees, in place of the recipe's `rotation` and `rot_speed`. |
| `velocity` | whole number from 0 or null | no | How fast and which way it moves, three numbers, metres a second: the way the recipe's `orientation` `velocity_parallel` and `velocity_perpendicular` turn it. |
