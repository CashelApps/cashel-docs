---
title: "InputAction"
description: "One input action and the controls that trigger it."
part: "game-files"
slug: "game-files/types/inputaction"
order: 251
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# InputAction

One input action and the controls that trigger it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `bindings` | list of `Binding` | yes | The controls, in order of preference. Each at most once. |
| `label` | text | yes | The name people see, such as "Jump". |
