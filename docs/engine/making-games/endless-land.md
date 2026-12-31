---
title: "Endless land"
description: "Some worlds have no edge: the ground keeps going wherever players walk, drive or fly."
part: "making-games"
slug: "making-games/endless-land"
order: 174
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Endless land

Some worlds have no edge: the ground keeps going wherever players walk, drive or fly. This guide shows how to make that ground from one plane's recipe, so each new piece matches the last. Read it when a game's land should never run out.

Endless land: ground with no edge, wherever players go: a flight over land that never ends, a drive one way for half an hour or more, a world to wander that is new past every hill. Make it with one plane object, never with script meshes or a few shapes moved round the player: its `shape` plane, nothing in its `height_map` slot, and a `land` recipe. The land is drawn out to the plane's `land_reach`, and everything that stands, drives or lands on it finds it solid. The land is the engine's own ground: it collides, its ground types grip tyres as a terrain's do, and the plane's `decoration`, `ground_cover` and `scenery` grow grass and place trees and rocks everywhere, each place its own way. The recipe and the game's seed make the same land on every machine, so it saves, rolls back, replays and plays online with nothing in scripts; another seed (the world's `seed`, or `seed` in the recipe) makes other land.

This is skill, not finished land: choose every shape, number and ground type for the game in front of you, and never carry one land's recipe to another. Start from what the player sees from where they go. Shapes add together in the order given, each a kind (hills, mountains, dunes, plains, or noise with its own octaves and roughness), its height in metres and its size, how wide its bumps are in metres: the biggest first, what shows on the horizon, then the shapes the player travels through, then small ones for the ground underfoot. Sizes set the scale: a glider high up crosses bumps a few hundred metres wide in seconds, while a walker needs bumps of tens of metres to feel the ground change. `warp` bends the shapes so ridges and coasts wander rather than run in lines, `terraces` steps them as mesas or paddy fields, `flat` levels a ring round the plane's place where players start, at a height you give, so no start is on a slope, and `base` raises or lowers it all. Heights are metres above the plane. For islands, a coast or lakes in the hollows, give the scene one water object set to `ocean` at the sea's height: an ocean reaches the horizon wherever the camera goes and floats things anywhere on it, so `base` set below it leaves only the hills standing out of the sea. Ground types come after the shapes, the first that fits a place winning: a terrain material with any of above and below (metres) and steeper and flatter (degrees), and one with none last for the rest; without any, steep ground is rock, the tops snow, the lowest ground sand and the rest grass. read_game with `find` naming `land` gives every word. Look at it from the player's height and from the air, and fly or drive across it before keeping it.

Cost: smaller `land_spacing` (2 unless set) gives finer, costlier land. Keep `land_reach` as short as the game's view allows, about 1 to 2 km for a drive or a walk and more for a high flight, and let the world's fog hide where it ends. In a browser, far land can take longer to appear, so keep it shorter there. A long script ray or sweep across the land costs more the longer it is, and a recipe with more shapes and octaves costs more, so keep far rays to the sight lines the game needs. Measure a run that goes a long way in one direction with measure_game_frames (`measure_only_edits` setting the plane's `land_reach` shorter, and `with_and_without`), and keep the frame within its budget; the `streaming` guide lists both settings with what they trade.

Distance: keep play within about 100 km of the plane's place, as a half-hour drive or glide one way is; beyond it close-up cameras and contacts may shake. A game that goes further must bring its players back round the start in its own rules.

What it doesn't do yet: it can't be dug or sculpted, its trees and rocks are not solid, and AI walking maps and roads don't cover it. Pictures, films and the Studio's views show it round their own camera.
