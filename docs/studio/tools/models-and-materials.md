---
title: "Models and materials"
description: "These tools make 3D models, materials and flat pictures from code you write, several at once with their sounds too, or a model from a single picture."
part: "tools"
slug: "tools/models-and-materials"
order: 7
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Models and materials

These tools make 3D models, materials and flat pictures from code you write, several at once with their sounds too, or a model from a single picture. A material is the set of pictures that gives a surface its look (its colour, bumps, shine and glow), and a flat picture is a sprite, a sheet of animation frames, a tile set or an icon. They also keep Python helper code that several models share, and bring in the builder's own models and files and things they attached from other games.

## `make_game_model`

*Make a 3D model.*

Makes a 3D model from a picture, away from this device, when you set `maker`: read the `models from pictures` guide first. Otherwise makes a 3D model by running a three.js recipe you write: ordinary three.js (geometries, materials, groups, AnimationClips) in a module whose default export builds the model, with its controls in `params` (guide `model controls`). It runs sealed off on this device with no files, network or clock, so build everything in code (textures too, with `cashel/model`'s Field and texture helpers) and take randomness from the seed. Settling a cloth costs its points times its frames times its quality: start with a sheet of a few thousand points. The file is checked as any model is, against this computer's model limits (the answer's `limits` say them; a game with a bigger model doesn't open on a computer with lower limits, or in a browser), then the engine draws it from four sides, with cutaways and posed frames for clips, and checks it: missing parts, wrong scale, nothing on screen, open edges, unweighted corners and limits, and each skinned joint at its furthest bend, warning of one that pinches (fix it with a corrective shape driven by the bone). Before a vehicle or other hard-surface model, read read_game's `vehicle models` guide, and give its wheels, lights and grille as `close_ups`. Grow anything that branches (a tree, bush, roots, antlers, coral, a crack, lightning, a river) with the grower: read the `plants` guide first. A model with a seat is also looked at from inside (`inside`: the driver's eyes, each front door, the windscreen) and warned of an empty cabin, seats off the floor, controls out of reach and a rider who doesn't fit: read the `vehicle interiors` guide before making a cabin. Before a kit whose parts share long thin surfaces (walls and doorways, a street, an interior, furniture, machinery, a vehicle's seals and trims), read the `trim sheets` guide, make one sheet and lay every part on its strips by name: the findings name a part reaching past its strip and parts whose texels differ in size. A realistic person starts from the people maker, never a face or hands you model: read the `real people` guide first. For anything old, used or broken, read the `wear and cracks` guide. You get the findings, the controls, the recipe's log and a contact sheet, and, for a model that moves or has made controls, motion sheets after it: a row of frames for each clip from start to end, each part whose turn it limits at both ends, a sample of the values of made controls, and, given `sway`, the model in a breeze and a gale, with warnings for a clip where nothing moves, a control that changes nothing, a part that passes into another where its motion ends and planted feet that slide. Look at the motion before saying it works. With reference photos kept for it (keep_reference_pictures with its `asset`), another picture sets each photo beside the model drawn from the same side, with the photo's outline over it, and the answer measures how their outlines, proportions and colours differ: look at both and fix what differs. Without photos, say why in `no_references`. When nothing fails, the model is kept with its recipe so it can be made again, and apply_game_edits adds it with {"edit": "set_asset", "asset": "\<its asset>"}, the Studio putting in its record. Repair the recipe and run it again until it passes. Use it for original assets in the requested style. For parts in plain colours, as a low-poly look may want, `export const surfaces = false` turns the default surfaces off (guide `surfaces`). To change part of a made model, `recipe_edits` edits its kept recipe and makes it again, without sending the whole recipe. Each run has three minutes and a share of this computer's memory; `run_seconds` gives a longer run.

What it changes: runs model, material or picture code in a locked sandbox on this device, or with `maker` sends a picture away from this device for a price, and keeps what it makes beside the game; the game changes only when an edit adds it.

Input:

- `any_style` (true or false): With `maker`: true to make it in a cartoon, pixel or low-poly game when the person asked for that.
- `asset` (text, required): The id the model gets in the game, such as `barrel`. The `set_asset` edit this returns adds it under this id, so making it again under the same id replaces it.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `close_up_hands` (true or false): With `maker`, for a person or zombie: false keeps the hands as the whole picture made them. Left out, each hand held apart from the body gets real fingers, which costs more.
- `close_up_head` (true or false): With `maker`, for a person or zombie: false keeps the head as the whole picture made it. Left out, a detailed person gets a more detailed face, which costs more.
- `close_ups` (list of text): Named nodes or bones to show close up on the check's contact sheet, at most 8, such as ["Head", "hand_R"]; a name the model doesn't have is only a warning, which lists its parts.
- `expected_height` (number): How tall the model should stand, in metres, so a wrong scale is found for certain.
- `expected_parts` (list of text): Part names the model must have, as the recipe names its objects (`object.name`); each one missing is a finding.
- `file` (text): With a Python recipe that exports several files with `bpy.ops.export_scene.gltf`, such as a kit's parts or one model's levels of detail: the one this model keeps, by its file name alone, such as `wheel.glb`. The run's log names every file the recipe exported. Left out, a new recipe keeps the last file it writes, or its most detailed level (`_LOD0`) when the last is another of the same model's levels, and running a kept recipe again (no `recipe`, or `recipe_edits` or `from`) keeps the file it kept before. Make each part its own model from the one recipe: `from` the first, with this naming the part.
- `from` (text): Another model made as code in this game whose kept recipe makes this new one, such as one piece of a car made from the car's recipe: it runs with that model's values and seed, changed by `values`, `seed` and `recipe_edits`, as leaving `recipe` out runs a model's own again, and the model under `from` stays as it is. Not with a whole `recipe`.
- `from_picture` (text): With `maker`: the picture: `sent-1` to `sent-4` from the person's newest message, or a kept picture's `photo-` or `gdd-` id. Leave it out to use the one they sent, or the one kept or cut out for this model; with neither the person is asked.
- `game` (text, required): The game it is for.
- `helpers` (list): Python helpers to import by name. Leave out to reuse the exact files the model last used. Pass [] to remove its helpers.
- `kind` (one of several shapes): With `maker`: what it is: `car`, `person`, `zombie`, `animal`, `prop`, `breakable` or `building`. It decides how it is fitted.
- `length` (number): With `maker`: its longest side across the ground, in metres, when `replaces` doesn't give one. `expected_height` does the same for its height.
- `maker` (text): Make it from one picture away from this device instead of as code: `"trellis2"`. Read the `models from pictures` guide first, which says more of each field. None of the recipe fields go with it.
- `name` (text): The name people see, such as "Worn barrel"; the id if absent.
- `no_references` (text): Why this model needs no reference photos, in a few plain words, such as "a made-up creature", "the person's own drawing" or "no photo found shows it". It can't skip photos the person asked for with /reference.
- `on_screen` (whole number): With `maker`: how many of it are on the screen at once, for the suggested triangles.
- `recipe` (text): The recipe: an ES module that imports `three` (and `three/addons/...` or `cashel/model` as needed), exports `params` with each control's `value`, `min` and `max` (or an on/off `value`, a colour or a choice), and exports a default `build(params)` that returns `{ scene }` (a `THREE.Group` in metres, Y up, standing on y = 0), with `animations` (`THREE.AnimationClip`s) and `cutaway` (part names to hide in a cutaway picture) when it has them. Leave it out to run the recipe `asset` was made from again with new `values` or `seed`.
- `recipe_edits` (list of object): Instead of a whole `recipe`, exact edits to the recipe `asset` was made from, applied in order, which is then made again in its own language with the model's own seed unless `seed` says otherwise, as a whole recipe with those changes would be. Each `old_string` is copied from the recipe as read_game_model shows it and must be found once, unless `replace_all`.
- `replaces` (text): With `maker`: the model asset this one replaces. It takes that model's triangles, size and place; a car's body sits on the game's own wheels and keeps its collider, mass and wheels.
- `run_seconds` (whole number): Without `maker`, this run's time limit in seconds; 180 when left out. Give more only after a run was stopped at its time limit and its recipe has no loop that never ends. The most depends on this computer; a refusal names it. Past 780 seconds only with `background`, as a call waited on ends at 15 minutes.
- `seed` (whole number): The seed all randomness comes from (`random()` and `Math.random`); 0 if absent, or the model's own seed when running its recipe again. With `maker`, the seed the maker is asked to use: if absent, the model's own when it is made again from the same picture, or else one taken from the picture.
- `sway` (one of several shapes): How the object showing this model will sway in the wind, with the same settings that object gets, such as {"wind_sway": 0.04} for an oak, which bends from its lowest point over its own height: the answer's motion sheet then shows it in a 3 m/s breeze and a 12 m/s gale as a game draws it.
- `textures` (whole number): With `maker`: its texture size, 512, 1024 or 2048 pixels, or left out for the best that fits in the game's memory.
- `triangles` (whole number): With `maker`: the most triangles it may have. Required: leave it out to be told what suggested count to put in the plan.
- `turn` (whole number): With `maker`: 90, 180 or 270 to turn it about y, when its pictures show it facing the wrong way.
- `uses` (list): Other models the code brings in, at most 16, such as a rifle a character holds: each a model asset in this game or project, or a model in the person's assets library. The code loads each by that id, `loadModel("aug-rifle")` in JavaScript or `cashel.load_model("aug-rifle")` in Python, places it and can hang it on a bone; the whole model is checked against the model limits. Leave it out to bring in exactly the files the model was last made with; give it again to take each model's newest version, or `[]` for none. What is built on a model that isn't cleared for release isn't cleared either.
- `values` (object): Values for the recipe's controls by name, such as {"height": 1.4, "lid": false, "paint": "#3f6b57"}; the rest keep the recipe's values, or the model's on a rerun.

## `make_game_material`

*Make a material as code.*

Makes a material and its maps. Where the Studio offers `python`, set `language` to `python` and assign a Blender-style material to the active object's active slot. In the default JavaScript route, return a THREE.MeshStandardMaterial with maps drawn by `cashel/model`'s Field and texture helpers and declare sliders in `params`. Each recipe runs sealed off as make_game_model does, with no files, network or clock, and takes randomness from the seed. The engine draws the material on a ball and a cube from four sides and checks it. You get the findings, the sliders, the recipe's log, the pictures' sizes and a contact sheet; when nothing fails, also the edits that add it: one `set_asset` for each picture and a `set_material` for the material, kept with its recipe so it can be made again. For many procedural pictures the Studio also keeps a picture recipe a build can ship with `picture_recipes`, a smaller download. Apply them inside a request, then set an object's `material` to its id. For bricks, stones, cobbles, planks or tiles, read the `deep surfaces` guide first: it stands them out of their joints and notches their edges. For a kit's long thin parts (frames, mouldings, sills, rails, seals, pipes), read the `trim sheets` guide and make one trim sheet for the whole kit: its material keeps the sheet (`material.userData.trim`), and its pictures show each strip flat with its name and borders, three copies side by side to show its repeat, and a bevelled bar on each strip at its real size. Otherwise draw a picture that tiles, and set the `set_material`'s `studs_per_tile` to the metres one copy covers at repeat [1, 1]. Repeat [2, 2] halves that spacing. Leave `recipe` out to run a made material's recipe again with new `values` or `seed`. Each run has three minutes and a share of this computer's memory; `run_seconds` gives a longer run, past 13 minutes only with `background`.

What it changes: runs model, material or picture code in a locked sandbox on this device, or with `maker` sends a picture away from this device for a price, and keeps what it makes beside the game; the game changes only when an edit adds it.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `game` (text, required): The game it is for.
- `language` (text): The recipe's language: `javascript` for a three.js material recipe, or `python`, where the Studio offers it, for a Blender-style Python recipe. A new material defaults to JavaScript. An existing material keeps its saved language unless a replacement recipe names another one.
- `material` (text, required): The id the material gets in the game, such as `oak_planks`: at most 56 characters, so its pictures' ids (`oak_planks-colour`, `oak_planks-normal`, `oak_planks-surface`, `oak_planks-glow`) fit. The edits this returns set the material and its pictures under these ids, so making it again under the same id replaces them.
- `name` (text): The name people see, such as "Oak planks"; the id if absent.
- `picture_seed` (whole number): A variant of its pictures: drawn again from their picture recipe with this seed, and still tiling. 0 is the pictures as the code drew them; absent, 0, or the material's own when running its recipe again. A copy of a material under another id with its own `picture_seed` adds no download where the game carries picture recipes.
- `recipe` (text): The recipe: an ES module that imports `three` (and `cashel/model` for `Field`, `texture` and the seed's randomness), exports `params` as for a model, and exports a default `build(params)` that returns a `THREE.MeshStandardMaterial` (or `{ material }`) whose `map`, `normalMap`, `roughnessMap`, `metalnessMap` and `emissiveMap` are textures drawn in code. Leave it out to run the recipe `material` was made from again with new `values` or `seed`. In Python, assign the material to the active object's material slot. It comes back as pictures, with a preview.
- `run_seconds` (whole number): This run's time limit in seconds; 180 when left out. Give more only after a run was stopped at its time limit and its recipe has no loop that never ends. The most depends on this computer; a refusal names it. Past 780 seconds only with `background`, as a call waited on ends at 15 minutes.
- `seed` (whole number): The seed all randomness comes from; 0 if absent, or the material's own seed when running its recipe again.
- `values` (object): Values for the recipe's sliders by name; the rest keep the recipe's own values, or the material's when running its recipe again.

## `draw_game_picture`

*Draw a picture as code.*

Draws a flat picture from code you write, in any style from pixel art to hand-sketched, and keeps it for the game with its recipe: a sprite, a sheet of animation frames, a tile set, an icon, a card, a sign, a backdrop. Read the `drawing pictures` guide first. In JavaScript, the default, import `Canvas`, `Sheet` or `Tileset` from `cashel/draw` and return one from `build(params)`; where the Studio offers `python`, draw with `cashel.draw` and end with `cashel.keep(picture=...)`. Return `normals` with it for a normal map, which a material takes as its `normal_map`, on a 2D sprite as in a 3D game. Each recipe runs sealed off as make_game_model does, with no files, network or clock, and takes randomness from the seed; it reads the game's art sheet (`artSheet()`, `cashel.sheet()`) and the game's own pictures named in `uses`, to recolour one or stay in its style. You get the picture to look at, its size, frames or tiles, what the drawing noticed, the recipe's log and sliders, and the edits that add it: a `set_asset` for the picture and one for its normal map as `<asset>-normals`, and in a 2D game the `sprite_animations` of each object that shows a sheet. Apply them inside a request. A kept picture is at most 2,048 pixels a side. Leave `recipe` out to draw a made picture again with new `values`, `seed` or `uses`; read_game_model reads its recipe back. A surface for a 3D model or game is make_game_material's instead, and nothing here paints a picture from words. Each run has three minutes and a share of this computer's memory; `run_seconds` gives a longer run, past 13 minutes only with `background`.

What it changes: runs model, material or picture code in a locked sandbox on this device, or with `maker` sends a picture away from this device for a price, and keeps what it makes beside the game; the game changes only when an edit adds it.

Input:

- `asset` (text, required): The id the picture gets in the game, such as `knight_walk`: at most 56 characters, so its normal map's id (`knight_walk-normals`) fits. Drawing it again under the same id replaces it everywhere the game shows it. For a thing a 2D game shows as a plain rectangle until its picture is drawn, give that picture's id, and draw it to the shape of the object's `size`, which it fills.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `game` (text, required): The game it is for.
- `language` (text): The recipe's language: `javascript`, or `python` where the Studio offers it. A new picture defaults to JavaScript. An existing one keeps its saved language unless a replacement recipe names another one.
- `name` (text): The name people see, such as "Knight walking"; the picture's own or the id if absent.
- `recipe` (text): The recipe. In JavaScript, an ES module that imports from `cashel/draw` (`Canvas`, `Sheet`, `Tileset`, `Sketch`, `Field`, `picture`, `artSheet`), may export `params` as for a model, and exports a default `build(params)` that returns the drawing, or `{ picture, normals }`. In Python, a script that draws with `cashel.draw` and ends with `cashel.keep(picture=...)`, with `normals=...` to keep its normal map. Leave it out to draw a picture made as code again with new `values`, `seed` or `uses`.
- `run_seconds` (whole number): This run's time limit in seconds; 180 when left out. Give more only after a run was stopped at its time limit and its recipe has no loop that never ends. The most depends on this computer; a refusal names it. Past 780 seconds only with `background`, as a call waited on ends at 15 minutes.
- `seed` (whole number): The seed all randomness comes from; 0 if absent, or the picture's own seed when drawing it again.
- `uses` (list): Up to 8 of the game's own pictures the recipe reads, by asset id, such as `["knight_walk"]`. The code opens a copy of each as a canvas by that id: `picture('knight_walk')`, or `cashel.picture("knight_walk")` in Python. Absent when drawing a picture again, it reads the same files as last time; `[]` reads none.
- `values` (object): Values for a JavaScript recipe's sliders by name; the rest keep the recipe's own values, or the picture's when drawing it again.

## `make_game_assets`

*Make several assets at once.*

Makes 2 to 16 models, materials, pictures and sounds written as code in one call, as many side by side as this computer has room for, so a set (a street's props, a kit's pieces, a level's sounds) takes about as long as its slowest few rather than all of them in turn. Each item is {"model": {...}}, {"material": {...}}, {"picture": {...}} or {"sound": {...}}, holding what make_game_model, make_game_material, draw_game_picture or make_game_sound takes, without `game`; each runs, is checked and is kept as that tool's own call would be, and one that fails or is refused leaves the others as they are. A model from a picture (`maker`) and a sound in words (no `recipe`) are made one at a time with their own tools. The answer says for each item whether it was kept, what fails and what is worth a look, its time and its picture (a model's or material's contact sheet, the picture drawn, a sound's spectrogram), with the `add` edits for each kept one. With `add` and a `reason`, inside a started request, it adds them to the game as one change: `kept` adds each one kept, `clean` only those with nothing worth a look, `all` every one only if every one was kept. Remake one that failed alone with its own tool.

What it changes: runs several model, material, picture and sound recipes at once in a locked sandbox on this device and keeps what they make beside the game; with `add` it adds them through the open request, live and undoable.

Input:

- `add` (one of several shapes): What to add to the game, through the open request, as one change the person can undo: `none` (the default) only keeps them beside the game; `kept` adds each one that passed its check; `clean` adds each one that passed with nothing worth a look; `all` adds them only when every one passed, and otherwise none.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its assets and any model they are made from. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `game` (text, required): The game they are for.
- `items` (list of object, required): What to make: 2 to 16 recipes, each with a different id.
- `reason` (text): Why, for the change feed, when `add` adds them: a plain line of 1 to 2000 characters.

## `read_game_model`

*Read a made model.*

Reads a model in the game that was made as code, or a picture made as code (a material's, or one draw_game_picture drew): its recipe (whole, or from line `offset` for `limit` lines), its controls (`sliders`) with their ranges, the values and seed it was made with, and, for a model, its size and parts. The first page also gives its `facts`: each part measured from the made file (its box in metres, triangles and materials, and the recipe lines naming it), its materials, the recipe's outline by line, and the comments at the top of the recipe; `limit` 0 gives the facts alone. Read it before changing the recipe, then run the changed recipe with make_game_model, make_game_material for a material or draw_game_picture for a picture. With `grass` it reads any model in the game, one the person imported or one made as code, as a terrain's grass instead: a grass model or small turf block is measured blade by blade (how tall, wide, leaning and curling its blades are, their tips, how thick they stand, their colours root to tip, the kinds of blade it mixes and their shares, its ground's and soil's colours) and you get terrain settings in `set` for `decoration`, `cover_look`, `grass_length` and `dug_ground`. Give `grass.terrain` to include that terrain's existing rules, and `grass.ground` to choose a ground type other than Grass. Use `grass.coverage` and `grass.root_spread` to fill gaps at the current planting density. Use `grass.density` to change the density itself. With `fit`, measure any kept GLB model in the engine's object-local metres: named `wheels` give resting tyre centres and suspension mounts, `collider` gives a box around the chosen body parts (or the whole model for []), `anchors` gives named point positions, and `seats` pairs hip and exit points. `fit.ground` compares lane and spawn points with the carved terrain when the terrain tools are on. For doors and other openings, `fit.compound` previews collision boxes on an object. Include open paths and required hits. The picture compares one box with the proposed fit. Apply its edits together only after review. Fit reads only and takes neither grass nor recipe paging.

What it changes: reads the game.

Input:

- `asset` (text, required): The model's asset id in the game.
- `fit` (one of several shapes): Measure named parts of any kept model for game settings instead of reading its recipe. Positions use the engine's object-local metres, with Y up and the front at -Z.
- `game` (text, required): The game.
- `grass` (one of several shapes): Reads the model as a terrain's grass instead: any model, imported or made, its blades measured into the settings that grow grass like it and expose soil when it is dug. Set grass.coverage and grass.root_spread from 0 to 1 to close gaps, and grass.density from 0.05 to 3 to override the measured count. The field values show the chosen settings.
- `limit` (whole number): At most this many lines of the recipe; 400 if absent.
- `offset` (whole number): The first line of the recipe to show, from 1; 1 if absent.

## `set_model_controls`

*Change a made model's controls.*

Changes a made model's controls. See `sliders` in read_game_model for its colours, switches, choices and numbers. Give `object` to change just that object. If only live colours change, the object can keep them in `material_colours` without a new model. Otherwise it uses a matching model, changes its model if nobody else uses it, or gets a new one (`house-v2`). Give `object` with `all`, or `asset`, to change every model made from that recipe. If the recipe exports several files, only models from the same `file` change. Each keeps its other values. Objects keep their own colours and the answer counts them. Name only the controls that change. A colour set on an object takes effect at once. Other live changes need no recipe run while the full model is kept. The rest run the recipe again. The answer gives the number of objects that look different, the new models and the edits in `add`. Apply the edits together inside a request and check the result before asking for another change to the same family. To change a control the recipe doesn't have, use make_game_model's `recipe_edits`.

What it changes: runs model, material or picture code in a locked sandbox on this device, or with `maker` sends a picture away from this device for a price, and keeps what it makes beside the game; the game changes only when an edit adds it.

Input:

- `all` (true or false): With `object`: change every object like it, not that one alone.
- `asset` (text): Instead of `object`: a model's asset id, to change every model made from its recipe.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its models and the objects that use them. Apply its edits before another change to them. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `game` (text, required): The game.
- `object` (text): The object to change, by id: it alone, or with `all` every object that wears a model made from the same recipe. Leave out `asset`.
- `values` (object, required): The new value of each control that changes, by the control's name: a number, true or false, a colour such as `"#8a5a2b"`, or a choice's option. Controls left out keep the values they have.

## `save_game_model_helper`

*Save a Python model helper.*

Keeps Python source for this game's model recipes. Name it using 1 to 32 lower-case letters, digits and underscores, starting with a letter. Set to_library to keep it in the person's own local library too. The source runs when a later recipe names it in helpers and imports helpers.\<name>.

What it changes: changes the person's own game, live and undoable.

Input:

- `game` (text, required): The open game's id.
- `language` (text, required): The only helper language is Python.
- `name` (text, required): The name after `helpers.` in a Python import.
- `source` (text, required): The source, up to 262,144 UTF-8 bytes.
- `to_library` (true or false): Also keep the helper in this person's local assets library.

## `list_game_model_helpers`

*List Python model helpers.*

Lists Python helpers from the open game and this person's library, the first 18 by name from each, with their names, sizes and first docstring lines.

What it changes: reads the game.

Input:

- `game` (text, required): The open game's id.

## `paint_game_model`

*Paint a material onto a model.*

Only in a model project: paints a material onto the project's model made as code, without changing its recipe, as the model's next version. Give `material` as a material's id or name, in this project or in one of the person's material projects (`project/material` picks one of several), or as a plain look {name, colour, roughness, metalness}; or set `rub_out` to take paint off back to the model's own surface. Say where with exactly one of: `parts`, names from read_game_model's `parts`, painted whole with everything they hold; `whole`; or `spots` with a `radius`, a brush in the model's own metres (Y up). Each call adds one stroke on top of the paint already there, and later strokes win. Paint follows the model's triangles, so a model with few, large triangles shows blocky edges; a material's pictures are laid on at the material's own size. You get how many triangles it reached and, as make_game_model gives, the `set_asset` edit that puts the painted model into the project: apply it inside a request, then look at it with the `model` Focus viewer. Running the recipe again with make_game_model leaves the paint behind. Paint never lays a picture along a part, so give a kit's long thin parts a trim sheet in the recipe instead (guide `trim sheets`).

What it changes: lays paint on a model made as code, running no code, and keeps the painted model beside the project; the project changes only when an edit adds it.

Input:

- `asset` (text, required): The model's asset id in it.
- `game` (text, required): The model project.
- `material` (one of several shapes): What to paint with: a material's id or name, in this project or in one of the person's material projects (written `project/material` to pick one of several with the same name), or a plain look with a name, colour, roughness and metalness. Leave it out with `rub_out`.
- `parts` (list of text): Paints these parts whole: names from read_game_model's `parts`.
- `radius` (number): The brush's radius in metres, with `spots`.
- `rub_out` (true or false): Takes paint off instead, back to the model's own surface.
- `spots` (list of list of number): Paints where a brush of `radius` touches these spots: [x, y, z] in the model's own metres, Y up, as read_game_model's size and the Focus viewer measure them.
- `whole` (true or false): Paints the whole model.

## `make_material_from_picture`

*Make a material from a picture.*

Turns any picture of a surface into a game material that tiles: a photo the person imported (by its asset id or an attached `ref-` id), one of ambientCG's pictures in the game, or, with `paint`, words the picture maker paints in the game's art style and palette. Kept reference photos (`photo-`) are for looking at only and are refused. On this device it makes a material that tiles with no seam and without the light painted into the picture, its copies meeting at its joints (bricks, tiles, planks, cobbles, slabs, roof tiles) as the real surface does; sizes one copy from its pieces (a brick course is 75 mm); and gives it bumps, shading and roughness. It draws the material on a ball and a cube at its real size and checks it as make_game_material does, and scores it (`seams`, `small_tiles`, `baked_light`, `bumps`, `roughness_not_brightness`, `stretch`, `far_repeat`), each with what it found. A failed score says what to change and nothing is kept. You get the score, the sizes, a 3 × 3 tiled view and a contact sheet; when nothing fails, the edits that add it: a `set_asset` for each picture and the `set_material`. Apply them inside a request unchanged apart from names. Name `pattern` when you know it, `tile_metres` for a surface with no joints, and `tint` to fit the game. For a trim sheet (read the `trim sheets` guide first), a picture of a kit's long thin surfaces one above another, give its `strips` by name: each is made to repeat along and never across, and the material keeps the sheet so models lay parts on it by name; with `paint`, every strip is cut from the one surface painted. `paint` needs an open request: the first call puts what the person has to agree to in the plan, a price, or for the free painter that runs on their computer its one-time download and how big it is, and the plan then waits for their go-ahead; call again once they say go ahead. That download can take many minutes, so make the call with `background`; one that breaks off carries on when you make the same call again. Only the words leave this device, never the game, and with the painter on this computer nothing does. A painted picture is marked in its file and record as made by AI, with its model, words and seed.

What it changes: turns a picture into a tiling material on this device, or first has one painted from words: on this device by the free painter, a one-time download the person says go ahead to, or by a picture maker that is sent only the words, for a price put in the plan; keeps the pictures beside the game marked with what made them; the game changes only when an edit adds it.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `game` (text, required): The open game or asset project.
- `material` (text, required): The id the material gets in the game, such as `brick_wall`: at most 56 characters, so its pictures' ids (`brick_wall-colour`, `brick_wall-normal`, `brick_wall-surface`) fit. Name it after a terrain's ground type (`Grass`, `Rock`, `Sand`) for that ground to wear it.
- `metal` (true or false): Whether it is bare metal (steel plate, copper sheet).
- `name` (text): The name people see, such as "Old brick"; the material's id if absent.
- `paint` (text): Words for the picture maker to paint the surface from, such as "weathered red brick wall, dark mortar": what the surface is, never "tileable" or "seamless". A painter that runs on this computer is free and is downloaded once, the first time; any other costs money. The download or the price goes in the plan first. Give this or `picture`, not both, or neither when each of the `strips` has its own.
- `pale_joints` (true or false): Whether its joints are paler than its pieces (pale mortar), so its joints still come out sunk between the pieces, not raised.
- `pattern` (one of several shapes): Its joints: `auto` (found from the picture, the default), `none` (plaster, concrete, sand, bark, grass), `bricks`, `tiles`, `planks`, `cobbles`, `slabs` or `roof_tiles`. Naming one also says how big a piece is, so the material comes out its real size.
- `picture` (text): The picture to make it from: one of this game's pictures by its asset id (one the person imported, or one of ambientCG's), or an attached picture's `ref-` id. Give this or `paint`, not both, or neither when each of the `strips` has its own.
- `piece_metres` (number): What one piece measures, in metres (0.01 to 5), when it isn't the pattern's usual: a brick course 0.075, a tile 0.3, a plank 0.15.
- `roughness` (number): How rough it is where open and smooth, from 0 (a mirror) to 1 (chalk): 0.8 unless set; glazed tiles 0.3, polished stone 0.2.
- `seed` (whole number): With `paint`, another take: the same words and seed ask for the same picture where the painter can.
- `size` (whole number): The finished pictures' size: 512, 1024 (the default) or 2048.
- `strips` (list of object): For a trim sheet: the picture's strips, top to bottom, when it holds a house's long thin surfaces one above another (a cornice's mouldings, a sill, a frame, a gutter, a kerb). Each strip repeats along and never across, so parts laid on it by name show it at its real size on a 12 m cornice and a 0.8 m sill. Give `tile_metres` for the metres the picture shows along, or leave it out for what its strips' real sizes say; `pattern` and `piece_metres` are for a whole surface, not a sheet. With the call's `paint`, every strip is cut from the one surface painted (a stone, a wood); for strips that each look their own, give each strip its own `paint` words or library `picture` instead.
- `tile_metres` (number): How many metres one copy covers (0.05 to 100), which wins over the size measured from its pieces. Give it for a surface with no joints.
- `tint` (text): A colour its pictures are multiplied by, `#rrggbb`, to fit the game's palette and light: `#ffffff` (the default) leaves them as they are.

## `make_character_hair`

*Give a character hair from a picture.*

Gives a character made as a Blender-style Python recipe a whole hairstyle read from one picture of it: its locks of hair, coloured from the picture (two-tone, streaks and tips too), and chains of springy bones the locks hang from, so the hair swings when the character moves and settles. Best for cartoon, anime and other drawn or stylised characters; for realistic hair grow strands with cashel.hair instead. It costs money: the picture is sent to a rented computer, away from this device, to be read, and deleted once read. Call it inside an open request: the first call puts the price in the plan, which then waits for the person's go-ahead; call again once they say go ahead. Give the picture (`sent-1` for the one the person just sent; the character's head and hair in view, from the front or a little to one side, in the game's style), where the hair starts on its forehead (`face_top`) and a `face_width` big enough for the hair to cover its head, in its recipe's metres; with no picture a card asks the person for one. The hair goes into the character's own recipe as ordinary Python before its export, on its `bone` (`head` unless set): `HAIR_LOCKS` and `HAIR_CHAINS` you change as the rest of the recipe with make_game_model's `recipe_edits` (shorten a lock by dropping rings from its end, recolour it, delete it), and making hair again replaces only that part. The character is made again and checked as make_game_model makes it, under the same id: you get its check, pictures and the edit that adds the new version, with the hair's facts (locks, springy bones, colours, how far it `reach`es), the maker's credits and a `hair-` id. If the hair sits wrong (the pictures show skin through it, or the head reaches past its `reach`), call again with that id as `from_hair` and a new `face_top` or `face_width`: nothing is sent or spent. Ask again with another `seed` for another take.

What it changes: sends one picture to the Studio's hair maker, away from this device, which costs money and is put in the plan first, puts the hair into a character's recipe and makes the character again in a locked sandbox, keeping both beside the game; the game changes only when an edit adds it.

Input:

- `asset` (text, required): The character that gets the hair: a model made as a Blender-style Python recipe in this game, with an armature that has the `bone`. It is made again with the hair in its recipe, under the same id.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone its own asset and any model it is made from. At most three jobs run at once in a chat.
- `bone` (text): The bone the hair hangs on; `head` if absent.
- `colours` (true or false): Whether to colour the locks from the picture, two-tone hair and streaks included; true if absent. False gives the whole hairstyle one colour, to set in the recipe.
- `face_top` (list of number, required): Where the hair starts on the character's forehead, in its recipe's metres and axes (Z up, the face towards -Y): on the forehead's skin, in the face's middle left to right, about 0.12 face widths below the top of the head.
- `face_width` (number, required): How big the hairstyle is, in metres. Its hair covers about one face width across and reaches about 0.75 face widths behind `face_top`, so give the larger of the head's width and its depth behind `face_top` divided by 0.75, with a little to spare. The answer's `reach` says how far the placed hair goes.
- `from_hair` (text): A hairstyle an earlier make_character_hair answer named (an id starting `hair-`), fitted again with nothing sent or spent: to move it with another `face_top` or `face_width`, hang it on another `bone`, or give it to another character. Leave `picture` out with it.
- `game` (text, required): The game it is for.
- `picture` (text): The picture the hair is read from: `sent-1` to `sent-4` for one the person sent with their newest message, a design picture's `gdd-` id, a kept photo's `photo-` id, an attachment's `ref-` id or one of this game's picture asset ids. Absent, the one picture the person just sent, or else a card asks them for one. One character, its head and hair in view, from the front or a little to one side; a drawing or a render, in the style the game is drawn in.
- `seed` (whole number): The seed; if absent, one taken from the picture. The same picture and seed ask for the same hairstyle, and another seed for another take.

## `read_game_asset_notes`

*Read pinned asset notes.*

Reads open (waiting or sent) project and library pins for a model in this game or asset project: the full comment, numbered pin, named part and kind, spot in the model's own metres, surface normal, saved camera angle, model version and note state, and for a note left while one of the model's clips was shown, that `clip` and the seconds `at` into it whose pose the note is about. Fixed notes are omitted. This changes no note or game. Use next_offset to read further pages; a reply holds at most 10 notes and 16 KB. Project notes work without a library copy.

What it changes: reads the game.

Input:

- `asset` (text, required): The model's asset id in that game, not a file or library path.
- `game` (text, required): The locally owned game or asset project.
- `limit` (whole number): At most this many notes, from 1 to 10; 5 if absent. Replies also have a byte limit.
- `offset` (whole number): The first open note to read, from 0. Use next_offset for the next page.

## `set_game_picture_size`

*Set a picture's most size.*

Inside a started request, sets the most a picture or model keeps its pictures at on a side, as Unity's Max Size, as one change the person can undo; a smaller size saves memory for far or small things (1024 or 512) and 2048 brings the detail back. One the person imported has its copy made again from their original file, kept beside the game. In a 3D game any other (painted, a library's, a material's or a model made as code) keeps its file as made and is drawn within the size. That reaches material and model pictures, not a sky or ground look. Give `most` for every picture, and for a model the person imported `pictures` for some at their own most; give neither to go back to 2048, the most the game draws. Far things already draw their smaller levels, so a size saves memory, for every use of the asset; a copy (a second asset with its record, changing only its name) takes a size of its own, though both take memory. The world's `picture_most_side` and `picture_most_side_browser` cap every picture on a device. `exact` true keeps a picture or a model's pictures exact in a build to publish. Eligible pictures otherwise use JPEG where alpha is unused, with see-through pictures and hard pixels kept lossless. Answers each picture's place, its size as given and as kept or drawn.

What it changes: changes the person's own game, live and undoable.

Input:

- `asset` (text, required): The picture or model, by its asset id: one the person imported, or in a 3D game any other.
- `exact` (true or false): Whether a build to publish keeps a picture or a model's pictures exactly as the game has them. Use true for fine text or numbers JPEG would soften. Given alone, the size stays as it is.
- `game` (text, required): The open game.
- `most` (whole number): The most each of its pictures is on its longer side, in pixels, from 1 to 2048; absent, 2048, the most the game draws.
- `pictures` (list of object): For a model the person imported, its pictures that take another most, each by its place among the model's pictures as this tool's answer lists them.
- `reason` (text): Why the request needs it, for the change feed: one plain line of at most 2000 characters; "Set \<name>'s picture size" if absent.

## `list_game_library_models`

*List reusable local models.*

Lists the person's own model library on this device for the open game's chat: model ids, names, latest versions and available kept versions, up to 20 at a time, with each newest version's checks: its pictures, its parts and how many wear no material, and how it drew when last imported. Pass the returned next_after for another page. It reads no other game's document and returns no files or recipes. Reuse a model with import_game_library_model, then bind_asset; this is the person's library. To find a model by its words, size, age, tags or which games use it, or any other kind of library asset, use find_studio_items.

What it changes: reads the game.

Input:

- `after` (text): Continue after the last model id returned by the previous page.
- `game` (text, required): The open game, which supplies the chat's scope.
- `limit` (whole number): At most 20 models per page; 20 if absent.

## `import_game_library_model`

*Add a model from my library.*

Inside a started request, copies one exact version of a model from the person's own local assets library into the open 3D game under a new asset id. List with list_game_library_models first; an unavailable id or version is refused, never replaced with the latest. It brings the version's material pictures and a painted version's base, draws the model once as it arrives, refuses one that draws nothing and says what its check found, with a contact sheet. The ordinary edit scope, budgets, change feed and undo apply. Then use apply_game_edits with bind_asset to place this asset in an object's model slot. It never changes the library or another game, runs a recipe or sends model files off the device.

What it changes: changes the person's own game, live and undoable.

Input:

- `asset` (text, required): A new asset id in this game, used afterwards by bind_asset.
- `game` (text, required): The open 3D game.
- `library_id` (text, required): The model id returned by list_game_library_models.
- `reason` (text, required): Why the request needs this model, for the change feed: a plain single line of 1 to 2000 characters.
- `version` (whole number, required): Its exact kept version. An unavailable version is refused.

## `import_files`

*Import the person's own files.*

Brings in files the person has on this computer, read from the paths they gave you (each a file, a folder, or a `.zip` or `.7z` pack), never changing them: models (`.glb`, a `.gltf` with its `.bin` and pictures, an `.fbx` with its skeleton, skins and moves, as Mixamo and other riggers export, a USD scene (`.usdz`, or a `.usd`, `.usda` or `.usdc` with its layers and pictures), an `.obj` with its `.mtl`, a MagicaVoxel `.vox`), `.bvh` motion for fit_game_animation, a whole kit of models (each piece one asset, the same piece in several formats once, in the best), pictures and `.hdr` and `.exr` skies, one surface's maps (`Bricks_Color.png`, `Bricks_Normal.png`, `Bricks_Roughness.png`; an ORM picture; DirectX normals turned) as one tiling material, sounds (`.wav`, and `.mp3`, `.ogg` and `.flac`, read into a WAV as they come in; the same sound in several of them once, in the best), `.webm` videos, `.ttf`/`.otf` fonts, and 2D levels from Tiled (`.tmx` or `.tmj`, with their `.tsx` or `.tsj` tilesets) or LDtk (`.ldtk`, with its `.ldtkl` levels) and the pictures they name, which come into a flat game as its tile maps, collision boxes, objects and start points (offer the level's whole folder). Each kind is checked as the person's own import checks it, and comes into the open game inside a started request as one change in the change feed they can undo (`into` `game`), into their assets library for any game (`library`, then import_game_library_model), or, from a game's `.cashel-game` file or package folder, as a new game that leaves their other games alone (`new_game`). A whole game made in Godot comes in the same way: give its project's folder or zip with `into` `new_game`, and read the `games from other engines` guide to finish it. Pass only paths the person gave or the exact download they approved in Cashel Studio. To bring in what a maker's connector made (it answers with a download link), give the open `game`, `check_only` and `download_from` (the HTTPS link exactly as the connector answered it, a GLB when it offers one) with no `paths`. Wait for the person to approve: the Studio then downloads it, only when a connector gave that link in this chat, and tells you its path, which you preview without `download_from` and bring in. A file, folder or zip already in the person's Downloads folder is offered the same way with its one path; anything else they name in their message. For a model with neighbouring files, offer their containing folder or archive. Call with `check_only` first for a big folder: it lists what would come in, what is left out and why (a Mac's `__MACOSX` and `.DS_Store` quietly; a program and a `.psd`, each with its reason), and the licence found. Pick pieces with `only` (`wall`, `Textures/brick`, `wall-*`). A model of a whole 3D place comes in with `bring_as` `place` as ground to walk on and separate things (guide: `bringing in worlds`). A licence or read-me beside the files (CC0, CC-BY, OFL, MIT) goes into each asset's provenance with its maker, and its text is kept beside each file. Answers each asset's id, kind and size, a model's triangles and pictures (within this computer's model limits; a game with a bigger model doesn't open on a computer with lower limits, or in a browser), and its next step: `bind_asset` a model or picture, a material's id for `set_material`, a sound or font by its id; a level is changed in its own editor through that app's bridge add-on, each save coming back as one change.

What it changes: reads only the files, folders and zips on this device the person named, or the one maker's download they approved in Cashel Studio, never changing them, and adds what they hold to the person's own game, live and undoable, to their assets library, or as a new game; sends nothing off the device but, once the person approves it, the request for the maker's link.

Input:

- `as_is` (true or false): Keep each picture, sound and GLB model as it is rather than the version the engine converts it to for play, as the person's own import offers: a GLB's pictures then stay at their own size, up to 8192 on a side, drawn as large as the computer holds.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It adds to the game as it is once the files are read, so keep building while it runs. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `bring_as` (one of several shapes): `grass` reads each model as a terrain's grass; `music` keeps each sound as music, with its left and right; `place` takes one model of a whole 3D world apart, into its ground and each separate thing on it as an object of its own, solid and in one group; `model` keeps it one model. With neither, a model that looks like a whole place is asked about first.
- `check_only` (true or false): List what would come in, what is left out and why, and the licences found, changing nothing.
- `download_from` (text): The HTTPS link of one file a maker made (a model, picture, sound, video, font or zip), exactly as the maker's connector answered it, or the source of one file, folder or zip already in the person's Downloads folder. In a Studio game chat, set it with `check_only` to offer it for the person's approval before anything is read: with `paths` left out, the Studio downloads the link once they approve, when one of their connectors gave it in this chat, and tells you the path to preview; with one path in their Downloads folder, it offers that path. Leave it out when previewing after approval.
- `game` (text): The open game. Leave it out only to bring the files into the person's assets library or as a new game with no game open.
- `into` (one of several shapes): Where it goes: `game`, the open game (the default when one is given); `library`, the person's assets library, where every game can use it; or `new_game`, a game's `.cashel-game` file or package folder, or a Godot project's folder or zip, made a new game, leaving every game they have alone.
- `made_with` (one of several shapes): What made the files, when an AI service or a program did: kept in each file's record. Ask the person rather than guess.
- `name` (text): The name the piece comes in with, when exactly one comes in; absent, each takes its file's name.
- `only` (list of text): Only the pieces whose name or path matches one of these: a word (`wall`), a path inside what was given (`Textures/brick`), or a pattern with `*` (`wall-*`). At most 64. Absent: everything.
- `paths` (list of text): Each file, folder, `.zip` or `.7z` to read, as a whole path on this computer (`~/Downloads/kit.zip`, `C:\kits\kit.zip`, or a `file://` address), at most 32. Use the person's paths, or the one download they approved in the Studio chat. Leave it out with `download_from` to have the Studio download a maker's link.
- `plugin_import` (one of several shapes): For files a plugin's importer reads (`check_only` lists them): which importer, its options, or in as new files.
- `real_size` (one of several shapes): One size the person knows, which the whole place is sized by: `{"of": "door", "side": "height", "metres": 2}`, or `{"metres": 120}` for its longest side. Only for a place, or a model that comes in as pieces.
- `reason` (text): Why the request needs it, for the change feed: one plain line of at most 2000 characters; "Import \<names>" if absent.

## `split_game_model`

*Take a model apart, or join models.*

Inside a started request, takes apart a model that stands in a 3D game, each thing you point at becoming an object with a model of its own (a barrel melted into an imported place's ground, a lamp that is part of a wall), or with `join` joins models into one (a table whose legs came in as separate things). The hole each thing leaves is closed with the colours round it, and what was on the model stays where it was. Point with the place of a mark the person made on the picture, a hit from the engine's rays or a spot you read from the scene. Every new model has the maker of the one it came from, and a licence the Studio doesn't know is declared again before publishing. One undo puts it all back. Works on any model without bones or animations. Look at the result with take_game_screenshot.

What it changes: changes the person's own game, live and undoable.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Keep building while it runs, leaving alone the objects it was given and their models. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `game` (text, required): The open game.
- `join` (list of text): The other objects to join into it, 1 to 31, by id or name: their models become part of `object`'s, and they go. Give this or `take_out`.
- `object` (text, required): The object with the model, by its id or name. For a thing in an imported place, the place's group does too: the piece under each point is found.
- `reason` (text): Why the request needs it, for the change feed: one plain line of at most 2000 characters; says what was taken out or joined if absent.
- `take_out` (list of object): The things to take out of it, 1 to 16. Give this or `join`.

## `read_game_asset_versions`

*Read an asset's versions.*

Lists one asset's or material's versions, newest first, as the person's inspector shows them: each one's number (v1, v2 ...), label, what changed, who made it and when, which one the game uses now, and the variations waiting to be kept. A version is kept every time a change sets the asset or material afresh, in the Studio's notes, never in the game. With neither `asset` nor `material`, lists every asset and material that has versions.

What it changes: reads the game.

Input:

- `asset` (text): The asset's id. Give this or `material`; give neither to list every asset and material with versions.
- `game` (text, required): The game.
- `material` (text): The material's id, in place of `asset`.

## `offer_game_asset_variations`

*Offer three variations of an asset.*

When the person asks for an asset or material to change ("warmer", "more worn"), make three different takes on that one ask with the maker that made it (make_game_model, make_game_material, the picture or sound maker), then offer them here with a short label and what each changes. They wait beside the asset for the person to compare in the inspector, not in the game; a new ask replaces them. Each variation's `edits` set only that asset, or that material and its pictures, as the maker's `add` gave them. The person presses Keep, or tells you which, and use_game_asset_version keeps it.

What it changes: keeps up to three variations of one asset beside it in the game's notes for the person to compare; sends nothing, and the game itself doesn't change until one is kept.

Input:

- `ask` (text, required): What the person asked to change, in their words, such as "warmer".
- `asset` (text): The asset's id. Give this or `material`.
- `game` (text, required): The game.
- `material` (text): The material's id, in place of `asset`.
- `variations` (list of object, required): One to three variations, usually three, each made by a maker from the same ask.

## `use_game_asset_version`

*Keep a variation or put a version back.*

Keeps one of an asset's waiting variations (`variation`, 1 to 3), which becomes its next version, or puts an earlier version back (`version`, its number). Either is one change in the Changes list, checked and held like every edit, which the person undoes in one step. A version whose file the game's folder of made things has since cleared can't come back: make it again. `check_only` only says what it would change.

What it changes: changes the person's own game, live and undoable.

Input:

- `asset` (text): The asset's id. Give this or `material`.
- `check_only` (true or false): Only say what it would change, without changing anything.
- `game` (text, required): The game.
- `material` (text): The material's id, in place of `asset`.
- `variation` (whole number): The variation to keep, 1 to 3, as read_game_asset_versions numbers them. Give this or `version`.
- `version` (whole number): The earlier version to put back, by its number (2 for v2).

## `read_style_canvas`

*Read the Style editor.*

Reads the game's Style editor, the canvas where the person sees every asset of the game at once beside its look: each card (an asset, material, clip, effect, screen or film, by `card` id such as asset:hero) sorted by itself into its group (characters, models, materials, landscapes, motion, screens and pictures, sound and music), with the notes pinned to a spot on its picture and who left them, whether it is marked off the look and why, and the size it was given; each group's name and whether it was moved or resized; the sticky notes on the canvas; the frames, arrows, shapes, words and drawings on it, by `id`; the look (the art sheet's palette and the Look rules of the design document); and the reference pictures the person added there. Read it when the person speaks of the Style editor, a note or pin on it, or how the game's assets look together, and before edit_style_canvas. With `pictures` true it also shows those reference pictures: they are the person's own, so build to match them as you would the design document's.

What it changes: reads the game.

Input:

- `game` (text, required): The game.
- `pictures` (true or false): Also show the reference pictures the person added on the canvas, as pictures: the first six there, or those `references` names.
- `references` (list of text): The reference pictures to show, by id, at most six.

## `edit_style_canvas`

*Change the Style editor.*

Changes the game's Style editor, all or none: the person sees it at once, and nothing in the game changes. Each change names its `change`. `place` moves a `card` to `x`, `y` (canvas pixels, its top left corner), `unplace` sends one back to its group and `tidy` sends every card and group back, keeping their sizes and names. `place` and `unplace` with a `frame` instead (a group's id, such as characters, or look for the Look card) move a whole group with its cards, or send it back. `resize` makes a `card` or `frame` `w` wide and `h` tall (120 to 4000 canvas pixels; a group never shows smaller than its cards), or gives it back its own size with neither. `rename` gives a group's `frame` the name `text`, or back its own with empty `text`; a card shows its asset's own name. `add_note` puts a sticky note saying `text` beside a `near` card or at `x`, `y`; `change_note` (by `id`) rewords one of your own or moves any, and `remove_note` takes one of yours off. `add_pin` pins `text` to a spot on a card's picture (`x` and `y` from 0 to 100, across and down); `change_pin` and `remove_pin` change or take off your own, and `done_pin` ticks off one of the person's once you have done what it asks. `add_item` draws an `item`: a `frame` that carries what is `in` it, an `arrow` from one card, item or place to another, a `shape`, a `text` or a `drawing`, by its `kind`, each coloured from the theme by `tone`. `change_item` (by `id`) gives one of yours whole again, `remove_item` takes one of yours off, `place` with an item's `id` moves any, and `in` puts a card, note or item in a frame, its `x` and `y` then from the frame's corner. To check the look, compare every asset with the palette, the Look rules and the reference pictures, then send one `checked` whose `off` lists each asset off the look by `card` with `why` in a few words: it takes the place of every mark before it. `mark` (with `why`) and `unmark` change one card. The person's notes, pins, items and group names are theirs: never change, rename or take one off. Only the person adds, changes or takes off reference pictures. To fix an asset off the look, change it with the tools that make it, then `unmark` it.

What it changes: writes what lies on the game's Style editor (moved and resized cards and groups, group names, notes, pins and which assets are off the look), which the person reads and changes too; the game itself doesn't change.

Input:

- `changes` (list of object, required): The changes, in order, made all or none.
- `game` (text, required): The game.

## `edit_style_skill`

*Write the game's style skill.*

Reads or changes the game's style skill, all or none: how this game looks and how to make anything for it, for every model, material, character, landscape, effect, picture and screen you make or change for it: you follow the person's own lines strictly, and the lines of yours they kept as guidance where the person's lines and words win. It is the Look and feel section of the game's design document in five parts: `about` (what the style is, in a few lines), `do`, `dont`, `method` (the steps of making anything for it, in order) and `check` (the checklist you go through before saying anything is done). The person sees and edits it in the Style editor, the files popout and the design page. With no changes it shows the skill with each line's id. A game doesn't need one, so never hold work back for it: write it when the person asks for one or says yes to your offer, from the art sheet, the reference pictures (read_reference_pictures), the game's own models and screenshots and the person's words, a few lines for each part, each one rule with numbers where they help (sizes, bevels, colours, how many), never a franchise's name. Once the game has one, add to it when the person corrects the same kind of thing a second time, and when a check you ran shows a rule the game keeps to. Each change says `from`: what it came from. A line you add, or one of yours you change, waits for the person's Keep on the design page and isn't followed until they keep it, at most five waiting at a time; the person's lines are theirs: change or take one away only when their newest message asks, quoting at least three of its words in a row (or all of a shorter message) in `from`. The person can switch style skills off for every game in Customize's Skills: while they are off it is refused, and the Look rules are followed as the design document's other rules.

What it changes: writes the rules of the game's design document, which the person reads and edits too; the game itself doesn't change.

Input:

- `changes` (list of object): The changes, in order, made all or none; none shows the skill with each line's id.
- `game` (text, required): The game.
