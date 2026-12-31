---
title: "Photos"
description: "This guide takes photos inside a game: speed camera tickets, CCTV stills and photo modes."
part: "making-games"
slug: "making-games/photos"
order: 157
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Photos

This guide takes photos inside a game: speed camera tickets, CCTV stills and photo modes. Read it when a game should capture a moment as a picture.

Photos: a speed camera's ticket, a CCTV still, a finish-line or photo-mode shot keeps one moment of a camera's view while the world moves on. A script takes one with `game.photo(name, camera, width, height)`: `name` is 1 to 32 lower-case letters, digits or _, `camera` one of the game's own objects (in 3D it sees through its `fov`; in 2D its position and size mark the area, widened to the photo's shape; never a copy made in play), and the size 640 by 360 pixels unless given (8 to 1024 each way). Taking one again under the same name replaces it. Any screen, flat or in the world, shows it as `<img src="photo:ticket">`; put it under a `v-if` on a value the script sets, so nothing shows before the first. A speed camera's ticket: in the `sensor` box's `Touched`, when `AssemblyLinearVelocity.Magnitude` is over the limit, call `game.photo("ticket", workspace.SpeedCamera)` and set the sign's `ticket.speed` and `ticket.caught` attributes. A game keeps 16 photos and lets the oldest go past that, so reuse names. They are saved and replayed with the game; in a big shared world each player's photo appears a moment later. A pixel-art game's come at its art pixels and palette, sharp. With no script, `<c-scene camera="id" :hold="value">` stills a live view unless the value is false or nil.
