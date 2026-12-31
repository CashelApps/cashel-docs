---
title: "AssetRecord"
description: "One asset reference."
part: "game-files"
slug: "game-files/types/assetrecord"
order: 173
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AssetRecord

One asset reference. The file itself is kept apart from the game file; `content` names it by hash.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `kind` | `AssetKind` | yes | What it is. |
| `name` | text | yes | The name people see. |
| `provenance` | `Provenance` | yes | Where it came from. |
| `card` | `Words` or null | no | The words of its asset card (from game format 121): what describes it for the Marketplace's search, written by the builder or their AI and kept in the card's shape. The measured facts are never kept here: the Studio measures them from the file each time it makes a card. |
| `content` | text or null | no | `sha256:` and 64 lower-case hex digits, once the bytes exist. |
| `model` | `ModelFacts` or null | no | For a 3D model, what its file holds. |
| `picture_size` | `PictureSize` or null | no | For a person's own picture or model, the most its pictures are kept on a side (from format 58), as Unity's Max Size, Unreal's Maximum Texture Size and Godot's size limit; absent, the most the game draws (2,048 pixels). |
| `recipe` | `PictureRecipe` or null | no | For a picture drawn as code, the picture recipe that draws its PNG again to the byte (from game format 98). |
| `scenery` | `SceneryRecipe` or null | no | For a model that is a recipe (from game format 147): the recipe and the seeds the game keeps of it, each another model. The file (`content`) is the first of them, whose materials draw them all. |
| `sound` | `SoundFacts` or null | no | For a sound or music, what its file holds, so scripts know how long it lasts and when it ends. |
| `video` | `VideoFacts` or null | no | For a video, what its file holds, so the game knows its size, its length and its sound without opening it. |
