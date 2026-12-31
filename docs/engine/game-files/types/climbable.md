---
title: "Climbable"
description: "Whether the faces of what wears a material can be climbed, by a character whose character.move has climb_walls on."
part: "game-files"
slug: "game-files/types/climbable"
order: 186
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Climbable

Whether the faces of what wears a material can be climbed, by a character whose `character.move` has `climb_walls` on.

One of: `auto` (The climber's own `climb_walls` decides: any face steep enough when it climbs `anywhere`, none when it climbs only what is `marked`.); `yes` (Its faces have holds, even for a climber that climbs only what is marked: rough rock, bark, ivy, a net.); `no` (Its faces have none, even for a climber that climbs anywhere: glass, ice, polished steel. Its top edge is still held and pulled up onto.).
