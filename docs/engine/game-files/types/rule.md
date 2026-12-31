---
title: "Rule"
description: "One rule: a script that steps the shared state from one tick to the next."
part: "game-files"
slug: "game-files/types/rule"
order: 333
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Rule

One rule: a script that steps the shared state from one tick to the next. Rules run in `order`, then by id.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | text | yes | The name people see. |
| `order` | whole number | yes | When it runs relative to other rules; lower runs first. |
| `script` | `ScriptId` | yes | The script that holds the rule. |
