---
title: "Words"
description: "The words that describe an asset, written by the builder or their AI."
part: "game-files"
slug: "game-files/types/words"
order: 381
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Words

The words that describe an asset, written by the builder or their AI. A field left empty is not yet written.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `category` | text | no | Its category's key from the shared tree: `props/outdoor`. |
| `description` | text | no | A longer description, up to 2,000 characters, in sentences: never a list of tags. |
| `game_kinds` | list of text | no | Up to 5 kinds of game it suits, by their keys: `platformer`. |
| `line` | text | no | One line about it, up to 140 characters: "A round village well with a wooden roof and a rope bucket". |
| `mood` | text or null | no | Its mood's key, when it has one: `cosy`. |
| `own_words` | list of text | no | Up to 5 of the builder's own words a list misses, each 2 to 32 characters. |
| `parts` | list of text | no | The parts or variants it includes, up to 20: "lid", "rope". |
| `setting` | text or null | no | Its setting or era's key, when it has one: `medieval`. |
| `style` | text | no | Its style's key from the shared list: `realistic`. |
| `tags` | list of text | no | 3 to 15 tags' keys from the shared list. |
| `title` | text | no | What it is, 3 to 60 characters: "Mossy stone well". |
| `use` | text or null | no | What it is for in a game: `hero`, `prop`, `background` or `interface`. |
