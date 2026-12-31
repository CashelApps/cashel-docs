---
title: "Color3"
description: "A colour, with red, green and blue from 0 to 1."
part: "scripting"
slug: "scripting/familiar-object-names/color3"
order: 34
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Color3

A colour, with red, green and blue from 0 to 1.

- `Color3.new(r: number?, g: number?, b: number?)`: A colour from 0 to 1 each; a missing number is 0.
- `Color3.fromRGB(r: number, g: number, b: number)`: A colour from 0 to 255 each.
- `Color3.fromHSV(h: number, s: number, v: number)`: A colour from hue, saturation and value, 0 to 1 each.
- `Color3.fromHex(hex: string)`: A colour from `"#FF8800"` or `"F80"`.
- `.R` (number): Red, 0 to 1. Likewise `G` and `B`.
- `:Lerp(goal: Color3, alpha: number)`: The colour `alpha` of the way to `goal`.
- `:ToHSV()`: Hue, saturation and value.
- `:ToHex()`: Six hex digits, such as `FF8800`.
