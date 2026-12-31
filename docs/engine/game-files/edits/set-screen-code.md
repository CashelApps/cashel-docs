---
title: "set_screen_code"
description: "Keep an AssemblyScript screen script's compiled code (from format 20)."
part: "game-files"
slug: "game-files/edits/set-screen-code"
order: 33
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_screen_code

Keep an AssemblyScript screen script's compiled code (from format 20). The Studio compiles the script and sends this with its source; only the Studio's own compiling sends it. Its `hash` must match the script, or the game says the script needs compiling again.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | `CompiledCode` | yes | The compiled code. |
| `screen` | `ScreenId` | yes | The screen whose script it was compiled from. |
