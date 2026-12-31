---
title: "ModelShape"
description: "One model's prepared collision shape: what the Studio made from the model's file, the preparer that made it and the file it came from."
part: "game-files"
slug: "game-files/types/modelshape"
order: 292
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ModelShape

One model's prepared collision shape: what the Studio made from the model's file, the preparer that made it and the file it came from.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `data` | text | yes | The shape's points and triangles, as base64 text. |
| `model` | text | yes | `sha256:` and 64 lower-case hex digits: the `content` of the model file it was prepared from. It no longer matches once the model's record names another file. |
| `preparer` | text | yes | The Studio's preparer and its version, one line. |
