---
title: "TrimStrip"
description: "One named band of a trim sheet's picture."
part: "game-files"
slug: "game-files/types/trimstrip"
order: 371
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TrimStrip

One named band of a trim sheet's picture.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `bottom` | number | yes | Where it ends, as a share of the picture's height from the top, below `top`. |
| `metres` | number | yes | The real size it shows across, in metres, from 0.001 to 100: a sill's 0.42 m round its top, front and drip. |
| `name` | text | yes | Its name, as parts ask for it: letters, digits, `-` and `_`, at most 40, such as `cornice` or `sill-front`; no two the same ignoring case, `-` and `_`. |
| `top` | number | yes | Its first row, as a share of the picture's height from the top row (glTF's texture convention), 0 to 1. |
