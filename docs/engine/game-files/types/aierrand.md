---
title: "AiErrand"
description: "An errand its builder wrote: a request of more than one step, such as \"bring me the axe\", in the step words tasks use."
part: "game-files"
slug: "game-files/types/aierrand"
order: 134
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiErrand

An errand its builder wrote: a request of more than one step, such as "bring me the axe", in the step words tasks use. A character may only choose it, never write one.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `says` | list of text | yes | What asks for it, 1 to 8 phrases of at most 120 bytes: `["bring me the axe", "fetch the axe"]`. The first also says what it does in the list a model is shown. |
| `steps` | list of `AiErrandStep` | yes | Its steps, in order, 1 to 8: `[{"walk": "woodshed"}, {"carry": "axe"}, "give"]`. |
