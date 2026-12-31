---
title: "MarkedFact"
description: "A fact with its marks."
part: "game-files"
slug: "game-files/types/markedfact"
order: 275
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MarkedFact

A fact with its marks.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `fact` | text | yes | The fact, one nonempty line of at most 240 bytes. |
| `secret` | true or false | no | Whether its readers know it but never give it away. False unless set. |
