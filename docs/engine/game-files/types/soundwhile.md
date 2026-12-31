---
title: "SoundWhile"
description: "A change to the whole event while its dials match: a state's."
part: "game-files"
slug: "game-files/types/soundwhile"
order: 363
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundWhile

A change to the whole event while its dials match: a state's.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `when` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `DialMatch` | yes | The dials that must match, such as `{"underwater": true}`. |
| `speed` | number | no | The speed to multiply by: 1 unless set. |
| `volume` | number | no | The volume to multiply by: 1 unless set. |
