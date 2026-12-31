---
title: "FilmCamera"
description: "How a shot's camera moves."
part: "game-files"
slug: "game-files/types/filmcamera"
order: 232
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# FilmCamera

How a shot's camera moves.

One of: `game` (The game's own camera, as the player sees it.); `follow` (Follows an object at a framing, side and angle: behind it for a chase, at its side for a tracking shot, in front of it as it runs at the camera. The `to_` settings move the camera during the shot: `to_framing` pushes in or pulls out, `to_angle` cranes up or down, `to_side` arcs round.); `orbit` (Circles an object, or a point.); `still` (Stands at one place and turns to keep an object or a point in the picture, as a camera on a tripod does.); `path` (Flies through places in turn on a smooth curve, as a drone or a crane does, easing off at the start and the end.).
