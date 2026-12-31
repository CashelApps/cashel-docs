---
title: "make_game_material"
description: "Makes a material and its pictures from the plugin's own recipe, on this device, as the assistant's make_game_material does: {material = \"wet-rope\", name = \"Wet rope\", recipe = ROPE, values = {wear = 0.4}}, where recipe returns a THREE.MeshStandardMaterial drawn with cashel/model."
part: "plugins"
slug: "plugins/studio-calls/make-game-material"
order: 62
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# make_game_material

Makes a material and its pictures from the plugin's own recipe, on this device, as the assistant's `make_game_material` does: `{material = "wet-rope", name = "Wet rope", recipe = ROPE, values = {wear = 0.4}}`, where `recipe` returns a `THREE.MeshStandardMaterial` drawn with `cashel/model`. When `accepted`, it is kept beside the game and `add` holds the edits that put it in; an object's `material` setting then names it. A recipe is JavaScript. It counts as a play, and the person can carry on with the game meanwhile.

Needs `reaches.makes_assets`. Since version 17.

Takes:

- `material` (string, required): The id the material gets in the game, such as `oak_planks`: at most 56 characters, so its pictures' ids (`oak_planks-colour`, `oak_planks-normal`, `oak_planks-surface`, `oak_planks-glow`) fit.
- `name` (string or null): The name people see, such as "Oak planks"; the id if absent.
- `picture_seed` (integer or null): A variant of its pictures: drawn again from their picture recipe with this seed, and still tiling.
- `recipe` (string or null): The recipe: an ES module that imports `three` (and `cashel/model` for `Field`, `texture` and the seed's randomness), exports `params` as for a model, and exports a default `build(params)` that returns a `THREE.MeshStandardMaterial` (or `{ material }`) whose `map`, `normalMap`, `roughnessMap`, `metalnessMap` and `emissiveMap` are textures drawn in code.
- `run_seconds` (integer or null): This run's time limit in seconds: at most 10, which it is when left out, and never past what the plugin's own run has left.
- `seed` (integer or null): The seed all randomness comes from; 0 if absent, or the material's own seed when running its recipe again.
- `values` (object): Values for the recipe's sliders by name; the rest keep the recipe's own values, or the material's when running its recipe again.

Answers `MakeGameMaterialAnswer` in each compiled helper:

- `text`: its words.
- `material`, text: The material's id.
- `made`, true or false: Whether the recipe ran and made it. When it didn't, `problem` says why.
- `problem`, text, not always: Why nothing was made, when nothing was.
- `name`, text, not always: The name people see.
- `accepted`, true or false, not always: Whether it passed its check and was kept. Only then is there an `add`.
- `findings`, a list of any JSON, not always: What its check found; `text` has their words.
- `maps`, a list of text, not always: Its pictures, in words.
- `sliders`, a list of a made slider, not always: The recipe's sliders.
  - `name`, text: Its name in the recipe.
  - `value`, any JSON: Where the recipe starts it.
  - `min`, a number, not always: Its least value.
  - `max`, a number, not always: Its most value.
  - `step`, a number, not always: The step it moves by.
  - `label`, text, not always: The name people see.
- `values`, any JSON, not always: The values it was made with.
- `seed`, a whole number, not always: The seed it was made with.
- `add`, a list of any JSON, not always: The edits that add its pictures and then the material: join them to `apply_game_edits`'s list, unchanged but for its name and `studs_per_tile`.
