---
title: "StripPainting"
description: "One strip of a trim sheet the picture maker painted from its own words, in its picture run (strips)."
part: "game-files"
slug: "game-files/types/strippainting"
order: 365
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# StripPainting

One strip of a trim sheet the picture maker painted from its own words, in its picture run (`strips`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asked` | text | yes | What was asked for it, such as "dark slate sill". |
| `painting` | text | yes | The painting's hash as the maker gave it back: `sha256:` and 64 lower-case hex digits. |
| `strip` | text | yes | The strip's name, as the material's trim names it, such as `sill`. |
