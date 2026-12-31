---
title: "MinFilter"
description: "How a picture drawn smaller than its pixels is read (three.js minFilter): the filter within one copy, then, with _mipmap_, how its smaller copies are blended."
part: "game-files"
slug: "game-files/types/minfilter"
order: 279
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MinFilter

How a picture drawn smaller than its pixels is read (three.js `minFilter`): the filter within one copy, then, with `_mipmap_`, how its smaller copies are blended.

One of: `nearest` (The nearest pixel of the full-size picture.); `linear` (A blend of the full-size picture's pixels.); `nearest_mipmap_nearest` (The nearest pixel of the nearest smaller copy.); `nearest_mipmap_linear` (The nearest pixel, blended between two smaller copies.); `linear_mipmap_nearest` (A blend within the nearest smaller copy.); `linear_mipmap_linear` (A blend within and between two smaller copies: smoothest.).
