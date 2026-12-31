---
title: "Component"
description: "One declared shared-state component: typed fields with ranges that every player agrees on, which rules step from one tick to the next."
part: "game-files"
slug: "game-files/types/component"
order: 191
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Component

One declared shared-state component: typed fields with ranges that every player agrees on, which rules step from one tick to the next.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `fields` | map from text matching `^[a-z][a-z0-9_]{0,63}$` to `FieldDecl` | yes | The fields, by key. |
| `label` | text | yes | The name people see. |
