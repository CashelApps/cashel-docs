---
title: "check_game_picture"
description: "Watches a moment of the game frame to frame for the glitches no single picture shows, drawn as the game window draws it at its quality level: broken light (NaN or negative light, which shows as black or white squares), flicker (pixels fizzing back and forth once the picture should have settled)…"
part: "plugins"
slug: "plugins/studio-calls/check-game-picture"
order: 29
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# check_game_picture

Watches a moment of the game frame to frame for the glitches no single picture shows, drawn as the game window draws it at its quality level: broken light (NaN or negative light, which shows as black or white squares), flicker (pixels fizzing back and forth once the picture should have settled), fighting surfaces (two faces in one place whose pixels swap or speckle), light that pops (a step in brightness that stays, named with what was being drawn that frame), fireflies (a lone pixel far too bright for one frame), drifting light (still getting darker or brighter) and an object drawn only as its shadow (in view with nothing in front of it, its shadow drawn and none of it). Each finding names what shows it, how big it is, how it was measured and whose change fixes it: two placed objects fighting are the game's to fix (move one a few centimetres proud of the other), and so is a surface whose own shader's lines shimmer finer than a pixel (fade them by `fwidth`); for an engine finding, tell the person what the finding says. It also gives the frame report's advice on how the game looks (a tone curve that changes a cartoon game's colours, flat light washing out bounced light, bloom over everything and the like), in words and as `look_advice`, so the look can be put right before measuring frames. The moment is held still, clock and all, unless `clock_runs` keeps a 3D world's clock going with the camera still, when clouds, water, plants and animation move and are named as moving, not as glitches. A change seen through water, particles, smoke or rain can't be pinned on one object, so it is said to be unsure, never guessed. Its models are drawn as the window draws them, simpler far away (`drawn_by_distance`). It takes a few seconds, sometimes longer, and changes nothing: after a change to the look, lighting, materials or what overlaps, run it in the background and keep working. Like take_game_screenshot, it draws the full look, which a browser may not.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `at_second` (number or null): The moment in the run, in seconds; its end if absent.
- `clock_runs` (boolean): Keep a 3D world's clock running while the camera holds still: clouds, water, plants and animation move, and are named as moving, not as glitches.
- `frames` (integer or null): How many frames to watch once the picture settles: 8 to 60, 24 if absent.
- `quality`: The quality level to draw at; the world's own `quality` if absent, and this computer's level where that is `auto`, as the game window draws.
- `run` (string or null): A playtest run whose moment to check; the game as it starts now if absent.
- `scene` (string or null): The scene, when checking the game as it starts; the one it starts in if absent.

Answers `CheckGamePictureAnswer` in each compiled helper:

- `text`: its words.
- `frames`, a whole number: How many frames it looked at.
- `size`, a list of a whole number: Their size, in pixels.
- `change`, any JSON: How much the picture changed between frames.
- `findings`, a list of any JSON: What it found.
- `tier`, text: The look it drew with.
- `clock_runs`, true or false: Whether the game's clock ran.
- `steady`, true or false: Whether the picture was steady.
