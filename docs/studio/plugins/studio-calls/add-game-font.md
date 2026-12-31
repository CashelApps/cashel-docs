---
title: "add_game_font"
description: "Gets a font for the game's screens, as the assistant's add_game_font does."
part: "plugins"
slug: "plugins/studio-calls/add-game-font"
order: 63
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# add_game_font

Gets a font for the game's screens, as the assistant's `add_game_font` does. A game that holds no font shows no words on its screens, so a plugin that adds a screen adds one: `{family = "Fredoka"}` fetches a family of the open-licence library by its name, regular and bold, with its licence, and `{description = "font \"Blocky\"\ngrid 5 7\n..."}` draws a pixel font of the plugin's own, with no internet. When `made`, it is kept beside the game and `add` holds the edits that put it in; a screen then names `family` in its `font-family`. A family that can't be fetched, as with no internet, answers `made` false with the `problem`, so the run can draw one instead. A run asks for at most 4, which aren't plays, and the person can carry on with the game meanwhile.

Needs `reaches.makes_assets`. Since version 17.

Takes:

- `description` (string or null): A font you draw, as a made-font description: `font "Name"` first (the name screens give `font-family`), then `grid <w> <h>`, then each character as `glyph <c>` followed by its pixel rows of `#` and `.` from the top down, each exactly the grid's width, or by `path` outlines on the grid (M, L, Q and Z, y down).
- `family` (string or null): A family from the open-licence library by its name, as find_game_fonts lists it, such as `Press Start 2P`.

Answers `AddGameFontAnswer` in each compiled helper:

- `text`: its words.
- `family`, text: The family's name, for a screen's `font-family`.
- `made`, true or false: Whether the font is ready. When a family couldn't be fetched, `problem` says why.
- `problem`, text, not always: Why nothing was made, when nothing was.
- `add`, a list of any JSON, not always: The edits that add its files to the game: join them to `apply_game_edits`'s list, unchanged. Empty when the game already holds it.
