---
title: "PictureRecipe"
description: "The picture recipe an image asset can be drawn again from: the recipe of a picture a material's code drew."
part: "game-files"
slug: "game-files/types/picturerecipe"
order: 321
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PictureRecipe

The picture recipe an image asset can be drawn again from: the recipe of a picture a material's code drew. The PNG (`content`) stays the picture. With the world's `picture_recipes` switch on, a build carries the recipe in place of the PNG: a smaller download, drawn as the game opens. Not every code-made picture has one.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `file` | text | yes | The recipe file's hash, `sha256:` and 64 lower-case hex digits; the file is kept beside the game's pictures as `<hex>.recipe.json`. |
| `picture` | text | yes | The picture's name in the recipe, such as `map` or `normal_map`. |
| `seed` | whole number from 0 | no | The seed it is drawn with: 0 is the picture as its code drew it, and each other seed a variant that still tiles. |
