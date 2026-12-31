---
title: "The show box: how the game looks and sounds"
description: "These calls belong to the show box, the hook named on_show that runs each frame on the machine that draws it."
part: "scripting"
slug: "scripting/the-show-box-how-the-game-looks-and-sounds"
order: 28
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The show box: how the game looks and sounds

These calls belong to the show box, the hook named `on_show` that runs each frame on the machine that draws it. They draw pieces for that frame only, such as a rope's links or a glow ball, and pick the sound blocks a sound group plays through. Nothing they draw has a body or reaches another player, so use them for looks that need no game rule.

## `game.show_piece(shape, x, y, z, qx, qy, qz, qw, sx, sy, sz, [r], [g], [b])`

Draws a piece for this frame only, on the machine that draws it, as Roblox's client-only parts and Unity's `Graphics.RenderMesh`: a rope's links, a banner's parts, a glow ball. It is a built-in shape, `"box"`, `"sphere"`, `"capsule"` or `"plane"`, each a metre across (a capsule two tall), or the model of an object of the scene by its kind's id, which is tried first. Or it is one of the game's own models by its asset's id after `asset:`, such as `"asset:iron-sword"`, in the model's own size and materials with no object of the scene needed: the sword a data asset names, in the hand. In a flat game that is one of its pictures, drawn as wide and as tall as the size says, and mirrored where the width or the height is below 0. It stands at a place in the world, turned, sized along its own axes and tinted (white unless given). It has no body, nothing touches it, no other machine sees it and `fade_in_way` never fades it. Call it every frame the piece should show: a frame's pieces are gone by the next. A frame draws at most 256 pieces, all show calls together, and leaves the rest of that frame's undrawn. Only `on_show` calls it.

Takes:

- `shape` (text): a built-in shape, an object of the scene's kind, or `asset:` and the id of one of the game's models (a flat game's pictures)
- `x` (number): where its middle is, across, metres; for one of the game's models, where the model's own origin is
- `y` (number): the same, up
- `z` (number): the same, towards the viewer
- `qx` (number): its turn, as a quaternion
- `qy` (number): the turn's second part
- `qz` (number): the turn's third part
- `qw` (number): the turn's fourth part
- `sx` (number): its width, 0 to 1,000 metres; for a model, how many times its own width; a flat game's picture takes one below 0, mirrored
- `sy` (number): its height
- `sz` (number): its depth
- `r` (number, optional): its tint's red, 0 to 1; white without
- `g` (number, optional): its tint's green, 0 to 1
- `b` (number, optional): its tint's blue, 0 to 1

Returns nothing.

Stops with an error when it is called outside `on_show`, the show box's hook; or the shape is not a built-in shape, an object of the scene or `asset:` and an asset a piece can be drawn as; or a number is not a finite number, the turn is all zeros, a size is past 1,000 metres, or one is below 0 for anything but a flat game's picture.

Added in script API 163.

This form since script API 251.

## `game.show_sound(group, [sound])`

Plays a sound group through a live sound's blocks from this frame, on the machine that draws it, as Godot's bus effects and Unreal's submix effects: the patch's `in` is the group's own sound, so the same blocks make an echo, a filter or, reading no `in`, an instrument. Nil plays the group as it is again. A group's blocks have a cost limit; a group past it, or one whose patch is missing, plays as it is. Set its inputs with `show_sound_input`. A frame makes at most 64 sound changes, both functions together, and leaves the rest of that frame's out. Only `on_show` calls it.

Takes:

- `group` (text): the sound group, such as `"effects"`, or one an object's `mixer_group` names
- `sound` (sound, optional): a live sound whose patch the group plays through, or nil for none

Returns nothing.

Stops with an error when it is called outside `on_show`, the show box's hook; or the group is not 1 to 32 lower-case letters, digits or underscores; or the sound is not one of the game's sounds.

Added in script API 163.

## `game.show_sound_input(group, input, value)`

Sets one input of the blocks a sound group plays through, 0 to 1, from this frame: how wet an echo is, how far a filter closes, an instrument's pitch. It is kept until set again or the group's sound changes; an input the patch doesn't name does nothing. It counts as one of the frame's 64 sound changes. Only `on_show` calls it.

Takes:

- `group` (text): the sound group
- `input` (text): one of the patch's inputs, a lower-case name of up to 16 bytes
- `value` (number): kept within 0 and 1

Returns nothing.

Stops with an error when it is called outside `on_show`, the show box's hook; or the group is not 1 to 32 lower-case letters, digits or underscores; or the input is not a lower-case name of up to 16 bytes; or the value is not a finite number.

Added in script API 163.
