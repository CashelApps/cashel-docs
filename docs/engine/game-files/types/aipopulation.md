---
title: "AiPopulation"
description: "A town's people: how many start from one declaration, where each lives and works, and what they may look like."
part: "game-files"
slug: "game-files/types/aipopulation"
order: 156
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiPopulation

A town's people: how many start from one declaration, where each lives and works, and what they may look like.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `count` | whole number from 0 | yes | How many people start from this declaration, 0 through 100,000. Every population of a game together starts at most 100,000. |
| `looks` | list of `ObjectId` | no | Template objects each person's look is drawn from, at most 64, the same in a replay and on every machine; empty, everyone looks as the declaration's own `object` does. |
| `names` | `AiNames` or null | no | The names its people are given (from format 118), both lists of at most 256 names of at most 24 bytes: `{"given": ["Aoife", "Bran"], "family": ["Kelly", "Walsh"]}`. Each person gets a given name of their own and shares a family name with everyone of this declaration living in the same `home`, the same in a replay and on every machine; asked, they say it. The engine ships no names. Absent, everyone goes by the declaration's `name`. |
| `places` | map of list of `ObjectId` | no | For each role, a lower-case word such as `home` or `work` (at most 4), the objects its people are shared among: each person is given one of them as their own, the same in a replay and on every machine. A day plan block's `role` sends each person to theirs. People start at the place of their first role, in the order the words sort, so at `home` before `work`. |
| `walk_cm_per_second` | whole number from 0 | no | How fast they walk, in centimetres a second, 10 through 1,000. Default 140, which is 1.4 metres a second. |
