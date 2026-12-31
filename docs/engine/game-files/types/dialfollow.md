---
title: "DialFollow"
description: "How a dial turns a layer's volume and speed: each a curve of the dial, multiplied in."
part: "game-files"
slug: "game-files/types/dialfollow"
order: 221
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# DialFollow

How a dial turns a layer's volume and speed: each a curve of the dial, multiplied in.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `speed` | list of 2 × number | no | The speed to multiply by, by the dial's value. |
| `volume` | list of 2 × number | no | The volume to multiply by, by the dial's value. |
