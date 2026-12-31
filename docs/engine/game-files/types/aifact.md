---
title: "AiFact"
description: "One fact of the game's own state a character is told: a value the game keeps on an object, said in the builder's sentence."
part: "game-files"
slug: "game-files/types/aifact"
order: 136
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiFact

One fact of the game's own state a character is told: a value the game keeps on an object, said in the builder's sentence. It is read only when someone talks to the character or its decision model is asked, never on a tick, and changes nothing. From format 173 a character may also hide one or lie about it until it gives way.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `says` | text | yes | The sentence, said as the character, on one line of at most 160 bytes, with `{value}` where the value goes: "My health is {value} out of 100." A number is written plainly and a choice by its option's name. For a yes-or-no value the sentence is said only while it is yes, and needs no `{value}`. |
| `state` | text | yes | The state read, as `component.field`: `health.points`. |
| `gives_way` | `AiGivesWay` or null | no | What makes it stop hiding or lying and tell the truth, for as long as it holds. Absent, it never does. |
| `id` | text or null | no | Its name, a lower-case word such as `debt`, its own among the character's facts: what a story's `fact("debt")` calls it by, and needed to hide it or lie about it. |
| `lie` | text or null | no | What it claims instead while it lies, said as the character, on one line of at most 160 bytes with no `{value}`: "I owe nobody a penny." |
| `of` | `ObjectId` or null | no | The object whose state is read, in the character's scene; the character's own body when left out. |
| `stance` | `AiStance` | no | What the character does with it when asked: `tells` it (the default), `hides` it, or `lies`, which says its `lie` instead. The truth it hides or lies about never leaves the engine in a line. |
