---
title: "TrimSheet"
description: "A material's pictures laid out as a trim sheet: its strips and the metres one copy of the picture's width covers along them."
part: "game-files"
slug: "game-files/types/trimsheet"
order: 370
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# TrimSheet

A material's pictures laid out as a trim sheet: its strips and the metres one copy of the picture's width covers along them. The same sheet a model recipe's trim helpers lay parts on, checked by the same rules.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `length` | number | yes | Metres one copy of the picture's width covers along every strip, from 0.01 to 1000: 2 for a 1024-pixel picture at 512 pixels a metre. |
| `strips` | list of `TrimStrip` | yes | Its strips, at most 32, none overlapping. |
