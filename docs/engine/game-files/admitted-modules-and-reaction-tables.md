---
title: "Admitted modules and reaction tables"
description: "A plugin part can be WebAssembly made with any compiler, or a simple table of reactions."
part: "game-files"
slug: "game-files/admitted-modules-and-reaction-tables"
order: 402
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Admitted modules and reaction tables

A plugin part can be WebAssembly made with any compiler, or a simple table of reactions. The Studio checks such a part and copies it into the game, so the game keeps its own copy. This page covers how both are stored in the game file.

A plugin's part may be WebAssembly a builder made with any compiler, or a table of reactions (from format 92). The Studio copies such a part into the game, as it does a plugin's scripts, and the game holds its own copy: a game without them is unchanged.
- An admitted module is `scripts/<script>.wasm.json`, which `set_admitted_module` adds or replaces and `remove_admitted_module` takes away; only the Studio writes it, after the module passes its checks. It holds `wasm` (the module's bytes as base64 lines of 57 bytes, 76 letters, the last shorter), `hash` (their SHA-256, `sha256:` and 64 lower-case hex digits), `verdict` (`too_big`: the functions found too big to ever call, at most 64; split such a function into smaller ones) and `from` (the plugin). It is the script of its id: rules, objects and behaviours run it as they run a Luau or AssemblyScript script, through the same game calls, in the same safety box and under the same work budget. One module is at most 1,024 KB and every module and compiled script together at most 4,096 KB. A script of the same id takes its place, and it takes a script's; a game holding both is a problem until one goes. A function too big to call, and a module from a plugin the game has no note of, are listed but never refuse a change.
- A reaction table is `reactions/<table>.json`, which `set_reaction_table` adds or replaces and `remove_reaction_table` takes away: more rows for the `reacts` behaviour of each object whose `table` setting names it, played after the behaviour's own row (which it has only when it sets `when` itself), at most 16 rows in all. It holds `description`, `rows` (1 to 16, one a line, each a `when` and what to do then, with the behaviour's own setting names and bounds: `within`, `sound`, `volume`, `sound_far`, `noise`, `move`, `say` and `rest`) and `from` (the plugin). A row's `sound` the game doesn't have, a value the behaviour's setting can't hold, and an object playing a table the game doesn't have are problems; a table from a plugin the game has no note of is listed but never refuses a change. A game holds at most 256 tables.
- A game moves to format 92 when it first holds either, in the same change; removing them keeps format 92. In the text form each module is an `admitted <script>` block after the compiled code, and each table a `reaction-table <id>` block after the sound events, holding the same JSON behind `| `.
