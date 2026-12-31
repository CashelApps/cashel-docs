---
title: "AiStakeAdds"
description: "A number a character's body keeps that adds to what it would lose."
part: "game-files"
slug: "game-files/types/aistakeadds"
order: 162
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiStakeAdds

A number a character's body keeps that adds to what it would lose.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `state` | text | yes | The state read, a whole number, as `component.field`: `pack.gold`. |
| `times` | whole number from 0 | no | What it is multiplied by, 1 through 100. Default 1. |
