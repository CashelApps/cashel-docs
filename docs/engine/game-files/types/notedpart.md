---
title: "NotedPart"
description: "One part a game took from a plugin."
part: "game-files"
slug: "game-files/types/notedpart"
order: 308
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# NotedPart

One part a game took from a plugin.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `files` | map of text | yes | The game files it became, by path such as `scripts/acme-rivers-floats.luau`, each with the SHA-256 of what was copied, so a file changed in the game since is told apart from the plugin's. |
| `kind` | text | yes | Its kind in the plugin's manifest, such as `behaviour` or `shader`. |
