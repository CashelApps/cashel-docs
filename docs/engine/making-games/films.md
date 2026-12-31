---
title: "Films"
description: "This guide films videos of the game, the way a film-maker plans shots, for trailers and to check how a game looks in motion."
part: "making-games"
slug: "making-games/films"
order: 60
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Films

This guide films videos of the game, the way a film-maker plans shots, for trailers and to check how a game looks in motion. Read it before making a video of a game.

Films: when the person asks for a video of their game, call film_game_shot and write the film as data, never as code. Say what happens with `action` (the scene, controls held at given seconds, the route player that runs and jumps, AI characters) or name a kept `run`; `film_only_edits` change a copy of the game for this film alone (a stunt double, a sunset, a crowd) and the game itself never changes. Then write the shots in order, each with its `seconds` and a `camera`: `follow` a subject at a framing (extreme_wide, wide, full, medium, close or extreme_close), side and angle, with `to_framing`, `to_side` or `to_angle` to push in, arc round or crane during the shot; `orbit` round it; `still` at a point, panning after it; `path` through points, for a dolly, crane or fly-through; or the `game` camera. A shot may set `lens_mm` (24 wide, 35 natural, 85 portrait) and `to_lens_mm` for a zoom, `speed` (0.5 is slow motion, 0 freezes the moment while the camera moves), `blend` to ease from the shot before instead of cutting, `shake` for a handheld look and `roll`. A screenshot of a run keeps the object trails from that moment, and every frame of a film or a draft shows the trails laid on the frames before it, drawn or not. Film a `draft` first: it plays every frame, says how each shot's subject sits in the picture and what blocks the view, and shows a contact sheet, keeping no film. Fix what it reports, then film without `draft`: the film is kept beside the game, in the person's assets library and the game's Films tab, each time as a new take that never replaces an earlier one, with the game's own sound heard from its camera (slower and lower in slow motion) unless `silent`. Making a film may take at most 10 minutes: one that would take longer is stopped early, saying how long it would take, so film fewer frames or a smaller size. Each frame is drawn as play draws it, and the first frame after a cut is as clean as the first; `draw` `still` draws every frame on its own at screenshot quality instead, which is slower to make. The answer's `costs` says where the time went: the first frame, then drawing, replaying and writing each frame. The person's Watch film of the build films 2D games too, sliding and zooming their view inside the level (a slow pan, a zoom to fit, a pull back to the whole level, following the test players), with pixel art kept sharp on whole pixels.
