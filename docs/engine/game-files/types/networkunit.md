---
title: "NetworkUnit"
description: "One unit: its bias, and its weight from each of the layer's inputs in order."
part: "game-files"
slug: "game-files/types/networkunit"
order: 307
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkUnit

One unit: its bias, and its weight from each of the layer's inputs in order.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `bias` | number | yes | The number it starts from before its inputs are added in. |
| `weights` | list of number | yes | Its weight from each of the layer's inputs, in their order. |
