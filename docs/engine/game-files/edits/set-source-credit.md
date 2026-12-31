---
title: "set_source_credit"
description: "Records a source of the game world for its credits, in game.json's source_credits and a source-credit line in the text form."
part: "game-files"
slug: "game-files/edits/set-source-credit"
order: 112
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_source_credit

Records a source of the game world for its credits, in `game.json`'s `source_credits` and a `source-credit` line in the text form. Format 93. Assets keep their own provenance.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `source` | `Key` | yes | The source's stable key. |
| `text` | text or null | no | The credit line. Null removes that source. |
