---
title: "Crowds"
description: "This guide fills a place with people: shoppers on the pavements, a market, a stand of fans, a parade."
part: "making-games"
slug: "making-games/crowds"
order: 183
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Crowds

This guide fills a place with people: shoppers on the pavements, a market, a stand of fans, a parade. They keep daily hours, wait at crossings and react to what happens, and scripts can tell them to cheer, gather or run. Read it whenever a street, a square or a stadium should look busy.

Crowds: people who fill a place without being anybody in particular: shoppers on the pavements, a market, fans in a stand, a parade, a queue. One object with a few settings is a whole crowd of up to 20,000, in 3D games and in 2D ones (the last part of this guide).

## Which kind of person

- **Nobody needs to know them:** a crowd, this guide. They walk, wait at crossings, sit, cheer, run away and keep hours, and nobody can bump into, hit, sell to or talk to one.
- **Somebody the player deals with:** an AI character with a day of their own (the `living routines` and `ai players` guides). A few dozen, each written by you.
- Most places want both: a crowd for the street and three or four real characters in it. A script can also turn the nearest of a crowd into real characters beside a player (below).

## A place

Add an object where the place is and set `crowd` on it. Its people are `crowd_people` at most, drawn as the templates in `crowd_looks`.

- **`streets`:** the pavements of the scene's roads and its footpaths (the `roads` guide), with people crossing where the lights let them. It fills every pavement, or those inside `crowd_size` round the object.
- **`area`:** an open place `crowd_size` big round the object: a market, a square, a park, a beach. `crowd_standing` is the share who stand about in groups. It keeps to the ground people can walk on and out of buildings, so put it on the floor.
- **`route`:** a line to walk. Give it children with `crowd` `point`, in order. `crowd_loop` on is a parade, a race or a queue that goes round; off, people walk it both ways. `crowd_width` is how wide a strip they take.
- **`stand`:** rows of people looking along the object's own -z from its front row. `crowd_size` (40, 12, 25) is a steep bank of seats and (20, 0, 10) is an audience on level ground. `crowd_loose` 1 is a crowd on its feet before a stage.
- **`stop`:** a stall, a busker or a shop window. Some of those who pass (`crowd_share`) stop for a while and do its `crowd_act`. Put it on the stall itself, inside an area or beside a street.

`{"edits": [{"edit": "create_object", "object": "market", "name": "Market crowd", "parent": {"scene": "main"}}, {"edit": "set_setting", "target": {"on": "object", "object": "market", "key": "crowd"}, "value": {"text": "area"}}, {"edit": "set_setting", "target": {"on": "object", "object": "market", "key": "crowd_size"}, "value": {"vector3": [30, 0, 20]}}, {"edit": "set_setting", "target": {"on": "object", "object": "market", "key": "crowd_people"}, "value": {"int": 90}}, {"edit": "set_setting", "target": {"on": "object", "object": "market", "key": "crowd_looks"}, "value": {"text": "woman 3, man 3, child 1"}}]}`

How many: a busy pavement has one person for every 3 to 4 metres of it, a market one for every 6 or 7 square metres, a packed square one for every 2, a stand one for each 0.6 metres of each row. A small busy square looks better than a big sparse one. A place with too little room holds as many as fit, and read_game says how many that is.

## Who is in it

`crowd_looks` names templates (the `templates` guide), each with its share. Make them for this game, in its style: four to six different people, or two whose `character_variety` makes many. `crowd_tints` colours a club's fans, and `crowd_sizes` makes some taller.

Animations are found by their words. `crowd_clips` says which is which when the names don't: `idle Idle/LookAround, walk Walking, run Running, sit SitIdle, cheer Cheer`. A figure of plain shapes with no bones bobs as it walks, which suits low-poly and toy games.

## The day

`crowd_hours` is how much of the crowd is about at each hour of the world's clock: `6 0, 9 0.8, 13 1, 18 0.9, 23 0.1`. People come and go one by one. Give a market, a commute and a night street different hours, and a town feels alive with no script. Turn the clock with the world's `clock_time` and `day_length`.

`crowd_paint` says where a place is thick and where it is empty: `12 -4 8 0.7; 30 10 5 -1` is a dab at x 12, z -4, reaching 8 metres round it, busier by 0.7, and one nobody goes to. Paint the front of a stage, the shady side of a street, the doors of a station.

## What they do about it

- **A loud noise** (a gunshot, a blast, an object with the `noise` behaviour) already reaches them. `crowd_on_noise` is `look`, `gather` or `flee`.
- **`crowd_watches`** names an object everybody turns to face: a ball, a singer, the leader of a race.
- **They step aside** for players, characters and vehicles, unless `crowd_gives_way` is off.
- **A script** tells them the rest. `game.crowd_tell(does, crowd, x, y, z, reach, seconds, spreads)`: `does` is `flee`, `gather`, `calm`, or any word of the game's own that `crowd_clips` gives an animation (`cheer`, `wave`, `duck`, `dance`). With no `crowd` it tells them all, and with no place everyone in it. `spreads` is how many metres a second the news travels, so a cheer rolls round a stadium. `calm` ends it, and they go back to what they were at.
- `game.crowd_fill(share, crowd)` has only that share about, whatever the hour, and `game.crowd_fill(nil, crowd)` gives the crowd back to its hours.
- `game.crowd_count(crowd, x, y, z, reach)` returns how many are there and how many the crowd could have: enough for a busker's takings or how loud a stand is.

## When one of them must be real

`game.crowd_near(x, y, z, reach, crowd)` returns the crowd, the person and where they stand. `game.crowd_person(crowd, person)` returns their place, facing, what they are doing (`idle`, `walk`, `run`, also while they flee, or a word of the crowd's own), look, size and colour. So a script can copy a template with a body there, then `game.crowd_hide(crowd, person)` while it plays, and `game.crowd_hide(crowd, person, true)` once it is gone. Do that for a pickpocket's mark, a witness or a fan who runs onto the pitch, not for the whole street: each real one costs what any character does. Asking who is near costs more the more people are there, so in a packed crowd ask for one player a tick, never for every player in one call: online a call may do far less than in a game played alone.

## Proving it

1. Read the game: read_game names a crowd nobody is in, a template it can't find, a street crowd with no pavement and a place with too little room.
2. Look from a player's height, not only from above, and at the hours you gave it: set `clock_time` and take a picture at noon and at night.
3. In a test, wait a second, then check `game.crowd_count`. Raise the event a crowd answers and check what `game.crowd_person` says somebody is doing.
4. A big crowd costs most when each of its people has many triangles. `/tune` tries how many people are drawn and how far off, and the `tune` guide says what each trades.
5. With an orthographic camera, while another camera's view is on a screen in the world, or in a browser without WebGPU, about 800 people show at once at the most, 250 in a browser. Give such a game smaller crowds. The same goes for a kind of person mostly in a toon, flat-shaded, glowing or see-through material: give a crowd that must fill a stadium plain lit materials.

## In a 2D game

All of the above holds, in tiles and drawn as sprites. `crowd_size` and `crowd_paint` are across and up the picture, and a script passes 0 for `z`.

- **Seen from above** (the world's `gravity` is (0, 0), or the scene has roads): every kind of place works. A stand and a stop face down the picture unless turned, and a stand's rows go up it. People pass behind and before the players and solid things on their layer.
- **Seen from the side** (any other gravity): people keep to the tops of solid things that stand still. Make a street an `area` as long as the street and about 3 high, or a `route`; there are no `streets`. A `stop` is the shop or stall they stand in front of.
- **Pictures:** each template in `crowd_looks` is a sprite sheet (the `drawing pictures` guide) whose `sprite_animations` are named for what they show and which way: `walk_side`, `walk_up`, `walk_down`, `idle_down` (or left and right, front and back). Each person plays the one for the way they go, and a missing side is the other mirrored. One `walk` drawn facing right is enough for a street seen from the side. For people drawn from straight above, `crowd_turns` says which way the picture faces (`up`, say), and it turns whole. A sprite with no animations bobs along.
- Put the templates on the players' `layer`.
- `crowd_hours` goes by the world's `clock_time` and `day_length` here too. A 2D game has no sun, so change `ambient_colour` for the night.

`{"edits": [{"edit": "create_object", "object": "shoppers", "name": "Shoppers", "parent": {"scene": "main"}}, {"edit": "set_setting", "target": {"on": "object", "object": "shoppers", "key": "crowd"}, "value": {"text": "area"}}, {"edit": "set_setting", "target": {"on": "object", "object": "shoppers", "key": "crowd_size"}, "value": {"vector": [24, 14]}}, {"edit": "set_setting", "target": {"on": "object", "object": "shoppers", "key": "crowd_people"}, "value": {"int": 60}}, {"edit": "set_setting", "target": {"on": "object", "object": "shoppers", "key": "crowd_looks"}, "value": {"text": "woman 3, man 3, child 1"}}]}`

A crowd plays the same for everyone in an online game and in a replay, and a save keeps what it was told. A world saved to be opened another day keeps its crowds and forgets what they were told, so a script says it again.

A worked example: a rule's script for a match and its stand, the calls in use, not a match to copy.

```luau scripts/match.luau
-- A match and its crowd: the stand fills before kick-off, cheers a goal
-- and clears out from round a flare.
local KICK_OFF = 60 -- seconds until the match starts

function on_tick(dt)
	if game.tick() % 30 == 0 then
		local full = math.min(1, game.time() / KICK_OFF)
		game.crowd_fill(0.2 + 0.8 * full, game.find("stand"))
	end
end

function on_event(name, source, target)
	if name == "goal" then
		game.crowd_tell("cheer", game.find("stand"))
	elseif name == "flare_lands" and target then
		local x, y, z = game.position_xyz(target)
		game.crowd_tell("flee", nil, x, y, z, 12, 10)
	end
end
```
