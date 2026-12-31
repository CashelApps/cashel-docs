---
title: "CameraView"
description: "A material's live camera view: what a camera sees, a mirror, or a way through to another part."
part: "game-files"
slug: "game-files/types/cameraview"
order: 182
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CameraView

A material's live camera view: what a camera sees, a mirror, or a way through to another part. Exactly one of `camera`, `portal` and `mirror` alone says which; `mirror` beside `camera` turns that camera's picture left to right, as a car's rear-view mirror does. It is a look each computer draws for itself: scripts never read it, and it is never part of the game's state.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `camera` | `ObjectId` or null | no | The object it is seen from, usually a `camera`: it looks along the object's front with its `fov`, `near` and `far`, and follows it as it moves. A copy of a template looks through its own copy's camera when the template holds both. |
| `mirror` | true or false | no | On its own, a looking glass: the part's flat face shows the world in front of it, reflected for where the player stands. Beside `camera`, that camera's picture turned left to right. |
| `portal` | `ObjectId` or null | no | The part this one is a way through to (a portal): looking in at this part's face shows what is seen out of that part's front, with the right depth from where the player stands. It moves nobody: a script that takes players through sets their place itself. |
| `redraw` | `ViewRedraw` or null | no | How often it is drawn again; left out, the world's `camera_view_redraw`. |
| `size` | 2 × whole number from 0 | no | The most pixels the view is drawn at, across and down, each 16 to 1024; left out, 512 by 512. Match its shape to the face's, or a camera's picture stretches; a mirror and a portal never do. The view may be drawn at fewer. |
