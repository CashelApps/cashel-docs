---
title: "FieldDecl"
description: "One field of a shared-state component."
part: "game-files"
slug: "game-files/types/fielddecl"
order: 231
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# FieldDecl

One field of a shared-state component.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `default` | `Value` | yes | The value an object starts with when it does not set its own. An object field's is always `none`. |
| `kind` | `FieldKind` | yes | What values it accepts. Shared state must be a kind every player can share exactly: yes or no, a whole number, a choice, a colour, an object, text of at most 384 characters, or a number or vector with a step. |
| `label` | text | yes | The name people see. |
