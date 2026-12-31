---
title: "ComputePicture"
description: "One picture a compute keeps on the graphics card."
part: "game-files"
slug: "game-files/types/computepicture"
order: 195
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ComputePicture

One picture a compute keeps on the graphics card.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `size` | 2 × whole number from 0 | yes | Its width and height in pixels. |
| `format` | `ComputePictureFormat` | no | How each pixel is kept. Left out, `rgba16float`. |
| `repeat` | true or false | no | Whether a reader past its edge comes round to the other side, as a tiling ocean wants. Left out, the edge pixel carries on. |
