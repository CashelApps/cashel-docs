---
title: "set_character"
description: "Create or replace one of the game's character descriptions: a character, creature or thing as its choices, a base model with its sizes, shape sliders, parts in slots, colours of named regions and pictures laid over them, which every player's device draws in place of an object's own model."
part: "game-files"
slug: "game-files/edits/set-character"
order: 81
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_character

Create or replace one of the game's character descriptions: a character, creature or thing as its choices, a base model with its sizes, shape sliders, parts in slots, colours of named regions and pictures laid over them, which every player's device draws in place of an object's own model. Kept as `characters/<character>.character.json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `character` | `CharacterId` | yes | The description, by id. |
| `definition` | `CharacterDescription` | yes | The whole description. |
