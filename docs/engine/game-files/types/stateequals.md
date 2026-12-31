---
title: "StateEquals"
description: "A state checkpoint's expected value, read according to the field's kind."
part: "game-files"
slug: "game-files/types/stateequals"
order: 364
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# StateEquals

A state checkpoint's expected value, read according to the field's kind.

One of: number (A number, or yes/no as 1/0 or a choice by its position in the list.); text (The exact words for a text field, a hex colour for a colour field, or the id of the object a field points at, `none` for no object.); 3 × number (A 3D vector's x, y and z, each a number.).
