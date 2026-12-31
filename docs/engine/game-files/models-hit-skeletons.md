---
title: "Models' hit skeletons"
description: "A hit skeleton lets a game tell which part of a character a shot or a blow lands on."
part: "game-files"
slug: "game-files/models-hit-skeletons"
order: 422
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Models' hit skeletons

A hit skeleton lets a game tell which part of a character a shot or a blow lands on. The Studio prepares it once from the model file, with a hit shape round each main bone, and hits on it land the same on every machine. This page covers how it is stored.

A model's hit skeleton lets the game judge hits against a character's limbs as its clips move them. The Studio prepares it once from the model's file and keeps it beside the model's record, as it keeps a model's shape: up to 20 bones that carry a part of the body, whatever the bones are named, and a hit shape round each. Hits on it land the same on every computer, online too.
- A model's hit skeleton (`set_model_skeleton`) names its preparer, the `sha256:` content of the model file it was made from, and its data as base64: 1 to 20 hit bones, at most 96 nodes and 1024 clips, at most 2048 KB for one model and 16 MB for every model together. Only the Studio's preparing sets one; one made from a file the model's record no longer names isn't used. A skeleton for a model the game no longer has is a problem (`remove_model_skeleton` takes it away), and removing a model removes its skeleton.
- A game moves to format 61 when it first keeps a model's hit skeleton, in the same change; removing every one keeps format 61. The files hold no skeletons: the Studio keeps them in the game itself.
- Each hit bone may also keep its own surface, which the Studio keeps for a model whose body's hits are judged from its bones: the triangles of the drawn body it carries, at most 8192 across a skeleton's bones, which a shot is judged against. A game moves to format 84 when it first keeps a skeleton whose bones keep their surfaces.
