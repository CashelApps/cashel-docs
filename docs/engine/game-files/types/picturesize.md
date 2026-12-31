---
title: "PictureSize"
description: "The most a person's own picture, or each of a model's pictures, is kept on its longer side, its shape kept: Unity's Max Size, Unreal's Maximum Texture Size and Godot's size limit, one setting for each picture."
part: "game-files"
slug: "game-files/types/picturesize"
order: 323
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PictureSize

The most a person's own picture, or each of a model's pictures, is kept on its longer side, its shape kept: Unity's Max Size, Unreal's Maximum Texture Size and Godot's size limit, one setting for each picture. The game's copy is made again from the person's original whenever it changes, so a far prop can be kept at 512 and set back to 2,048 later without losing detail.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `as_is` | true or false | no | For a model the person imported, whether its pictures are kept at their own size (from game format 113): the game keeps the model as its file gave it, with pictures up to 8,192 on a side, and every computer draws each picture as big as it takes, never more than the file's, making it smaller where it can't take all of it rather than refusing the game. Unity, Unreal and Godot import a texture at its own size unless a max size is set; this is that, for one model. Not with a most-side, which keeps the pictures smaller instead. |
| `each` | map from text matching `^\d+$` to whole number from 0 | no | For a model, the most one of its pictures is, by the picture's place in the model's list of images (from 0), in place of `most`. |
| `exact` | true or false | no | For a picture or model, whether a build to publish keeps its pictures exactly as the game has them (from game format 99): for writing, fine lines or numbers a lossy copy would spoil. Otherwise a build may keep a model's opaque pictures as JPEG, as Unity's, Unreal's and Godot's builds compress a texture unless it opts out (Unity's Compression None, Godot's Lossless mode). It changes nothing the game draws in the Studio. |
| `most` | whole number from 0 or null | no | The most each picture is on its longer side, in pixels, from 1 to 2,048; absent, 2,048. |
