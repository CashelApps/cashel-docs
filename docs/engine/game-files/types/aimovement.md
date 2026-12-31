---
title: "AiMovement"
description: "A game-authored route through known places."
part: "game-files"
slug: "game-files/types/aimovement"
order: 144
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiMovement

A game-authored route through known places. These are fixed authored coordinates, never a way to read an unseen object's changing position.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `group` | text or null | no | Optional authored walking group, up to 64 bytes. Nearby friends keep formation when there is space and fall behind each other in a crowd. |
| `repeat` | true or false | no | Repeat after the final stop; false leaves the character there. |
| `routine` | list of `AiRoutineStop` | no | Up to 256 destinations in order. A chosen navigation action interrupts the routine; it resumes at its saved stop when that action is no longer chosen. |
