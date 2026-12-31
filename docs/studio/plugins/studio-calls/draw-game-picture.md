---
title: "draw_game_picture"
description: "Draws a flat picture from the plugin's own recipe, on this device, as the assistant's draw_game_picture does: {asset = \"oar-icon\", name = \"Oar\", recipe = ICON, values = {size = 256}}, where recipe is a module that draws with cashel/draw and returns a Canvas, Sheet or Tileset: an icon, a sprite…"
part: "plugins"
slug: "plugins/studio-calls/draw-game-picture"
order: 61
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# draw_game_picture

Draws a flat picture from the plugin's own recipe, on this device, as the assistant's `draw_game_picture` does: `{asset = "oar-icon", name = "Oar", recipe = ICON, values = {size = 256}}`, where `recipe` is a module that draws with `cashel/draw` and returns a `Canvas`, `Sheet` or `Tileset`: an icon, a sprite, a sheet of frames, a tile set. When `made`, it is kept beside the game and `add` holds the edits that put it in. A recipe is JavaScript. It counts as a play, and the person can carry on with the game meanwhile.

Needs `reaches.makes_assets`. Since version 17.

Takes:

- `asset` (string, required): The id the picture gets in the game, such as `knight_walk`: at most 56 characters, so its normal map's id (`knight_walk-normals`) fits.
- `name` (string or null): The name people see, such as "Knight walking"; the picture's own or the id if absent.
- `recipe` (string or null): The recipe: an ES module that imports from `cashel/draw` (`Canvas`, `Sheet`, `Tileset`, `Sketch`, `Field`, `picture`, `artSheet`), may export `params` as for a model, and exports a default `build(params)` that returns the drawing, or `{ picture, normals }`.
- `run_seconds` (integer or null): This run's time limit in seconds: at most 10, which it is when left out, and never past what the plugin's own run has left.
- `seed` (integer or null): The seed all randomness comes from; 0 if absent, or the picture's own seed when drawing it again.
- `uses` (array or null): Up to 8 of the game's own pictures the recipe reads, by asset id: `picture('knight_walk')` opens a copy as a canvas.
- `values` (object): Values for a JavaScript recipe's sliders by name; the rest keep the recipe's own values, or the picture's when drawing it again.

Answers `DrawGamePictureAnswer` in each compiled helper:

- `text`: its words.
- `asset`, text: The picture's asset id.
- `made`, true or false: Whether the recipe ran and made it. When it didn't, `problem` says why.
- `problem`, text, not always: Why nothing was made, when nothing was.
- `name`, text, not always: The name people see.
- `picture`, any JSON, not always: Its size, and its frames or tiles when it is a sheet of them.
- `normals`, text, not always: Its normal map's asset id, when the recipe drew one.
- `sliders`, a list of a made slider, not always: The recipe's sliders.
  - `name`, text: Its name in the recipe.
  - `value`, any JSON: Where the recipe starts it.
  - `min`, a number, not always: Its least value.
  - `max`, a number, not always: Its most value.
  - `step`, a number, not always: The step it moves by.
  - `label`, text, not always: The name people see.
- `values`, any JSON, not always: The values it was made with.
- `seed`, a whole number, not always: The seed it was made with.
- `add`, a list of any JSON, not always: The edits that add it to the game: join them to `apply_game_edits`'s list, unchanged.
