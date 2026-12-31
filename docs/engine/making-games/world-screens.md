---
title: "World screens"
description: "This guide puts screens inside the game world: TVs, signs and car displays."
part: "making-games"
slug: "making-games/world-screens"
order: 156
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# World screens

This guide puts screens inside the game world: TVs, signs and car displays. Read it when a screen should be on a thing, not on top of the view.

World screens: a TV, speed sign, billboard, shop sign, ATM, computer or car display shows a game screen (written as the `screens` guide says) on an object. Give the object a game material whose `screen` names the screen and whose `screen_size` [w, h] is its picture in pixels (small for a pixel-art LED sign); its `type` lights it, and `emissive` with `emissive_nits` makes it glow like a display. A screen reading `self` (the wearing object's state: self.radar.speed on a speed sign) or `root` (the outermost object holding it: root.dashboard.speed on a display a car holds) gets its own copy on each object wearing it, copies made in play too, each with its own values, local values and parts; one reading neither is one picture shared by all, as a stadium's matching screens. At most 16 draw in one frame; past that, some may stay dark. A click, a locked pointer's middle or the pad's south button (within 8 m) presses the part aimed at (empty glass stays the game's), and GetMouse().Target tells a script which object it was. Pressing a button on one with several, or the object's `screen_use` action aimed at it within 8 m, puts it in use: arrows, d-pad, Enter and Back work it until Back or walking away. Held, a seat's `seat_touch` action frees a locked pointer over the cabin, and the world's `world_touch` anywhere, on foot too (a phone in the hand); a press then never puts a screen in use. \<img src="view:camera-id"> shows a camera live, as a reversing camera or CCTV; a part showing one with no screen, a mirror or a portal: `camera views`; a still, a speed camera's ticket: `photos`. A speed camera is a `sensor` box across the road whose script's `Touched` reads `AssemblyLinearVelocity.Magnitude` (metres a second) on what touched it and sets the sign's `radar.speed` attribute; an LED roadworks or crash sign shows a declared `sign` state's text or choice field that a rule or script sets, in a pixel font with glow. read_game screens `check` checks each at its own size.
