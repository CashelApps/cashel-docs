---
title: "make_game_model"
description: "Makes a 3D model from the plugin's own recipe, on this device, as the assistant's make_game_model does: {asset = \"old-oar\", name = \"Old oar\", recipe = OAR, values = {length = 2.2}, seed = 7}, where recipe is a three.js module whose default export builds the model from its params."
part: "plugins"
slug: "plugins/studio-calls/make-game-model"
order: 60
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# make_game_model

Makes a 3D model from the plugin's own recipe, on this device, as the assistant's `make_game_model` does: `{asset = "old-oar", name = "Old oar", recipe = OAR, values = {length = 2.2}, seed = 7}`, where `recipe` is a three.js module whose default export builds the model from its `params`. Keep the recipe as text in a module of the plugin and send control `values` and a `seed`, so one recipe makes many. The Studio checks the model's file as it does any other, and draws no pictures of it. When `accepted`, it is kept beside the game and `add` is the edit that puts it in: `studio.apply_game_edits({edits = {made.add, ...}})`. Making it again under the same `asset` replaces it, and with no `recipe` runs the one the game's own model `asset` was made from again, with new `values` or `seed`. A plugin makes models only from code: `maker`, which sends a picture away from the device, is the person's and the assistant's, and `uses` names only this game's own models. Both that and running a recipe the game keeps need `reads_game` too. One recipe runs for at most 10 seconds. A Studio that can't make models here refuses the call, saying so. It counts as a play, and the person can carry on with the game meanwhile.

Needs `reaches.makes_assets`. Since version 17.

Takes:

- `asset` (string, required): The id the model gets in the game, such as `barrel`.
- `close_ups` (array): Named nodes or bones to show close up on the check's contact sheet, at most 8, such as ["Head", "hand_R"]; a name the model doesn't have is only a warning, which lists its parts.
- `expected_height` (number or null): How tall the model should stand, in metres, so a wrong scale is found for certain.
- `expected_parts` (array): Part names the model must have, as the recipe names its objects (`object.name`); each one missing is a finding.
- `file` (string or null): With a Python recipe that exports several files with `bpy.ops.export_scene.gltf`, such as a kit's parts or one model's levels of detail: the one this model keeps, by its file name alone, such as `wheel.glb`.
- `from` (string or null): Another model made as code in this game whose kept recipe makes this new one, with its controls' values and seed unless `values`, `seed` or `recipe_edits` say otherwise.
- `name` (string or null): The name people see, such as "Worn barrel"; the id if absent.
- `recipe` (string or null): The recipe: an ES module that imports `three` (and `three/addons/...` or `cashel/model` as needed), exports `params` with each control's `value`, `min` and `max` (or an on/off `value`, a colour or a choice), and exports a default `build(params)` that returns `{ scene }` (a `THREE.Group` in metres, Y up, standing on y = 0), with `animations` (`THREE.AnimationClip`s) and `cutaway` (part names to hide in a cutaway picture) when it has them.
- `recipe_edits` (array): Instead of a whole `recipe`, exact edits to the recipe `asset` was made from, applied in order, which is then made again in its own language with the model's own seed unless `seed` says otherwise, as a whole recipe with those changes would be.
- `run_seconds` (integer or null): This run's time limit in seconds: at most 10, which it is when left out, and never past what the plugin's own run has left.
- `seed` (integer or null): The seed all randomness comes from (`random()` and `Math.random`); 0 if absent, or the model's own seed when running its recipe again.
- `sway`: How the object showing this model will sway in the wind, with the same settings that object gets, such as {"wind_sway": 0.04} for an oak, which bends from its lowest point over its own height: the answer's motion sheet then shows it in a 3 m/s breeze and a 12 m/s gale as a game draws it.
- `uses` (array or null): Other models of this game the code brings in, at most 16, each as `{asset = "aug-rifle"}`: the person's own library stays theirs.
- `values` (object): Values for the recipe's controls by name, such as {"height": 1.4, "lid": false, "paint": "#3f6b57"}; the rest keep the recipe's values, or the model's on a rerun.

Answers `MakeGameModelAnswer` in each compiled helper:

- `text`: its words.
- `asset`, text: The model's asset id.
- `made`, true or false: Whether the recipe ran and made it. When it didn't, `problem` says why.
- `problem`, text, not always: Why nothing was made, when nothing was.
- `name`, text, not always: The name people see.
- `accepted`, true or false, not always: Whether it passed its check and was kept. Only then is there an `add`.
- `findings`, a list of any JSON, not always: What its check found, each with its kind and what it is about; `text` has their words.
- `facts`, any JSON, not always: What was measured of it: its size in metres, triangles, named parts and points.
- `sliders`, a list of a made slider, not always: The recipe's controls.
  - `name`, text: Its name in the recipe.
  - `value`, any JSON: Where the recipe starts it.
  - `min`, a number, not always: Its least value.
  - `max`, a number, not always: Its most value.
  - `step`, a number, not always: The step it moves by.
  - `label`, text, not always: The name people see.
- `values`, any JSON, not always: The values it was made with.
- `seed`, a whole number, not always: The seed it was made with.
- `add`, any JSON, not always: The one edit that adds it to the game: put it in `apply_game_edits`'s list, unchanged.
