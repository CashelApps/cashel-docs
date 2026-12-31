---
title: "cast_ray"
description: "Reads the first solid in a scene along toward from from, up to reach (0 < reach ≤ 10,000)."
part: "plugins"
slug: "plugins/studio-calls/cast-ray"
order: 43
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# cast_ray

Reads the first solid in a scene along `toward` from `from`, up to `reach` (0 \< reach ≤ 10,000). Both vectors use x, y and z (zero or omitted in 2D). `scene` defaults to the scene the game starts in; `skip` holds up to 32 object ids to see through. A miss answers `{hit = false}`. Only the open game is read, using its scene at the start of play; held edits haven't happened yet.

Needs `reaches.reads_game`. Since version 3. Only a boxed part has it: a free part's program has its own.
