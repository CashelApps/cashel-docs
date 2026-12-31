---
title: "DescriptionLayer"
description: "A picture laid over a region: a tattoo, a scar, make-up, dirt or a team's badge."
part: "game-files"
slug: "game-files/types/descriptionlayer"
order: 219
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DescriptionLayer

A picture laid over a region: a tattoo, a scar, make-up, dirt or a team's badge.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `picture` | `AssetId` | yes | The picture asset. |
| `region` | text | yes | The region it is laid over: one of the model's materials by name. |
| `at` | 4 × `Slider` | no | Where on the region's own texture layout it lies: its left, top, width and height, each 0 to 1. The whole region when not given. |
| `opacity` | `Slider` | no | How strongly it shows, from 0 (not at all) to 1 (fully, the default). |
| `tint` | `Colour` | no | What it is tinted with, white for its own colours. |
