---
title: "AiVoice"
description: "How an AI character sounds: the voice its lines are said in."
part: "game-files"
slug: "game-files/types/aivoice"
order: 167
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiVoice

How an AI character sounds: the voice its lines are said in.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `described` | text | yes | What it sounds like, in the builder's own words, one line of at most 200 bytes: "an old miller, slow and warm". |
| `maker` | text | yes | The voice maker it is made with, as the Studio's voice list names it, 1 to 32 lower-case letters, digits, `-` or `_`. Its `mix` names that maker's own voices. |
| `mix` | map of whole number from 0 | yes | The maker's own voices it is a mix of, by name as the Studio's voice list gives them, each a share from 1 to 100 of the whole, 1 to 4 of them. Shares are of their sum, so 70 and 30 sound as 7 and 3 do. |
| `based_on` | `VoiceConsent` or null | no | The real person it is made from or made to sound like, with their consent; none for a voice the maker made up from its own voices. |
| `browser_speech` | true or false | no | Whether a browser that can't make the voice itself may say its fresh lines in the browser's own voice instead, where it may voice them live at all. False unless set. |
| `lines` | map of `AssetId` | no | The lines said in it that were made in the Studio, each as it is heard (a `{name}` already filled in), with the sound it plays: at most 1024, each one line of at most 600 bytes. A line heard with exactly these words plays its sound from the character, on every machine and at every level of the game's ladder that voices recorded lines, with no model. |
| `live` | true or false | no | Whether its fresh lines, ones no builder wrote, may be voiced live where the game's `ai_detail_voice` allows it: made on the player's machine, or by a voice service. Off, they are shown only as subtitles. Never in a game for children, whatever this says. Default true. |
| `speed` | whole number from 0 | no | How fast it speaks, in percent of its maker's own pace, 50 through 200. Default 100. |
