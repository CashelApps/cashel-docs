---
title: "decode_json"
description: "Reads JSON text into tables with the Studio's own reader: studio.decode_json({text = pasted}) gives its value, for a file the person picked, a paste or anything else the plugin holds as text."
part: "plugins"
slug: "plugins/studio-calls/decode-json"
order: 58
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# decode_json

Reads JSON text into tables with the Studio's own reader: `studio.decode_json({text = pasted})` gives its value, for a file the person picked, a paste or anything else the plugin holds as text. For the open game's own files use `read_game_json`. A list becomes a table from 1 and an empty object one that is written back as an object. `null` is nil, so a key holding it is left out, and in a list it leaves a gap that `#` can't count past. Text that isn't JSON is refused with the line and column of the mistake. A value that nests more than 64 deep is refused too.

Needs nothing. Since version 10. Only a boxed part has it: a free part's program has its own.
