---
title: "ComputePictureFormat"
description: "How one pixel of a compute's picture is kept, by the name WGSL gives the format in texture_storage_2d<rgba16float, write>."
part: "game-files"
slug: "game-files/types/computepictureformat"
order: 196
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ComputePictureFormat

How one pixel of a compute's picture is kept, by the name WGSL gives the format in `texture_storage_2d<rgba16float, write>`.

One of: `rgba16float` (Four half-precision numbers a pixel: the default, which every reader can smooth.); `rgba8unorm` (Four numbers from 0 to 1 a pixel, a byte each.); `r32float` (One full-precision number a pixel. Read it with `textureLoad`: graphics cards don't smooth it.); `rgba32float` (Four full-precision numbers a pixel. Read it with `textureLoad`: graphics cards don't smooth it.).
