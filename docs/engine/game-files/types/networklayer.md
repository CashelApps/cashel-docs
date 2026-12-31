---
title: "NetworkLayer"
description: "One layer: its units, each one of the layer's outputs; or, with list or gates, a list or memory layer, which gives what the layer before it gave and more."
part: "game-files"
slug: "game-files/types/networklayer"
order: 303
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NetworkLayer

One layer: its units, each one of the layer's outputs; or, with `list` or `gates`, a list or memory layer, which gives what the layer before it gave and more.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `units` | list of `NetworkUnit` | yes | Its units, one for each number the layer gives; in a memory layer, one for each number it holds. |
| `gates` | list of `NetworkUnit` | no | A gate for each unit, which makes it a memory layer (from format 136). A network has one memory layer at most, never the last; it gives what the layer before it gave, then the numbers it holds. Its units and gates have a weight from each of what the layer before gave, then from each number it holds. |
| `list` | `NetworkList` or null | no | The list of nearby things its units read, which makes it a list layer (from format 136). List layers come before every other layer; each gives what the layer before it gave, then two numbers for each of its units. |
