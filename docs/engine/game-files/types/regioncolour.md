---
title: "RegionColour"
description: "A region's colour."
part: "game-files"
slug: "game-files/types/regioncolour"
order: 332
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# RegionColour

A region's colour. A colour string multiplies its picture, which can only darken a painted one. {"tone": "#rrggbb"} sets the picture's average to that colour and keeps its shading, freckles and muscle lines. A game that wants another look paints its own `layers` picture over the region, or replaces the region's picture.

One of: `Colour` (Multiplies the region's picture by this colour.); `tone` (Sets the picture's average to this colour.).
