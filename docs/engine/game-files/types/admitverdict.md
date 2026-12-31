---
title: "AdmitVerdict"
description: "What the Studio's checks said of a module they passed: it is admitted, and these of its functions are too big ever to be called, so a call that reaches one stops the game's scripts with a fault naming it; split such a function into smaller ones."
part: "game-files"
slug: "game-files/types/admitverdict"
order: 127
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AdmitVerdict

What the Studio's checks said of a module they passed: it is admitted, and these of its functions are too big ever to be called, so a call that reaches one stops the game's scripts with a fault naming it; split such a function into smaller ones.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `too_big` | list of text | no | The functions too big to call, each in the checks' words, at most 64. |
