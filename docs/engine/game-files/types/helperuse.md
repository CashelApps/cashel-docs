---
title: "HelperUse"
description: "One Python helper supplied to a model recipe."
part: "game-files"
slug: "game-files/types/helperuse"
order: 247
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# HelperUse

One Python helper supplied to a model recipe.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `file` | text | yes | The source's hash, `sha256:` and 64 lower-case hex digits. |
| `language` | text | yes | The source language, `python`. |
| `name` | text | yes | The name after `helpers.` in a Python import. |
