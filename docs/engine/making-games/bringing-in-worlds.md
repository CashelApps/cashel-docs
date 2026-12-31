---
title: "Bringing in worlds"
description: "This guide brings a whole 3D world in one file, such as one an AI service made, into a 3D game as ground to walk on and separate things to move."
part: "making-games"
slug: "making-games/bringing-in-worlds"
order: 152
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Bringing in worlds

This guide brings a whole 3D world in one file, such as one an AI service made, into a 3D game as ground to walk on and separate things to move. Read it when the builder has a place as a 3D file, or wants something taken out of a model.

Bringing in worlds: a whole 3D place in one file (a world an AI service made, a scan, a level or a city from another program) brought into a 3D game as ground people walk on, buildings, and separate things to move, copy, retexture and delete. It all happens on this computer: nothing is sent away.

Which guide: this one when the person has the place as a 3D file. With only a picture of it, read `scene from a picture`. For a real town or landscape by its name, read `real places`. For one thing, such as a chair or a car, import_files alone does it. Never send the person to a service or a ready-made world they didn't ask for: a place they only describe is one you build.

1. Look: import_files with `check_only` says whether the file looks like a whole place, how big it is and how many separate things it found.
2. Ask, in one question: whether they want a place or one model (one model suits a far backdrop nobody walks in); how big it really is, when the size it gives looks wrong; and, when an AI service made it, which one, on which plan, and whether that plan's terms allow a game that is sold.
3. Bring it in, inside a started request: import_files with `bring_as` `place`. Give `real_size` when they know one size: `{"of": "door", "side": "height", "metres": 2}` for a part the file names, or `{"metres": 120}` for its longest side. Give what they said about who made it as `made_with`: `may_sell` false keeps it for testing only, and leaving it out leaves the question open until they publish.
4. Read the answer. The place is one group named after the file, standing where its own numbers put it, or in the middle of the scene when those are far off: move, turn or scale the group for all of it. In it are the ground in pieces, each building, and each thing as an object of its own with a plain name, still and solid. Things that match share one model, so changing that model changes them all. One undo takes the whole place out again.
5. Look at it with take_game_screenshot, from above and from a person's height, and set the names right: `thing 12` that is plainly a barrel is renamed, so you and the person can both speak of it.
6. Settle what it was unsure of: `unsure` lists things that may still be part of the ground, with where they are and how big. For each one the person would want to pick up, call split_game_model with `object` the group and `take_out` its `at` and a `name`. Leave a rock or a kerb nobody will move.
7. Read what the walkers found, which the answer ends with: ground people fall through, a doorway that is blocked, a wall nobody can see. Fix each as it says, then run check_walking with `object` the group until it finds nothing that matters.
8. Match the light: with `painted_sun`, its colours have sunlight and shadow painted in. Set the world's `sun_elevation` and `sun_azimuth` to those numbers so both agree, and tell the person that a painted shadow stays on the ground when its thing moves.
9. Make it a game: turn loose things that should fall or be carried into moving bodies, hang doors that open, and add sounds, lamps and people. Things come in still, so nothing falls over on the first tick.

Take apart by hand: split_game_model works on any model without bones or animations that stands in the game, whoever made it. `take_out` finds the thing at a point by its shape. Use the place of a mark the person made on the picture as the point. When it takes too much or too little, undo, and give a `size` too: everything in that box, with the point in its middle, is taken. `join` makes several objects one, for a table whose legs came in as separate things. The new models are by the same maker. A licence the Studio knows stays on them, a limit to testing always does, and any other licence the person declares again before publishing.

Big places: a file past what one model may hold comes in as several pieces of ground, and a building stays whole where it fits. The person needs no steps for it.

Limits: a cloud of points or splats (`.ply`, `.splat`, `.spz`) has no surfaces, so ask for a mesh export, a GLB. One picture painted over everything hides what is a thing and what is ground, so one that lies flat or runs into others can stay in the ground until you take it out by hand. Only what was made is there: the back of a thing the file never had is an open side. A model with bones or animations comes in as one model. A place comes into a 3D game only, one at a time, and into a game rather than the assets library.
