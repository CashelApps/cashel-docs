---
title: "Rigged characters"
description: "This guide brings in a character that Meshy, Tripo, Mixamo or another maker rigged and animated, and makes its moves play in the game: its own moves, moves made for other bodies and Cashel's own."
part: "making-games"
slug: "making-games/rigged-characters"
order: 182
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Rigged characters

This guide brings in a character that Meshy, Tripo, Mixamo or another maker rigged and animated, and makes its moves play in the game: its own moves, moves made for other bodies and Cashel's own. Read it before using a rigged character made outside the Studio.

Rigged characters: a person, animal or monster that a maker such as Meshy, Tripo, Mixamo, Uthana or Cartwheel put on a skeleton, often with moves. The engine plays it as it plays its own characters, with nothing renamed or fixed by hand. A still model from a maker (a prop, a building) needs none of this: import_files, then bind_asset.

What to ask the maker for: a GLB (binary glTF) or an FBX, as Mixamo gives, holding the mesh, its skeleton and its moves, the body standing in a T-pose or an A-pose. A USD model (`.usdz`, `.usd`, `.usda` or `.usdc`) works too. Its moves may be in the same file or each in a file of its own: Mixamo's `Without Skin` FBX and a motion capture's `.bvh` come in as their skeleton drawn as plain bones, only to take the moves from. A maker that only rigs gives a body that stands still: its moves then come from an animation maker, or from Cashel's own move maker below.

Bringing it in: import_files brings in a file the person has. A maker's download (a GLB when the maker offers one) is offered to the person first: follow import_files' own steps for it, which use `check_only` and `download_from`, and bring it in once they approve it. Bring in each move's file the same way. Then bind_asset the model to the character's `model`, and look at it with open_focus_viewer `animation`, which lists its parts and clips. Its notes name any bone or point it lacks and any next step: the `finished models` guide says which matter.

Its own moves: the engine plays a model's clips by their roles (idle, walk, run, jump and the others the `player characters` guide lists). A maker names them its own way, such as `Walking`, so set the object's `clip_roles`, such as `{"walk":"Walking","idle":"Idle"}`, rather than renaming anything. A role may also name one of the game's keyframe clips.

Moves from another file or another body: fit_game_animation makes a clip into one for this character. Give `from_model` the model the clip came with (a move's own file, an animation maker's figure or another character), `clip` its name, `to_model` this character's model and `name` the new clip, and `loops` true for an idle, a walk or a run, as a model's own clip otherwise plays once. It writes `animations/<name>.json`, matching bones by their names across the makers' skeletons (Mixamo's `mixamorig:` names, Meshy's, Tripo's, Character Creator's, VRoid's `J_Bip_` names and plain ones such as `thigh_L`), turning a T-pose clip onto an A-pose body and keeping planted feet planted. Its answer's `baked` says how far the clip's topmost part travels (`travel_metres`), whether its ends meet so it can loop (`ends_meet`), and what a clip can't carry: moving parts past 64 (`left_out` names the ones left out), and a face's shape keys.

Walks and runs in place: the game moves a character itself, so a walk that travels forward would stride ahead of its body and jump back each time round. make_motion_set makes a character's whole set of moves, and its `brought` puts a clip in place of a take, such as `{"walk":"Walking","run":"hero_run"}` (the model's own clip or one fitted to it): each is taken in place, its loop closed, its footfalls marked and its speed measured, so it plays faster or slower to the character's speed with no sliding feet. Its other takes (an idle, starts, stops, turns, a jump and landings) are made by Cashel's move maker on the same skeleton, and `object` points the character's object at the set in the same change.

Cashel's own moves on a maker's body: make_motion_set with nothing brought makes every take on the maker's skeleton, so a body a maker only rigged gets walks, runs, starts, stops, turns, jumps and landings, and crouching, swimming or climbing when asked, on two legs or four. The maker's moves and Cashel's mix in one set.

Everything else that moves a body finds a maker's bones by their names the same way: feet on slopes and steps, looking and aiming, holding things and climbing. A hand with no finger bones, as Meshy's, holds things as its clips pose it, without closing round them. Before saying it works, watch each clip with open_focus_viewer `animation`, then playtest the character walking, running, turning, jumping and landing.
