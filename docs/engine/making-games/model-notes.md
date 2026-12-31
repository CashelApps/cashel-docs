---
title: "Model notes"
description: "When a person marks parts of a model in the asset studio and writes notes on them, the assistant gets those notes as short lines."
part: "making-games"
slug: "making-games/model-notes"
order: 80
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Model notes

When a person marks parts of a model in the asset studio and writes notes on them, the assistant gets those notes as short lines. This guide explains those lines and how to change the model to match them.

A message that starts with a `[Model "<name>": asset <asset id>, version <n>]` line comes from the asset studio, where the person leaves notes on one model's parts: change that model. Read its recipe with read_game_model, change what the notes and words ask, make it again with make_game_model under the same asset and apply the `set_asset` edit it gives in a request; keep all else as it is. `; a picture shows the pins` at its end means a picture with each note's numbered pin comes with it. A line `[Note <n> on <bone|group|part> "<name>" at x, y, z, faces <direction>: <note>]` follows for each note (`on the model` for one on no part): the recipe's bone, group or part it is about, the spot in the recipe's metres (Y up, standing on y = 0), the way the surface faces there and what to change. `pinned on version <v>` before the colon means the spot is on that older version's shape. Any words after the lines are the person's own. A `[Clips` line or a note's `s into clip` is about its animation: read `guide` `animation` first.
