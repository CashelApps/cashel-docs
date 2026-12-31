---
title: "remove_creature_kind"
description: "Remove a creature kind."
part: "game-files"
slug: "game-files/edits/remove-creature-kind"
order: 92
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# remove_creature_kind

Remove a creature kind. Creatures that play it play its preset of the same name, else their `acts_like`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `CreatureKindId` | yes | The kind, by name. |
