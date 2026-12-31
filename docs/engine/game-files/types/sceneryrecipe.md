---
title: "SceneryRecipe"
description: "A model that is a recipe: a list of steps that build it, with settings that are ranges or picks, and the seeds the game keeps of it."
part: "game-files"
slug: "game-files/types/sceneryrecipe"
order: 336
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SceneryRecipe

A model that is a recipe: a list of steps that build it, with settings that are ranges or picks, and the seeds the game keeps of it. Each seed is another model, a different oak or house from the same recipe, and an object with this model shows one of them, the same for every player. An object's `model_variant` says which instead. The models are built on the player's machine, so a wood of thirty oaks downloads one small recipe.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `colours` | list of 3 × whole number from 0 | yes | The colour each of the recipe's materials shows from far off, red, green and blue from 0 to 255. |
| `recipe` | text | yes | The recipe as JSON text, at most 16 KiB. |
| `variants` | list of `SceneryVariant` | yes | The kept models, 1 to 32. The first is the asset's own file. |
| `version` | whole number from 0 | yes | The version of the builder that measured the kept models. |
