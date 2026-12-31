---
title: "Models' collision shapes and break solids"
description: "An object showing a model can collide using the model's own shape instead of a simple box or ball."
part: "game-files"
slug: "game-files/models-collision-shapes-and-break-solids"
order: 421
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Models' collision shapes and break solids

An object showing a model can collide using the model's own shape instead of a simple box or ball. The Studio prepares that shape once from the model file and keeps it with the game, along with the closed solid the model breaks as. This page covers both.

An object showing a model may collide by the model's own shape: its `collider` setting `hull` wraps the model in one convex hull, `hulls` follows its hollows with a few convex pieces, and `mesh` uses its own triangles, for still and kinematic bodies only. The game runs from its document alone, so the Studio prepares each model's shape once from the model's file, when a change first needs it, and keeps it beside the model's record, in the same change.
- A model's shape (`set_model_shape`) names its preparer, the `sha256:` content of the model file it was made from, and its data as base64: a hull of 4 to 256 points, 1 to 16 pieces of 4 to 64 points each, and a mesh of up to 8192 triangles (a more detailed model is simplified to that many as it is prepared), at most 512 KB for one model and 8 MB for every model together. Only the Studio's preparing sets one. A shape an object collides by that is missing, made from a file the model's record no longer names, or short of the kind an object asks for is a problem until the Studio prepares it again, which it does when it saves a change; until then the object collides as a box its model's size. A shape for a model the game no longer has is a problem too (`remove_model_shape` takes it away), and removing a model removes its shape.
- A game moves to format 33 when it first keeps a model's shape, in the same change; removing every one keeps format 33. The files hold no shapes: the Studio keeps them in the game itself.
- From format 45, a model's shape may also hold its break solid: the closed solid an object showing the model breaks as when its `breakable` setting names a material, the model's own triangles, each corner with its normal, picture place and colour and each triangle with the model material it shows, up to 8192 triangles (a more detailed model breaks a simpler copy of itself) and 256 materials. The Studio prepares it as it prepares a collision shape, when an object first breaks as the model; until then the object can't break and the game says so. A game moves to format 45 when it first keeps one, in the same change.
- From format 72, a model's shape may also hold a vehicle's shell: the model's own triangles with its glass and cut-out surfaces left out, up to 4096 triangles (a more detailed model is simplified to that many). The Studio keeps one for each model a vehicle is made of when one of its seats' `seat_fire` says how its rider fires or it is `seat_exposed`, so a shot from or into the seat meets the vehicle's real pillars, roof and doors and passes its real windows, open top and open bed; parts drawn as plain shapes rather than models leave nothing in it. Until it is kept, or when the vehicle shows no model, the seat's rider fires through every side above a sill a little above the seat, as the box round the vehicle says. A game moves to format 72 when it first keeps one, in the same change.
- In the text form, `model-shape <asset> "<preparer>" sha256:<hex>` blocks follow the shader translations and hold each shape's data as base64, 76 letters a line behind `| `.
