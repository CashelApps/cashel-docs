---
title: "VoiceConsent"
description: "A real person's consent to a voice made from or like theirs: who agreed, when, to what, and where their signed agreement is kept."
part: "game-files"
slug: "game-files/types/voiceconsent"
order: 379
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# VoiceConsent

A real person's consent to a voice made from or like theirs: who agreed, when, to what, and where their signed agreement is kept. The agreement itself is never in the game.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `agreed` | text | yes | The day they agreed, as `YYYY-MM-DD`. |
| `covers` | text | yes | What they agreed to: "the villager Mara in this game only". |
| `kept` | text | yes | Where the signed agreement is kept: a file's name or a place, never the agreement. |
| `person` | text | yes | Who, as they agreed to be named. |
