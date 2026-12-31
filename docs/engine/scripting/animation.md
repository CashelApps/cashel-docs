---
title: "Animation"
description: "These calls play animations and tweens."
part: "scripting"
slug: "scripting/animation"
order: 11
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Animation

These calls play animations and tweens. A tween smoothly changes a value, such as a colour, the light or the wind, from one value to another over time. Other calls here read and pose a model's bones and set IK goals: IK, short for inverse kinematics, bends an arm or leg so a hand or foot reaches a point.

## `game.tween(object, property, ticks, style, direction, delay, repeats, reverses, x, [y], [z], [w])`

Moves one of an object's things smoothly to a goal over a number of ticks, eased along a curve. `property` is `"position"` (x, y and, in 3D, z; z stays where it is when left out), `"rotation"` (a quaternion; a flat object turns about the axis towards the viewer), since script API 7 `"colour"` (red, green, blue), `"transparency"`, `"size"` and, on a light, `"light_colour"` and `"brightness"`, or a number, whole-number or vector field the object carries; since script API 202 a 3D vector field too (x, y and z) or a colour field (red, green and blue from 0 to 1, landing on the same one-in-255 steps on every player; its opacity stays). The engine runs it on game ticks, so it is shared state that survives a rollback and a save. A newer tween of the same thing replaces the older one; playing a paused tween again carries it on. When it ends the engine raises the event `tween_` and the property's name (a field's `.` becomes `_`, cut to 32 characters) from and to the object. `style` is one of Linear, Sine, Quad, Cubic, Quart, Quint, Exponential, Circular, Back, Bounce or Elastic, or CSS's `cubic-bezier(x1, y1, x2, y2)` or `steps(n, jump-end)`; `TweenService` in Luau also accepts CSS and Penner names. Since script API 148 `property` may be a uniform of a 3D object's shader as Godot's tween path names it, `"shader_parameter/progress"`: its goal is 1 to 4 numbers, it starts from what a script set last, else its material's `uniforms`, else 0, and it ends with `tween_shader_parameter_` and the uniform's name, cut as any event name is (an event name holds at most 32 characters, so give a uniform that a script tweens a name of at most 9 letters); `tween_stop` takes the same path. From API 200, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes a tween too, which starts as it enters play, so it moves from its first tick; a position goal with no z keeps the z it enters play at. From API 229 `property` may be a setting of a look area, `"look_area/look_area_weight"`: its goal is one number, or a colour's three from 0 to 1, it starts from what a script set last, else the game document's, and it ends with `tween_look_area_` and the setting's name, cut the same way.

Takes:

- `object` (object): the object
- `property` (text): `"position"`, `"rotation"` or a field
- `ticks` (integer): how long one play takes, in ticks
- `style` (text): the easing style
- `direction` (text): `In`, `Out` or `InOut`
- `delay` (integer): ticks to wait before it starts
- `repeats` (integer): how many times it plays again; -1 for ever
- `reverses` (boolean): whether each play goes back to the start
- `x` (number): the goal: a position's x, a quaternion's x or a number
- `y` (number, optional): the goal's y
- `z` (number, optional): the goal's z
- `w` (number, optional): the quaternion's w

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is leaving play; or the property is not position, rotation or a number or vector field the object carries; or the style or direction is not one listed; or the ticks or delay are not whole numbers from 0 to 16,777,216, or the repeats not a whole number from -1 to 1,000,000; or a goal part is missing or not finite, a whole-number field's goal is not whole, or a rotation is all zeros; or the tick already asked for 512 tween changes.

Added in script API 5.

## `game.tween_stop(object, property, [pause])`

Pauses or cancels an object's tween of one thing. Either way the thing stays where the tween left it; a cancelled tween raises no event. Nothing happens when no tween is running. From API 200, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, for a tween the call gave it before.

Takes:

- `object` (object): the object
- `property` (text): `"position"`, `"rotation"` or a field
- `pause` (boolean, optional): true to pause, so the same tween played again carries on; cancels when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the property is not position, rotation or a number or vector field the object carries; or the tick already asked for 512 tween changes.

Added in script API 5.

## `game.tween_wind(ticks, style, direction, delay, repeats, reverses, x, y, z)`

Tweens the world's wind towards a goal, as `TweenService` does with `workspace.GlobalWind`. A newer tween of the wind replaces the older. When it ends it raises `tween_global_wind` on no object with the note `GlobalWind`, which only rules hear; a script's own events carry no note.

Takes:

- `ticks` (integer): how long one play takes, in ticks
- `style` (text): the easing style
- `direction` (text): `In`, `Out` or `InOut`
- `delay` (integer): ticks to wait before it starts
- `repeats` (integer): how many times it plays again; -1 for ever
- `reverses` (boolean): whether each play goes back to the start
- `x` (number): the goal's wind along x, metres a second
- `y` (number): the goal's wind up
- `z` (number): the goal's wind along z

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the style or direction is not one listed; or the ticks or delay are not whole numbers from 0 to 16,777,216, or the repeats not a whole number from -1 to 1,000,000; or a goal part is not a number from -100 to 100; or the tick already asked for 512 tween changes.

Added in script API 17.

## `game.tween_wind_stop([pause])`

Pauses or cancels the tween of the world's wind. Either way the wind stays where the tween left it; a cancelled tween raises no event. Nothing happens when no tween is running.

Takes:

- `pause` (boolean, optional): true to pause, so the same tween played again carries on; cancels when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the tick already asked for 512 tween changes.

Added in script API 17.

## `game.tween_lighting(setting, ticks, style, direction, delay, repeats, reverses, value, [green], [blue])`

Tweens one of the world's lighting settings towards a goal, as `TweenService` does with `Lighting`. A newer tween of the same setting replaces the older. A `clock_time` goal may be up to 48, the next day, so dusk can run on through midnight; the clock wraps round as it passes 24. When it ends it raises `tween_` and the setting's Roblox name in an event name's letters (`tween_clock_time`, `tween_fog_color`; an effect's number its member's, such as `tween_bloom_intensity`) on no object with the note `Lighting`, which only rules hear. An effect's switch is on or off, so it can't be tweened. Since script API 148 `setting` may be a uniform of the screen effects' shaders as `"shader_parameter/<name>"`, as `tween` takes one on an object, ending with `tween_shader_parameter_` and its name, cut as `tween` says; `tween_lighting_stop` takes the same path. A `vec4` uniform's fourth number follows `blue` in Luau. From API 211 the rest of the screen's own settings tween too, but for the `ambient_occlusion` and `antialias` switches and `tone_mapping`, which is one of a list: set those. They end with `tween_` and the setting's name, `ambient_occlusion_intensity` and `ambient_occlusion_radius` with `tween_occlusion_intensity` and `tween_occlusion_radius`. `game.tween_camera` tweens one player's.

Takes:

- `setting` (text): `clock_time`, `fog_start`, `fog_end`, `fog_density`, `fog_colour`, `rain`, `snow`, `ground_wetness`, `cloud_cover`, `cloud_density`, `cloud_colour`, or a screen effect's: `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius` or `near_intensity`, or since API 74 a sky setting `game.lighting` names; from API 211 also `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion_intensity` or `ambient_occlusion_radius`
- `ticks` (integer): how long one play takes, in ticks
- `style` (text): the easing style
- `direction` (text): `In`, `Out` or `InOut`
- `delay` (integer): ticks to wait before it starts
- `repeats` (integer): how many times it plays again; -1 for ever
- `reverses` (boolean): whether each play goes back to the start
- `value` (number): the goal: the setting's number, or a colour's red from 0 to 1
- `green` (number, optional): a colour goal's green, from 0 to 1
- `blue` (number, optional): a colour goal's blue, from 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the setting is not one listed; or the style or direction is not one listed; or the ticks or delay are not whole numbers from 0 to 16,777,216, or the repeats not a whole number from -1 to 1,000,000; or a goal part is not a number, or a `clock_time` goal is not from 0 to 48; or the setting is an effect's switch; or the tick already asked for 512 tween changes.

Added in script API 50.

## `game.tween_lighting_stop(setting, [pause])`

Pauses or cancels the tween of one of the world's lighting settings. Either way the setting stays where the tween left it; a cancelled tween raises no event. Nothing happens when no tween of it is running.

Takes:

- `setting` (text): `clock_time`, `fog_start`, `fog_end`, `fog_density`, `fog_colour`, `rain`, `snow`, `ground_wetness`, `cloud_cover`, `cloud_density`, `cloud_colour`, or a screen effect's: `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius` or `near_intensity`; from API 211 `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`
- `pause` (boolean, optional): true to pause, so the same tween played again carries on; cancels when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the setting is not one listed; or the tick already asked for 512 tween changes.

Added in script API 50.

## `game.clear_lighting(setting)`

Gives one of the world's lighting settings back to the world: stops its tween and forgets what scripts set, so from this call on it reads, and is drawn, as the world's own: as the world writes it, and as its day clip keys it at the hour. It changes at once, so a script that wants a fog to thin back into the day tweens it there and gives it back when the tween ends. `clock_time` given back runs on the world's own clock. Nothing changes for a setting no script set.

Takes:

- `setting` (text): `clock_time`, `fog_start`, `fog_end`, `fog_density`, `fog_colour`, `rain`, `snow`, `ground_wetness`, `cloud_cover`, `cloud_density`, `cloud_colour`, or a screen effect's: `exposure_compensation`, `bloom_enabled`, `bloom_intensity`, `bloom_size`, `bloom_threshold`, `colour_correction_enabled`, `colour_brightness`, `colour_contrast`, `colour_saturation`, `colour_tint`, `depth_of_field_enabled`, `far_intensity`, `focus_distance`, `in_focus_radius` or `near_intensity`; from API 211 `film_grain`, `vignette`, `chromatic_aberration`, `lens_flare`, `motion_blur`, `tone_mapping`, `white_balance`, `lift`, `gamma`, `gain`, `lut_intensity`, `ambient_occlusion`, `ambient_occlusion_intensity`, `ambient_occlusion_radius` or `antialias`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the setting is not one listed; or the tick already asked for 512 tween changes.

Added in script API 68.

## `game.play_animation(object, name)`

Plays one of an object's named sprite animations, from the object's `sprite_animations` setting, from its first frame. The animation already playing carries on rather than starting again. A name the object doesn't have leaves its animation as it is and is noted in the game's log.

Takes:

- `object` (object): the object
- `name` (text): the animation's name: 1 to 32 letters, digits, spaces or `_ - .`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 letters, digits, spaces or `_ - .`; or the tick already played 256 animations.

Added in script API 5.

## `game.animate(object, name, op, [x], [y])`

Changes one of an object's animation tracks. A sprite supports play (1) and stop (2), and ignores fade and weight. For a 3D clip, 1 plays it (`x` is the fade in seconds, `y` is the weight from 0 to 1, default 1). Op 2 stops it (`x` is the fade out). Op 3 sets speed (`x`, 1 as made, 0 paused, below 0 backwards). Op 4 sets weight (`x`, fading over `y` seconds). Op 5 sets looping (`x` is 1 or 0). Op 6 moves to a time (`x` seconds). Op 7 sets priority (`x`, 0 to 6). At the same priority, a 3D track blends with the object's starting `animation`. Use a higher priority to play over it. The engine keeps what plays, so it goes on after the call. An object's `AnimationTrack` (`obj:LoadAnimation`) calls this.

Takes:

- `object` (object): the object
- `name` (text): the clip's name: 1 to 32 printable characters
- `op` (integer): what to do, 1 to 7 for 3D, 1 or 2 for sprites
- `x` (number, optional): the first number the op takes
- `y` (number, optional): the second number the op takes

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters, or the object has no animation of that name; or the op is not 1 to 7, or a number is out of range: seconds 0 to 3,600, weights 0 to 1, speeds -1,000 to 1,000; or the tick already changed 256 animations.

Added in script API 8.

This form since script API 174.

## `game.animate_additive(object, name, on)`

Sets whether one of an object's animation tracks adds to what its other clips pose rather than taking its share of them: its difference from its own first frame, scaled by its weight, is laid over the rest after every clip that takes its share, so a breath, a lean, a recoil or a flinch plays over a walk without stopping it. Tracks start without it, and a track keeps it while it plays. An object's `AnimationTrack.Additive` calls this.

Takes:

- `object` (object): the object
- `name` (text): the clip's name: 1 to 32 printable characters
- `on` (boolean): true to add to the other clips, false to take its share

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters; or `on` is not true or false; or the tick already changed 256 animations.

Added in script API 193.

## `game.track(object, name)`

What an object's animation track is doing now, as of the start of this batch of scripts, or nil when it plays none of that name: whether it plays, whether it loops, its time in seconds, its clip's length (0 when unknown), its speed, its weight now, the weight it fades to, and whether the engine has it yet. It includes what scripts of this batch have already asked of it, so a track read after `animate` plays says it plays.

Takes:

- `object` (object): the object
- `name` (text): the clip's name

Returns `playing` (boolean or nil): false once it has been stopped; `looped` (boolean or nil): whether it starts again at its end; `time` (number or nil): seconds into the clip; `length` (number or nil): the clip's length, seconds; `speed` (number or nil): 1 as made, 0 paused, below 0 backwards; `weight` (number or nil): how strongly it shows now; `target` (number or nil): the weight it fades to; `engine` (boolean or nil): whether the engine has the track, rather than only a script of this batch having asked for it.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 32 printable characters.

Added in script API 8.

## `game.tracks(object)`

The names of the animation tracks an object plays, oldest first, up to 8, as of the start of this batch of scripts.

Takes:

- `object` (object): the object

Returns `names` (any): a list of names.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 8.

## `game.bone_count(object)`

How many bones the skeleton of an object's 3D model has: 0 for a model with none, or an object with no model. A model's bones are listed each after the bone that holds it, from place 0.

Takes:

- `object` (object): the object

Returns `count` (integer): 0 to 1,024.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 11.

## `game.bone(object, bone)`

One bone of an object's model, by its place in the list or its name, or nil when the model has no such bone: its place, the place of the bone that holds it (nil for none), its name, and the offset scripts have laid over it, as a move and a turn in the bone's own space. It is as of the start of this batch of scripts, with what this call has set since. A `Bone`'s `Transform` reads it.

Takes:

- `object` (object): the object
- `bone` (any): the bone's place, 0 to 1,023, or its name: 1 to 32 printable characters. One of the standard names finds that bone in any skeleton, whatever its model calls it: `hips`, `spine`, `chest`, `upperChest`, `neck`, `head`, and `leftShoulder`, `leftUpperArm`, `leftLowerArm`, `leftHand`, `leftUpperLeg`, `leftLowerLeg`, `leftFoot`, `leftToes` with their `right` ones

Returns `place` (integer or nil): its place in the list; `parent` (integer or nil): the place of the bone that holds it; `name` (text or nil): its name in the model; `x` (number or nil): the move across, metres; `y` (number or nil): the move up, metres; `z` (number or nil): the move towards the viewer, metres; `qx` (number or nil): the turn, as a unit quaternion; `qy` (number or nil): the turn's second part; `qz` (number or nil): the turn's third part; `qw` (number or nil): the turn's fourth part.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the place is not a whole number from 0 to 1,023, or the name is not 1 to 32 printable characters.

Added in script API 11.

## `game.set_bone(object, place, x, y, z, qx, qy, qz, qw)`

Lays an offset over one bone of an object's model, as Roblox's `Bone.Transform`: a move and a turn in the bone's own space, on top of the pose its animations give it, so a script can turn a head or bend an arm with or without a clip playing. The engine keeps it until it is set again, saves it with the game and brings it back with a rollback; no move and no turn takes it off. In `on_show` it is laid over the pose after the animations for that frame only and kept by nothing, and past 1,024 bones a frame the rest keep the animation's turn for that frame.

Takes:

- `object` (object): the object
- `place` (integer): the bone's place in the list
- `x` (number): the move across, metres
- `y` (number): the move up, metres
- `z` (number): the move towards the viewer, metres
- `qx` (number): the turn, as a quaternion
- `qy` (number): the turn's second part
- `qz` (number): the turn's third part
- `qw` (number): the turn's fourth part

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object's model has no bone at that place; or a move is more than 10,000 metres, or the turn is all zeros; or the tick already set 1,024 bones, outside `on_show`.

Added in script API 11.

## `game.ik(object, slot, [which])`

One of the rig controls scripts keep on an object, Roblox's `IKControl`, by its slot, 0 to 7, or nil when it has none there: its type, the bones of its chain, its weight, smooth time, switch and priority, then where its target is, or with `which` "pole" its pole: the object it follows (nil for a place in the world or on a bone), the place, a move and a turn, in that object's own space, the world's or the bone's, and the bone of the object's own model it follows (nil unless it is on one); all nine nil when it has none. It is as of the start of this batch of scripts, with what this call has set since. An `IKControl`'s properties read it.

Takes:

- `object` (object): the object
- `slot` (integer): the control's slot, 0 to 7
- `which` (text, optional): "target" (when left out) or "pole": the goal to give

Returns `type` (text or nil): "Transform", "Position", "Rotation" or "LookAt": `Type`; `chain_root` (text or nil): the chain's top bone: `ChainRoot`; `end_effector` (text or nil): the bone brought to the goal: `EndEffector`; `weight` (number or nil): how far it reaches, 0 to 1: `Weight`; `smooth_time` (number or nil): seconds it eases over: `SmoothTime`; `enabled` (boolean or nil): whether it reaches: `Enabled`; `priority` (integer or nil): its order among the object's controls: `Priority`; `on` (object or nil): the object the goal follows; nil for a place in the world or on a bone; `x` (number or nil): the goal's move across, metres; `y` (number or nil): the goal's move up, metres; `z` (number or nil): the goal's move towards the viewer, metres; `qx` (number or nil): the goal's turn, as a unit quaternion; `qy` (number or nil): the turn's second part; `qz` (number or nil): the turn's third part; `qw` (number or nil): the turn's fourth part; `bone` (text or nil): the bone of the object's own model the goal follows, by its name; nil unless it is on one.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 0 to 7; or `which` is not "target" or "pole".

Added in script API 57.

## `game.set_ik(object, slot, [type], [chain_root], [end_effector], [weight], [smooth_time], [enabled], [priority])`

Sets one of the rig controls scripts keep on an object, as Roblox's `IKControl`: a chain of its model's bones, from `chain_root` down to `end_effector`, which reaches for its target as the frame is drawn, easing in over `smooth_time` as its weight changes or it is switched on and off. Only the weight eases: a target that moves, or is aimed somewhere else, is reached at once. With no type (nil) it takes the control away. The engine keeps it from the end of the batch, keeping its target and pole, saves it with the game and brings it back with a rollback; the pose it gives is only drawn. The engine checks the bones: a bone the model hasn't, or a root that doesn't hold the end, is the script's fault.

Takes:

- `object` (object): the object
- `slot` (integer): the control's slot, 0 to 7
- `type` (text, optional): "Transform", "Position", "Rotation" or "LookAt"; nil takes the control away
- `chain_root` (text, optional): the chain's top bone, by its name in the model
- `end_effector` (text, optional): the bone brought to the target, by its name
- `weight` (number, optional): how far it reaches, from 0 to 1
- `smooth_time` (number, optional): seconds it eases over, from 0 to 10
- `enabled` (boolean, optional): whether it reaches; false when left out
- `priority` (integer, optional): its order among the object's controls, higher later, a whole number within 1,000,000

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 0 to 7; or the type is not "Transform", "Position", "Rotation" or "LookAt"; or a bone's name is not 1 to 32 printable characters; or the weight is not from 0 to 1, the smooth time not from 0 to 10 or the priority not a whole number within 1,000,000; or the tick already changed rig controls 512 times.

Added in script API 57.

## `game.set_ik_goal(object, slot, which, [target], [x], [y], [z], [qx], [qy], [qz], [qw])`

Aims one of an object's rig controls: its target, or with `which` "pole" the pole its chain's first bend points towards, as Roblox's `IKControl.Target` and `Pole`. With an object, the goal follows it as it moves, the numbers a place in its own space (its middle when left out); with nil and numbers, it is a place in the world; with neither, the control has none. The turn may be left out for none. The engine keeps it from the end of the batch as game state; the control must be set by then.

Takes:

- `object` (object): the object
- `slot` (integer): the control's slot, 0 to 7
- `which` (text): "target" or "pole"
- `target` (object, optional): the object the goal follows; nil for a place in the world
- `x` (number, optional): the move across, metres, within 10,000; x, y and z go together
- `y` (number, optional): the move up, metres
- `z` (number, optional): the move towards the viewer, metres
- `qx` (number, optional): the turn, as a quaternion; the four go together
- `qy` (number, optional): the turn's second part
- `qz` (number, optional): the turn's third part
- `qw` (number, optional): the turn's fourth part

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 0 to 7; or `which` is not "target" or "pole"; or a move is more than 10,000 metres, or the turn is all zeros; or the tick already changed rig controls 512 times.

Added in script API 57.

## `game.set_ik_bone_goal(object, slot, which, bone, [x], [y], [z], [qx], [qy], [qz], [qw])`

Aims one of an object's rig controls, its target or with `which` "pole" its pole, at a bone of the object's own model, which it follows as the model is drawn, as Roblox's `IKControl.Target` set to a bone of the same character: the off hand kept on a rifle's fore-grip while the other hand aims it. The numbers are a place in the bone's own space, unscaled metres (its joint when left out); the turn may be left out for none. The engine keeps it from the end of the batch as game state; the control must be set by then, and a bone the model hasn't is the script's fault.

Takes:

- `object` (object): the object
- `slot` (integer): the control's slot, 0 to 7
- `which` (text): "target" or "pole"
- `bone` (text): the bone of the object's own model the goal follows, by its name
- `x` (number, optional): the move across, metres in the bone's space, within 10,000; x, y and z go together
- `y` (number, optional): the move up, metres
- `z` (number, optional): the move towards the viewer, metres
- `qx` (number, optional): the turn, as a quaternion; the four go together
- `qy` (number, optional): the turn's second part
- `qz` (number, optional): the turn's third part
- `qw` (number, optional): the turn's fourth part

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the slot is not a whole number from 0 to 7; or `which` is not "target" or "pole"; or the bone's name is not 1 to 32 printable characters; or a move is more than 10,000 metres, or the turn is all zeros; or the tick already changed rig controls 512 times.

Added in script API 57.
