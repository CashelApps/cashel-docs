---
title: "set_model_shape"
description: "Keep a model's prepared collision shape (from format 33), which objects showing it collide by with collider: hull, hulls or mesh."
part: "game-files"
slug: "game-files/edits/set-model-shape"
order: 43
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_model_shape

Keep a model's prepared collision shape (from format 33), which objects showing it collide by with `collider: hull`, `hulls` or `mesh`. The Studio prepares it from the model's file when a change first needs it; only the Studio's own preparing sends it. Its `model` must be the content the model's record names, or the game says the shape needs preparing again.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asset` | `AssetId` | yes | The model asset it was prepared from. |
| `shape` | `ModelShape` | yes | The shape. |
