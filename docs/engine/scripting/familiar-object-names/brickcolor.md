---
title: "BrickColor"
description: "One of Roblox's named colours, which name teams."
part: "scripting"
slug: "scripting/familiar-object-names/brickcolor"
order: 55
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# BrickColor

One of Roblox's named colours, which name teams.

- `BrickColor.new(name: string | number | Color3, g: number?, b: number?)`: The colour of a name such as `"Bright red"`, a number such as `21`, or the nearest to a `Color3` or to red, green and blue from 0 to 1. A name or number it doesn't know is Medium stone grey, as in Roblox.
- `BrickColor.White()`: White.
- `BrickColor.Gray()`: Medium stone grey.
- `BrickColor.DarkGray()`: Dark stone grey.
- `BrickColor.Black()`: Black.
- `BrickColor.Red()`: Bright red.
- `BrickColor.Yellow()`: Bright yellow.
- `BrickColor.Green()`: Dark green.
- `BrickColor.Blue()`: Bright blue.
- `.Name` (string): Its name, such as `"Bright red"`.
- `.Number` (number): Its number, such as `21`.
- `.Color` (Color3): Its colour.
- `.r` (number): Red, 0 to 1.
- `.g` (number): Green, 0 to 1.
- `.b` (number): Blue, 0 to 1.
