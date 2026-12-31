---
title: "AiPlanBlock"
description: "One block of a day plan."
part: "game-files"
slug: "game-files/types/aiplanblock"
order: 153
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiPlanBlock

One block of a day plan.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `doing` | text | yes | What it is doing, in a few plain words: "baking bread", "asleep at home". Shown to the builder and to its model. |
| `from` | text | yes | When it starts by the world's clock: "7", "7:30" or "19:05". |
| `at` | `ObjectId` or null | no | The object it goes to: it uses the object over and over while the block lasts when the object offers anything (a bed, a workbench), and otherwise stays by it. |
| `need` | text or null | no | The one need it meets, wherever suits, such as `hunger` at lunch. Without `at` or `need` its needs choose. |
| `role` | text or null | no | For a population's people: the role whose place each goes to, such as `home` or `work`, in place of `at`. Each person has a place of their own for a role, so one plan serves them all. Only on a declaration with a `population`, naming one of its `places`. |
