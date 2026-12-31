---
title: "Cameras"
description: "These calls set each player's camera: its kind, where it is, where it looks and how wide it sees."
part: "scripting"
slug: "scripting/cameras"
order: 19
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Cameras

These calls set each player's camera: its kind, where it is, where it looks and how wide it sees. They can also move it smoothly and take a photo. Use them for cutscenes, zooms, pans and photo modes.

## `game.camera_type(player)`

Whether player `player`'s camera follows the game's own camera (`Custom`) or a script moves it (`Scriptable`), as Roblox's `workspace.CurrentCamera.CameraType`. Each part of a player's camera is what was set for that player, else what was set for every player (player 0), else the game's own.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number

Returns `type` (text): `Custom` or `Scriptable`.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008.

Added in script API 35.

## `game.set_camera_type(player, type)`

Sets player `player`'s camera type, as Roblox's `CameraType`. `Scriptable` holds the camera where it is, until a script moves it, and the game's own camera leaves it be; `Custom` hands it back to the game's own camera and forgets where a script put it. Set for every player (player 0), it takes the place of each player's own. It is kept with the game and comes back with a rollback.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `type` (text): `Custom` or `Scriptable`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the type is not `Custom` or `Scriptable`; or the game is not 3D, so it has no camera a script can move.

Added in script API 35.

## `game.camera_cframe(player)`

Where player `player`'s camera sees from and which way it looks, as Roblox's `CFrame`: where a script put it while it is `Scriptable`, else where the game's own camera is as the tick starts. A camera looks along its own -z.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number

Returns `x` (number): its position, across; `y` (number): its position, up; `z` (number): its position, towards the viewer; `qx` (number): its rotation as a unit quaternion: x; `qy` (number): y; `qz` (number): z; `qw` (number): w.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008.

Added in script API 35.

## `game.set_camera_cframe(player, x, y, z, qx, qy, qz, qw)`

Puts player `player`'s camera at a place, turned by a unit quaternion, as setting Roblox's `CFrame`. Players see it there while the camera is `Scriptable`. Set for every player (player 0), it takes the place of each player's own. It is kept with the game and comes back with a rollback.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `x` (number): the position, across
- `y` (number): the position, up
- `z` (number): the position, towards the viewer
- `qx` (number): the rotation as a unit quaternion: x
- `qy` (number): y
- `qz` (number): z
- `qw` (number): w

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or a number is not finite and within a 32-bit float, or the rotation is all zero; or the game is not 3D, so it has no camera a script can move.

Added in script API 35.

## `game.shake_camera(player, strength, seconds, [frequency])`

Adds a short, fading motion to player `player`'s current view, including a view moved by a camera behaviour, script or tween. It respects the player's camera motion setting. Replace a shake by asking again, or stop it with a zero strength or duration. It only changes drawing, shifting a 2D view and shifting and rolling a 3D view. An online viewer sees the effect only when their device runs the issuing script.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `strength` (number): 0 to 1
- `seconds` (number): 0 to 5 seconds of game time
- `frequency` (number, optional): 1 to 30 Hz, default 12

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or a number is not finite or is outside its range; or this tick already made as many changes as it may.

Added in script API 166.

## `game.set_pixel_camera([pixels])`

Puts pixel art on whole pixels of the screen as the game's own 2D camera follows, as the world's `pixel_camera` does: the art's pixels a tile, such as 16, so the picture moves by whole screen pixels and shows the art at a whole-number size, as Unity's Pixel Perfect Camera does. 0 draws smoothly, for a zoom or a pan that should glide; nil follows the world's `pixel_camera` again. It only changes drawing, never the game's state, for every player on this device: a click still picks what is drawn under it. An online viewer sees it only when their device runs the script, and a loaded save follows the world's again. A camera the person moves themselves keeps its own.

Takes:

- `pixels` (integer, optional): the art's pixels a tile, 0 to 1024, 0 smooth, nil the world's

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the pixels are not a whole number from 0 to 1024; or this tick already made as many changes as it may.

Added in script API 206.

## `game.camera_field_of_view(player)`

How wide player `player`'s camera sees, in degrees from the top of the picture to its bottom, as Roblox's `FieldOfView`: what a script set, else the game's own camera's.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number

Returns `degrees` (number): the field of view, 1 to 120.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008.

Added in script API 35.

## `game.set_camera_field_of_view(player, degrees)`

Sets how wide player `player`'s camera sees, as Roblox's `FieldOfView`: lower zooms in, as a scope does. It holds whether the game's own camera or a script moves the camera. Set for every player (player 0), it takes the place of each player's own.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `degrees` (number): the field of view, top to bottom, 1 to 120

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the field of view is not from 1 to 120 degrees; or the game is not 3D, so it has no camera a script can move.

Added in script API 35.

## `game.camera_focus(player)`

Player `player`'s camera's `Focus`, as Roblox's: the point a big world streams in around for the player, as well as round the camera's own place; what a script set, else the camera's own place. Nothing is drawn from it.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number

Returns `x` (number): across; `y` (number): up; `z` (number): towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008.

Added in script API 35.

## `game.set_camera_focus(player, x, y, z)`

Sets player `player`'s camera's `Focus`, as Roblox's: the point a big world streams in around for the player, as well as round the camera's own place. Nothing is drawn from it. Set for every player (player 0), it takes the place of each player's own.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or a number is not finite and within a 32-bit float; or the game is not 3D, so it has no camera a script can move.

Added in script API 35.

## `game.camera_subject(player)`

The object player `player`'s camera keeps in view: the one a script gave `game.set_camera_subject`, or nil while it keeps the player, as it does until a script says otherwise. An object no longer in play reads as nil.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number

Returns `object` (object or nil): what the camera keeps in view, or nil for the player.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008.

Added in script API 183.

## `game.set_camera_subject(player, [object])`

Sets the object player `player`'s camera keeps in view, as Roblox's Invisicam fades what stands between a camera and its `CameraSubject` and Cinemachine's Deoccluder keeps its target in sight: what stands between the camera and the object fades, and a roof over it comes off, as for the player, so a crash camera that follows a falling rider keeps the rider in sight. It does not move the camera: a script still sets its place. Give an object in play (a copy made this tick counts from the next). nil hands the camera back to the player, as the object leaving play does. Set for every player (player 0), it takes the place of each player's own.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `object` (object, optional): the object to keep in view, or nil to keep the player

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the object does not exist (see `exists`); or the game is not 3D, so it has no camera a script can move.

Added in script API 183.

## `game.tween_camera(player, part, ticks, style, direction, delay, repeats, reverses, x, [y], [z], [w])`

Tweens a part of player `player`'s camera towards a goal, as `TweenService` does with `workspace.CurrentCamera`: its `position` (x, y, z), `rotation` (a unit quaternion), `field_of_view` (degrees) or `focus` (x, y, z). A newer tween of the same part replaces the older. When it ends it raises `tween_camera_<part>` with the note `Camera<player>` on the object the player controls, or on no object for every player's camera or a player who controls none; a script's own events carry no note. From API 211 the part may also be a screen effect's setting, one `game.set_camera_lighting` takes that isn't a switch or `tone_mapping`: `x` is its number, or `x`, `y` and `z` its red, green and blue. It ends with `tween_camera_` and the setting's name, cut as `game.tween` says when it is long.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `part` (text): `position`, `rotation`, `field_of_view` or `focus`; from API 211 also a screen effect's setting, such as `vignette`
- `ticks` (integer): how long one play takes, in ticks
- `style` (text): the easing style
- `direction` (text): `In`, `Out` or `InOut`
- `delay` (integer): ticks to wait before it starts
- `repeats` (integer): how many times it plays again; -1 for ever
- `reverses` (boolean): whether each play goes back to the start
- `x` (number): the goal: x, the quaternion's x, or the degrees
- `y` (number, optional): the goal's y, for a place or a rotation
- `z` (number, optional): the goal's z, for a place or a rotation
- `w` (number, optional): the goal's w, for a rotation

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the part is not one listed; or the style or direction is not one listed; or the ticks or delay are not whole numbers from 0 to 16,777,216, or the repeats not a whole number from -1 to 1,000,000; or a goal part is not finite and within a 32-bit float, a rotation is all zero, or a field of view is not from 1 to 120; or the game is not 3D, so it has no camera a script can move; or the tick already asked for 512 tween changes.

Added in script API 35.

## `game.tween_camera_stop(player, part, [pause])`

Pauses or cancels the tween of a part of player `player`'s camera. Either way the part stays where the tween left it; a cancelled tween raises no event. Nothing happens when no tween is running.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `part` (text): `position`, `rotation`, `field_of_view` or `focus`; from API 211 also a screen effect's setting, such as `vignette`
- `pause` (boolean, optional): true to pause, so the same tween played again carries on; cancels when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the part is not one listed; or the game is not 3D, so it has no camera a script can move; or the tick already asked for 512 tween changes.

Added in script API 35.

## `game.camera_lighting(player, setting)`

One of the screen effects' settings as player `player`'s camera draws it: the camera's own, else every player's camera's, else the world's, which `game.lighting` reads. Each reads as `game.lighting` says. A camera object's own settings in the Game document are not counted. `workspace.CurrentCamera.Vignette` and the others read it.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `setting` (text): `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius`, `near_intensity`, `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`

Returns `value` (number): its number, or its red; `green` (number or nil): a colour's or a grade's green; `blue` (number or nil): a colour's or a grade's blue.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the setting is not a screen effect's.

Added in script API 211.

## `game.set_camera_lighting(player, setting, value, [green], [blue])`

Sets one of the screen effects' settings for player `player`'s camera alone: that player sees it in place of the world's, whatever `game.set_lighting` does after, until `game.clear_camera_lighting` gives it back. Set for every player (player 0), it takes the place of each player's own. Values are those `game.set_lighting` takes, kept within the same ranges. It is saved with the game, comes back with a rollback and is carried to the players. `workspace.CurrentCamera.Vignette = 0.5` and the others do the same, as does a `BloomEffect`, `ColorCorrectionEffect` or `DepthOfFieldEffect` put on a camera.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `setting` (text): `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius`, `near_intensity`, `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`
- `value` (number): the setting's number, a colour curve's name for `tone_mapping`, or a colour's or a grade's red
- `green` (number, optional): a colour's or a grade's green
- `blue` (number, optional): a colour's or a grade's blue

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the setting is not a screen effect's; or a part is not a finite number; or the game is not 3D, so it has no camera a script can move.

Added in script API 211.

## `game.clear_camera_lighting(player, setting)`

Gives one of player `player`'s camera's screen effect settings back: stops its tween and forgets what scripts set on the camera, so the player sees every player's camera's again, or the world's. For player 0 it forgets every player's own too. Nothing changes for a setting no script set on the camera.

Takes:

- `player` (integer): whose camera: 0 for every player's, else the player's number
- `setting` (text): `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius`, `near_intensity`, `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the player is not a whole number from 0, every player's, to 1,008; or the setting is not a screen effect's; or the game is not 3D, so it has no camera a script can move; or the tick already asked for 512 tween changes.

Added in script API 211.

## `game.photo(name, camera, [width], [height])`

Takes a photo through a camera object, as a speed camera keeps the car it caught: one moment of what the object sees, kept under a name for the game's screens to show as `<img src="photo:<name>">`, while the world moves on. Taking one again under the same name replaces it. The camera is one of the game's own objects: in a 3D game it sees as a `view:` picture of it does (its `fov`, or an orthographic camera's `ymag`); in a 2D game its position and size mark the area photographed, widened to the photo's shape, and a pixel-art game's comes at its art pixels and palette. The game keeps which photos there are, from which camera and at which tick, saved and rolled back with it and sent to every player, never their pixels: a machine running the game's scripts draws a photo from the first frame that shows its tick, so a replay shows the same one; a big shared world's player, whose machine runs no scripts, draws it a moment later, when the server tells it, so their photo shows the world as their machine has it then; and a game loaded from a save draws it again from where its camera is then. A game keeps 16 photos; a new one past that lets the oldest go. Taking one costs the frame that draws it about what a camera view of its size costs that frame, and nothing after. A camera that is a copy made in play, or has no place in the world, takes no photo: the game's script report says why.

Takes:

- `name` (event): the photo's name, as screens show it
- `camera` (object): the camera object it looks through
- `width` (integer, optional): its width in pixels, 8 to 1024; 640 if left out
- `height` (integer, optional): its height in pixels, 8 to 1024; 360 if left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or called in the start-up step, before play begins; or the name is not 1 to 32 lower-case letters, digits or underscores; or the camera does not exist, or is leaving play; or the width or height is not a whole number from 8 to 1024.

Added in script API 60.
