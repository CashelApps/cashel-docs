---
title: "AiSenses"
description: "Integer sense ranges in world units: tiles in 2D, metres in 3D."
part: "game-files"
slug: "game-files/types/aisenses"
order: 161
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiSenses

Integer sense ranges in world units: tiles in 2D, metres in 3D.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `field_of_view_degrees` | whole number from 0 | yes | Full horizontal view angle, 1 through 360 degrees. |
| `hearing_range` | whole number from 0 | yes | Maximum hearing distance, 0 through 100,000. Zero disables hearing. |
| `sight_range` | whole number from 0 | yes | Maximum view distance, 0 through 100,000. Zero disables sight. |
