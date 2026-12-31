---
title: "SoundRun"
description: "How a sound the Studio's sound maker made was made: what was asked for, which maker made it and the file it gave back."
part: "game-files"
slug: "game-files/types/soundrun"
order: 362
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SoundRun

How a sound the Studio's sound maker made was made: what was asked for, which maker made it and the file it gave back. A maker is a trained model, so asking again need not give the same file; the record says where the sound came from, and the provenance's model and licence say under which terms. A sound with one never goes into training data.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `asked` | text | yes | What was asked for, in plain words, such as "a wooden door creaking open". |
| `file` | text | yes | The file's hash: `sha256:` and 64 lower-case hex digits, the same as the asset's content. |
| `maker` | text | yes | The maker. |
| `seconds` | number | yes | The length asked for, in seconds. |
| `seed` | whole number from 0 | yes | The seed it was made with. |
| `version` | text | yes | The maker's version. |
| `code` | `SoundCode` or null | no | The code that made it, for a sound written as code (from format 54); absent for a sound a sound maker made, and on every sound made before. |
| `looped` | true or false | no | Whether it was asked to loop without a seam. |
