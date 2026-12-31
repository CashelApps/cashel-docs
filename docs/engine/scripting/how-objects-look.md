---
title: "How objects look"
description: "These calls change how an object looks while the game plays: its colour, transparency, size, glow, light, highlight and particles."
part: "scripting"
slug: "scripting/how-objects-look"
order: 12
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# How objects look

These calls change how an object looks while the game plays: its colour, transparency, size, glow, light, highlight and particles. They also set a shader's values and dress a character from a description. Use them for hit flashes, power-ups, day and night touches and anything players should see change.

## `game.colour(object)`

An object's colour, or the tint on its picture, as red, green and blue from 0 to 1, and how see-through it is, from 0 (solid) to 1 (invisible). A model given no material shows its own colours.

Takes:

- `object` (object): the object

Returns `red` (number): from 0 to 1; `green` (number): from 0 to 1; `blue` (number): from 0 to 1; `transparency` (number): from 0 (solid) to 1.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 7.

## `game.set_colour(object, red, green, blue, [transparency])`

Colours an object for the rest of play: it is saved with the game and comes back with a rollback. Each part is kept within 0 and 1 and as a 32-bit number, as Roblox keeps it, so a fade a little each tick moves; it is drawn with 256 steps a part. From API 200, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, as the colour it enters play with.

Takes:

- `object` (object): the object
- `red` (number): from 0 to 1
- `green` (number): from 0 to 1
- `blue` (number): from 0 to 1
- `transparency` (number, optional): from 0 (solid) to 1; stays as it is when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a part is not a number; or the tick already set 4,096 things on copies, the most it can.

Added in script API 7.

This form since script API 23.

## `game.size(object)`

A flat object's width and height (the third is 1), or a 3D object's scale along each axis, where 1 is its model as made or a built-in shape one metre across.

Takes:

- `object` (object): the object

Returns `x` (number): the width, or the scale across; `y` (number): the height, or the scale up; `z` (number): 1, or the scale towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 7.

## `game.set_size(object, x, y, [z])`

Sizes an object for the rest of play; what it touches changes with it. It is saved with the game and comes back with a rollback. A flat object takes a width and height, and a 3D object a scale along each axis. From API 185, in Luau, a copy this call made with `spawn` or `spawn_xyz` takes it too, as the size it enters play with.

Takes:

- `object` (object): the object
- `x` (number): the width, or the scale across
- `y` (number): the height, or the scale up
- `z` (number, optional): the scale towards the viewer; a flat object has none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a part is not a number from 0.001 to 1,000,000; or the tick already set 4,096 things on copies, the most it can.

Added in script API 7.

## `game.light(object)`

A light's colour, as red, green and blue from 0 to 1, and its brightness, where 1 is the light as the game built it; nothing for an object that is not a light. From API 200, in Luau, a copy this call made with `spawn` or `spawn_xyz` answers the light its kind is built with, or nothing when it is not a light, so a script can tell a copy of a light from any other before it enters play; what the call gives it shows once it is in play.

Takes:

- `object` (object): the object

Returns `red` (number or nil): from 0 to 1; `green` (number or nil): from 0 to 1; `blue` (number or nil): from 0 to 1; `brightness` (number or nil): 1 as built, 2 twice as bright.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 7.

## `game.set_light(object, red, green, blue, [brightness])`

Colours a light and sets its brightness for the rest of play: 1 is the light as the game built it, 2 twice as bright, 0 dark. It is saved with the game and comes back with a rollback. From API 200, in Luau, a copy of a light this call made with `spawn` or `spawn_xyz` takes it too, as the colour and brightness it enters play with.

Takes:

- `object` (object): the light
- `red` (number): from 0 to 1
- `green` (number): from 0 to 1
- `blue` (number): from 0 to 1
- `brightness` (number, optional): from 0 to 1,000; stays as it is when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is not a light; or a part is not a number, or the brightness is not from 0 to 1,000; or the tick already set 4,096 things on copies, the most it can.

Added in script API 7.

## `game.highlight(object)`

An object's highlight, as Roblox's `Highlight` has it: whether it shows, the colour laid over the object and the line round it, as red, green and blue from 0 to 1, how see-through each is, and whether things in front of the object hide it. Nothing for an object with no highlight. A `Highlight` reads it.

Takes:

- `object` (object): the object

Returns `on` (boolean or nil): whether it shows: `Enabled`; `fill_red` (number or nil): the fill's red, from 0 to 1; `fill_green` (number or nil): the fill's green, from 0 to 1; `fill_blue` (number or nil): the fill's blue, from 0 to 1; `fill_transparency` (number or nil): from 0 (solid) to 1 (unseen); `outline_red` (number or nil): the outline's red, from 0 to 1; `outline_green` (number or nil): the outline's green, from 0 to 1; `outline_blue` (number or nil): the outline's blue, from 0 to 1; `outline_transparency` (number or nil): from 0 (solid) to 1 (unseen); `occluded` (boolean or nil): true when things in front hide it (`DepthMode` Occluded), false when it shows through them (AlwaysOnTop).

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 24.

## `game.set_highlight(object, on, fill_red, fill_green, fill_blue, fill_transparency, outline_red, outline_green, outline_blue, outline_transparency, occluded)`

Sets an object's highlight for the rest of play, giving it one when it has none: it is saved with the game and comes back with a rollback. Colours and transparencies are kept within 0 and 1. A game keeps at most 1,024 highlights and the engine draws 255 of those that show at once; turning one off keeps it. A `Highlight` sets it.

Takes:

- `object` (object): the object
- `on` (boolean): whether it shows: `Enabled`
- `fill_red` (number): the fill's red, from 0 to 1
- `fill_green` (number): the fill's green, from 0 to 1
- `fill_blue` (number): the fill's blue, from 0 to 1
- `fill_transparency` (number): from 0 (solid) to 1 (unseen)
- `outline_red` (number): the outline's red, from 0 to 1
- `outline_green` (number): the outline's green, from 0 to 1
- `outline_blue` (number): the outline's blue, from 0 to 1
- `outline_transparency` (number): from 0 (solid) to 1 (unseen)
- `occluded` (boolean): true when things in front hide it, false when it shows through them

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or `on` or `occluded` is not true or false, or a part is not a number; or 1,024 objects already have a highlight.

Added in script API 24.

## `game.fidelity(object)`

How much detail a 3D object's dense model is drawn at, as Roblox's `RenderFidelity`: "automatic", the default, draws it simpler when it is small or far away on screen, at this device's own level; "precise" keeps every triangle, for a close-up; "performance" draws it coarser, for speed. A flat object's is "automatic". A part's `RenderFidelity` reads it.

Takes:

- `object` (object): the object

Returns `choice` (text): "automatic", "precise" or "performance".

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 37.

## `game.set_fidelity(object, choice)`

Sets how much detail a 3D object's dense model is drawn at for the rest of play, such as "precise" for a close-up and "automatic" after: it is saved with the game and comes back with a rollback. It changes only drawing, never the game. A model with simpler versions of its own follows the same choice ("precise" draws it whole, "performance" switches to them sooner), and one with none draws as made. A part's `RenderFidelity` sets it.

Takes:

- `object` (object): the 3D object
- `choice` (text): "automatic", "precise" or "performance"

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is flat; or the choice is not "automatic", "precise" or "performance".

Added in script API 37.

## `game.set_springs(object, on)`

Turns a 3D object's springy bones on or off while the game plays: its hair, tails, ears and antennae swing as they move, or hold their animation's pose. Given the world object, it turns every object's on or off, for every player, such as for a cut scene. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player. One player's own "hair physics" choice is the `graphics.springs` setting a game's settings screen offers, which changes only that player's screen.

Takes:

- `object` (object): the 3D object, or the world object
- `on` (boolean): whether its springy bones swing

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or on is not true or false; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 100.

## `game.set_spring_scale(object, setting, [scale])`

Scales one setting of every springy bone a 3D object has while the game plays: `stiffness` (how fast they spring back), `drag` (how soon they settle), `gravity` (how much they hang) or `wind` (how much the wind blows them), 1 as the model was made, held within 0 and 10; nil gives it back to the game document's `spring_stiffness`, `spring_drag`, `spring_gravity` or `spring_wind`. Make wet hair heavier with gravity 2, or a cut scene's still with wind 0. Given the world object, it scales every object's, and an object's own multiplies it. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `object` (object): the 3D object, or the world object
- `setting` (text): `stiffness`, `drag`, `gravity` or `wind`
- `scale` (number, optional): from 0 to 10, 1 as made; nil gives it back

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the setting is not one of the four; or the scale is not a finite number or nil; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 100.

## `game.set_glow(object, [strength], [red], [green], [blue])`

Makes a 3D object glow by a number while the game plays: a magic orb, a warning lamp, a lit sign or a rune that pulses, in a colour at a strength from 0 to 100, 1 as bright as a `Neon` part, which reads as lit in sunshine; 0 shows none. The glow is its own light, added to how it is lit in every art style, so it shows in the dark, blooms where the look has bloom and keeps to the palette in pixel art, and the object's material is unchanged. Without a colour it keeps the one it glows in, else the game document's `glow_colour`, else its own colour; nil gives it back to the game document's `glow_strength`. Each change is sent to every player, so pulse or fade it in steps a few ticks apart, not every tick. It shows on the object and what it holds but lights nothing round it: give it a light for that. Hot metal that cools by itself is the `hot` behaviour's. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player. From API 200, in Luau, a 3D copy this call made with `spawn` or `spawn_xyz` takes it too, and enters play glowing.

Takes:

- `object` (object): the 3D object
- `strength` (number, optional): from 0 to 100, 1 as bright as a `Neon` part; nil gives it back
- `red` (number, optional): its colour's red, 0 to 1
- `green` (number, optional): its colour's green, 0 to 1
- `blue` (number, optional): its colour's blue, 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the strength is not a finite number or nil; or a colour part is not a finite number; or a colour is given with no strength; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 137.

## `game.set_tint(object, [red], [green], [blue])`

Paints a 3D object in a colour while the game plays: a respray, a team's colour, a house in another shade, or a thing that reddens as it heats. The colour is laid over the object's own materials, so its grain, wear and shine still show through, and white shows them as they are made. It covers what the object holds too, unless a held thing has a tint of its own. It is the game document's `material_tint` changed in play, and with no colour the object goes back to that. The paint shows far off, in reflections, in the light the object bounces and in the rubble it breaks into. Each change is sent to every player, so fade one in steps a few ticks apart, not every tick. It takes effect as the tick ends, changes only what is drawn, never the game, and is saved with the game, comes back with a rollback and reaches every player. In Luau, a 3D copy this call made with `spawn` or `spawn_xyz` takes it too, and enters play painted. A plain shape is tinted as well, over the colour `set_colour` gives it, but a model `set_colour` coloured shows that colour and not the paint. Bare metal and glass keep their own colour. A flat object takes its colour from `set_colour`.

Takes:

- `object` (object): the 3D object
- `red` (number, optional): the paint's red, 0 to 1; nil gives the object back its own tint
- `green` (number, optional): the paint's green, 0 to 1
- `blue` (number, optional): the paint's blue, 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or a colour part is missing or not a finite number; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 228.

## `game.tint(object)`

The colour a 3D object is painted in as the tick began, as red, green and blue from 0 to 1: the one `set_tint` gave it, else its `material_tint` in the game document, else the nearest thing holding it that has either. White, 1, 1, 1, is an object drawn in its materials' own colours. What this tick's `set_tint` gives shows from the next tick.

Takes:

- `object` (object): the object

Returns `red` (number): from 0 to 1; `green` (number): from 0 to 1; `blue` (number): from 0 to 1.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 228.

## `game.set_material_colour(object, material, [red], [green], [blue])`

Draws one material of a 3D object's model in a colour of the object's own while the game plays: the coat of one fox, a team's colour on a jersey, a car's paint but not its glass. The material is named as the model's file names it, as the object's `material_colours` setting does, and every part the model draws with it changes, its picture and its shading kept, as if the file had been made in that colour. Only this object changes, and a crowd in many colours costs no more to draw than one in the file's. It lies over the object's `material_colours`, and no colour gives the material back to that. A colour set on something that holds others reaches the models they show too, but not copies made of it. An object holds at most 8 colours at once, and a ninth material is a fault until one is given back. A name no model of the game has is a fault too, unless a model was imported before the game kept its materials' names, when no name is checked. In Luau a 3D copy this call made with `spawn` or `spawn_xyz` takes colours too, and enters play in them. It takes effect as the tick ends, changes only what is drawn, never the game, so nothing reads it back, and is saved with the game, comes back with a rollback and reaches every player. `set_colour` tints a whole object.

Takes:

- `object` (object): the 3D object
- `material` (text): the material's name, as the model's file gives it
- `red` (number, optional): red, 0 to 1; nil gives it back
- `green` (number, optional): green, 0 to 1
- `blue` (number, optional): blue, 0 to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not 1 to 64 characters of text, or no model of the game has a material of that name, where every model's names are kept; or a colour part is not a finite number; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 224.

## `game.set_shader_parameter(object, name, [x], [y], [z], [w])`

Sets a uniform of the shader a 3D object draws with while the game plays, as Godot's `set_shader_parameter` does: how far a dissolve has got, how bright a hit flash is, how hot a burning zombie glows. The uniform is named as the shader declares it (`uniform float progress;` is `progress`) and takes one to four numbers, a `vec4`'s four; none gives it back to its material's own `uniforms`. Only this object changes. Objects given the same numbers cost less to draw than objects each given their own, so give a group the same numbers when they should look the same. An object holds at most 4 uniforms of its own at once, each 1 to 4 numbers, and a fifth uniform is a fault until one is given back. From API 200, in Luau, a 3D copy this call made with `spawn` or `spawn_xyz` takes numbers too, and enters play drawn with them. A set or a give-back stops that uniform's tween; a tween (`shader_parameter/<name>`) is sent once, while a set every tick is sent every tick. It takes effect as the tick ends, changes only what is drawn, never the game, so nothing reads it back, and is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `object` (object): the 3D object
- `name` (text): the uniform's name, as the shader declares it
- `x` (number, optional): its first number; nil gives it back
- `y` (number, optional): its second number, for a vec2 or more
- `z` (number, optional): its third number, for a vec3 or vec4
- `w` (number, optional): its fourth number, for a vec4

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the name is not text, or no shader of the game declares a uniform of that name; or the value is not 1 to 4 finite numbers in a row, or one is too big for a graphics card's 32-bit numbers; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 148.

## `game.set_screen_shader_parameter(name, [x], [y], [z], [w])`

Sets a uniform of the screen effects' shaders while the game plays, as `set_shader_parameter` does an object's: every screen effect of the view that declares the name takes it, such as how red the screen's edges are as health runs low. None gives it back to the effect's own. The screen holds at most 16 uniforms at once, each 1 to 4 numbers, and a seventeenth uniform is a fault until one is given back. A set or a give-back stops that uniform's tween (`tween_lighting` of `shader_parameter/<name>`). It takes effect as the tick ends, changes only what is drawn, and is saved with the game, comes back with a rollback and reaches every player.

Takes:

- `name` (text): the uniform's name, as the shader declares it
- `x` (number, optional): its first number; nil gives it back
- `y` (number, optional): its second number, for a vec2 or more
- `z` (number, optional): its third number, for a vec3 or vec4
- `w` (number, optional): its fourth number, for a vec4

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text, or no shader of the game declares a uniform of that name; or the value is not 1 to 4 finite numbers in a row, or one is too big for a graphics card's 32-bit numbers; or this tick already made as many changes as it may.

Added in script API 148.

## `game.set_look_area(object, setting, [x], [y], [z])`

Changes a setting of a look area while the game plays: a look area is a 3D object that gives the view inside it a look of its own, such as a cave's fog and dim, cool picture. The setting is named as the game document names it: `fog_density`, `fog_colour`, `exposure`, `saturation`, `vignette` and the rest a look area takes, and its own `look_area_weight`, `look_area_priority` and `blend_distance`. It takes one number (1 or 0 for yes or no), or three for a colour, `lift`, `gamma` and `gain`: a colour's red, green and blue go from 0 to 1. None gives it back to the game document's. The usual use brings a whole look in and out: give the area its settings in the game document with `look_area_weight` 0, then tween its weight to 1, such as smoke filling a room. An object holds at most 4 numbers or colours of its own set by scripts at once, its shader's uniforms counted with them, and a fifth is a fault until one is given back. A set or a give-back stops that setting's tween; a tween (`look_area/<setting>`) is sent once, while a set every tick is sent every tick. It takes effect as the tick ends, and changes only what is drawn, never the game, so nothing reads it back, and which players are inside is each view's own. It is saved with the game, comes back with a rollback and reaches every player. A value past what the setting takes is held to the nearest it does. An object that is no look area is a fault: give it `look_area` in the game document, `"everywhere"` for one with no edge. In Luau, a 3D copy this call made with `spawn` or `spawn_xyz` takes it too, as it enters play.

Takes:

- `object` (object): the 3D object that is a look area
- `setting` (text): the setting's name, such as `fog_density` or `look_area_weight`
- `x` (number, optional): its number, or a colour's red; nil gives it back
- `y` (number, optional): a colour's green
- `z` (number, optional): a colour's blue

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the setting is not text, or no look area has a setting of that name; or the value is not the setting's one number, or a colour's three, all finite; or the object is flat or leaving play; or this tick already made as many changes as it may.

Added in script API 229.

## `game.apply_description(object, [description])`

Puts a character description on a 3D object while the game plays, as Roblox's `Humanoid:ApplyDescription` does: its base model, body sizes, shape sliders, the parts in each slot, the colour of each named region and its picture layers, which every player's device draws in place of the object's own. A player's creator screen puts their choices on their character, a shop puts a coat on, and a weapon bench puts a scope on a rifle: anything 3D wears one. Give a table in Luau or its JSON text in every language, written as a `characters/<id>.character.json` file is, at most 16,000 bytes; or the id of one of the game's own characters; or nil to give the object back the look the game document gave it. A description from a script is checked against what the game allows before the call returns (the world's `character_sizes`, `character_slots`, `character_slot_parts` and `character_layers`, and that each model and picture is one of the game's), so a refusal says which choice it refuses and why; one of the game's own characters named by its id is held to the same limits, since a script may be passing on what a player sent. It takes effect as the tick ends: the object is drawn wearing it, and its collider and the areas weapons hit grow with its sizes, the same on every machine. It is saved with the game, comes back with a rollback and reaches every player. Objects wearing the same description cost less than each wearing its own, so a crowd made from a few dozen descriptions stays cheap; a game holds at most 2,048 different descriptions in play at once.

Takes:

- `object` (object): the 3D object
- `description` (json, optional): the description (JSON text in compiled languages), the id of one of the game's characters, or nil to give back the game document's

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object is flat or leaving play; or the description is not a table, JSON text, an id or nil, or is longer than 16,000 bytes; or the text is not a description: it is not JSON, has a field a description doesn't, or a value out of range; or the game has no character with that id; or the game doesn't allow a size, slot, part or number of layers it asks for; or a base or part is not one of the game's models, or a layer is not one of its pictures; or the game already holds as many different descriptions as it may; or this tick already made as many changes as it may.

Added in script API 144.

## `game.applied_description(object)`

The character description a 3D object wears, as Roblox's `Humanoid:GetAppliedDescription` gives it: the one `game.apply_description` put on it, or the one its `character` setting names, as the batch began. A new table each call in Luau, which the script may change and put back on, with `scales`, `shapes`, `parts`, `colours` and `layers` always tables; its JSON text in every other language, with each field left out that says nothing. Nil for an object that wears none. Read it, change one slot and apply it again to put a hat on without touching the rest.

Takes:

- `object` (object): the 3D object

Returns `description` (json or nil): the description (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 144.

## `game.character_description(id)`

One of the game's own character descriptions by id, the `characters/<id>.character.json` file the Studio keeps: a new table each call in Luau, as `game.applied_description` gives one, or its JSON text in every other language. Nil when the game has no character with that id. Start a creator screen from the game's `default` character, or dress a townsperson as `baker` with a different coat.

Takes:

- `id` (text): the character's id, such as `baker`: lower-case letters, digits, `-`, `_` and `.`, at most 64

Returns `description` (json or nil): the description (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the id is not text.

Added in script API 144.

## `game.emitter(object)`

An object's particle emitter, as Roblox's `ParticleEmitter` has it: whether it emits and how many particles it starts a second. Nothing for an object with no `particle_emitter` recipe, or for one past the first 4,096 emitters by uid, the most a script reaches. A `ParticleEmitter`'s `Enabled` and `Rate` read it.

Takes:

- `object` (object): the object

Returns `on` (boolean or nil): whether it emits: `Enabled`; `rate` (number or nil): particles a second while it emits: `Rate`.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 50.

## `game.set_emitter(object, on, rate)`

Turns an object's particle emitter on or off and sets how many particles it starts a second, for the rest of play: it is saved with the game, comes back with a rollback and is the same on every player's machine. The rate is kept within 0 and 10,000. The rest of its look is its `particle_emitter` recipe. A `ParticleEmitter`'s `Enabled` and `Rate` set it.

Takes:

- `object` (object): the object
- `on` (boolean): whether it emits: `Enabled`
- `rate` (number): particles a second while it emits, from 0 to 10,000: `Rate`

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the object has no `particle_emitter` recipe, or its emitter is past the first 4,096 by uid; or `on` is not true or false, or the rate is not a number.

Added in script API 50.

## `game.emit_particles(object, count)`

Starts a burst of particles from an object's emitter at the end of the tick, as Roblox's `ParticleEmitter:Emit(count)`, whether or not it emits on its own. How many a burst starts, and on which tick, is game state, the same on every machine and in a replay; where each particle flies is only drawn. A tick starts at most 64 bursts across every emitter: past them it starts none and returns false. A count of 0 starts none and returns true.

Takes:

- `object` (object): the object
- `count` (integer): how many particles, a whole number from 0 to 10,000

Returns `started` (boolean): false when the tick had already started 64 bursts.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and particle bursts start only in play; or the object does not exist (see `exists`); or the object has no `particle_emitter` recipe, or its emitter is past the first 4,096 by uid; or the count is not a whole number from 0 to 10,000.

Added in script API 50.

## `game.material_setting(material, key)`

What one setting of one of the game's materials is now: as a script changed it with `set_material_setting`, else the material's own value, else the setting's default. It reads as `setting` reads an object's: a number, yes or no and text as themselves, a vector as a list, and a colour as `#rrggbbaa` text. Nil when nothing gives it a value.

Takes:

- `material` (text): the material's id or its name
- `key` (text): the setting's key, such as `emissive_intensity`

Returns `value` (json or nil): the setting's value (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the material or the key isn't text, or isn't 1 to 128 bytes of it; or the game has no material by that id or name, or two by that name; or a material has no such setting.

Added in script API 230.

## `game.set_material_setting(material, key, [value])`

Changes one setting of one of the game's materials while the game plays, for everything that wears it: every window in the city lights up at dusk, the whole team turns blue, the streets get wet. It takes the material's numbers and colours, such as `colour`, `roughness`, `metalness`, `emissive`, `emissive_intensity`, `offset`, `repeat` and `puddles`, given as `set_setting` takes them; its pictures, its type and its shader are fixed while the game plays, so for those give the objects another material, in Luau with `Part.MaterialVariant`. Nil gives the setting back to the material's own value. It changes on every object at once as the tick ends, and `material_setting` reads it back as set at once. It is game state: every player's copy, a save, a replay and a rollback carry it, and a restart undoes it. Each change counts as one of the 512 of `set_setting`, however many objects wear the material, so it costs far less than changing them one by one. To change one object alone, use `set_colour` or `set_glow` on it.

Takes:

- `material` (text): the material's id or its name
- `key` (text): the setting's key, such as `emissive_intensity`
- `value` (value, optional): the new value, as the setting holds it; nil gives back the material's own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the material or the key isn't text, or isn't 1 to 128 bytes of it; or the value isn't a finite number, true or false, text of at most 4,096 bytes or nil; or the game has no material by that id or name, or two by that name; or a material has no such setting, or it is fixed while the game plays; or the setting doesn't take the value; or this tick already changed as many as it may.

Added in script API 230.
