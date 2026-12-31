---
title: "Provenance"
description: "The provenance record every asset carries."
part: "game-files"
slug: "game-files/types/provenance"
order: 328
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Provenance

The provenance record every asset carries. The Studio fills it when it makes or brings in an asset.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `source` | `AssetSource` | yes | Where it came from. |
| `import_batch_id` | text or null | no | Groups one batch of imported files without keeping a local path. |
| `licence` | text or null | no | Its licence. |
| `licence_status` | `LicenceStatus` or null | no | The origin of the licence decision. Absent for older files. |
| `made_on` | text or null | no | The day it was made, as `YYYY-MM-DD`. |
| `maker_run` | `MakerRun` or null | no | For a model a maker made from a picture (from format 119): which maker, the picture's SHA-256, the seed and the settings asked for, so the same model can be asked for again with more or fewer triangles. |
| `model` | text or null | no | The model, for generated assets. |
| `original` | text or null | no | For a person's own picture or model whose import changed its file (from format 58): the file as the person gave it, `sha256:` and 64 lower-case hex digits, kept beside the game, so the game's copy can be made again from it at another `picture_size` without importing again, as Unity, Unreal and Godot keep a texture's source file. For a tile set the person imported from a level (from format 123): the level's files as its editor wrote them, so the level can be sent back to that editor. Absent when the kept file is the person's file as given. |
| `picture_run` | `PictureRun` or null | no | For a picture the Studio's picture maker painted, or a material picture made from one, what was asked for and which maker painted it. |
| `plan_tier` | text or null | no | The provider plan tier it was made on. |
| `provider` | text or null | no | The provider, for generated assets; for a person's own file, who made it, as the licence or read-me beside it says. |
| `recipe_run` | `ModelRun` or null | no | For a model written as code, how it was made: its recipe, values, seed and tool versions. |
| `sound_run` | `SoundRun` or null | no | For a sound the Studio's sound maker made, what was asked for and which maker made it. |
| `source_url` | text or null | no | Public HTTPS source of the asset, excluding credentials and queries. |
| `territory` | text or null | no | Where the licence allows it to be used. |
