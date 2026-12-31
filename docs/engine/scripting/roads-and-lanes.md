---
title: "Roads and lanes"
description: "These calls find the lanes of the game's roads, follow them ahead and read their traffic lights."
part: "scripting"
slug: "scripting/roads-and-lanes"
order: 24
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Roads and lanes

These calls find the lanes of the game's roads, follow them ahead and read their traffic lights. They also find the buildings that road networks place, and turn one into a building of the game's own. Use them for traffic, AI drivers and towns a player can enter.

## `game.lane_at(x, y, z, [dx], [dy], [dz], [reach], [uses])`

Finds the lane of the game's roads nearest a place: the lane, by its number, how far along it the place is and how far right of its middle, in metres, less than 0 on its left. It looks within `reach` metres across the ground, and no more than 5 metres above or below; given a heading, only at lanes running within 60° of it, so a car finds its own side of the road. `uses` keeps it to the lanes a kind of vehicle may take, as a car's `driver_lanes` names them. Nil when no lane is near, and in a game with no roads. A lane's number, 1 for the first, is the same on every machine, and stays the same until a street a script laid, removed or changed opens: every rule hears `game_streets_opened` that tick, and a script that kept a lane's number asks again. In a flat game, x and y are across and up the screen and z is 0. It costs about 1.2 µs of work, 80 ns for each part of the roads it looks in and 30 ns for each piece of lane there: about 2.5 µs within 8 metres in a town.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer
- `dx` (number, optional): the way the lane should head, across; with `dy` and `dz`, or all three left out for any way
- `dy` (number, optional): the way the lane should head, up
- `dz` (number, optional): the way the lane should head, towards the viewer
- `reach` (number, optional): how far to look, more than 0 and at most 100 metres; 8 when left out
- `uses` (text, optional): the lanes the vehicle takes, its own kind first: `cars` when left out, `buses, cars`, `bikes` (cycle lanes, and car lanes where there are none) or `trams`

Returns `lane` (integer or nil): the lane's number, from 1; `along` (number or nil): how far along it the place is, metres; `across` (number or nil): how far right of its middle the place is, metres.

Stops with an error when it is called outside a hook, while the script loads; or a number is not a number, not finite or too large; or the reach is not more than 0 and at most 100 metres; or `uses` is not text naming cars, buses, bikes or trams.

Added in script API 86.

## `game.lane(lane)`

What a lane is: its id, as an AI driver's `lane` keeps it; its length; its speed limit, metres a second; its width; the ground under it, as an object's `surface` names it (nil for one with no name); what uses it, such as `cars` or `buses, bikes`; what its drivers do at its end, `priority`, `give_way` or `stop`; the lanes that may follow it, by number; and the id of the road that made it, nil for a lane placed by hand or a turn through a junction. It costs about 1.2 µs of work.

Takes:

- `lane` (integer): the lane's number, from 1

Returns `id` (text or nil): its id; `length` (number or nil): metres; `speed_limit` (number or nil): metres a second; `width` (number or nil): metres; `surface` (text or nil): the ground under it; `uses` (text or nil): what uses it; `control` (text or nil): `priority`, `give_way` or `stop` at its end; `next` (numbers or nil): the lanes that may follow it; `road` (text or nil): the id of the road that made it.

Stops with an error when it is called outside a hook, while the script loads; or the lane is not a whole number from 1 to the roads' lanes.

Added in script API 86.

## `game.lane_point(lane, along)`

The place a distance along a lane, down its middle, and the way the lane heads there, a unit length: what to draw a lane with, or where to put something on it. A distance before its start or past its end is kept to it. It costs about 0.5 µs of work.

Takes:

- `lane` (integer): the lane's number, from 1
- `along` (number): how far along it, metres

Returns `x` (number or nil): the place, across; `y` (number or nil): the place, up; `z` (number or nil): the place, towards the viewer; `dx` (number or nil): the way it heads, across; `dy` (number or nil): the way it heads, up; `dz` (number or nil): the way it heads, towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the lane is not a whole number from 1 to the roads' lanes; or the distance is not a number, not finite or too large.

Added in script API 86.

## `game.lane_ahead(lane, along, metres, [x], [y], [z], [uses])`

The way along the lanes ahead: from a distance along a lane, on for `metres` along the lanes after it, as points down their middle no more than a few metres apart, the lanes it runs along by number, and the lane it ends on and how far along. Given a place, at each fork it takes the way an AI driver of the vehicle `uses` names takes there, crossing onto the lane beside where drivers would; else it goes straight on, onto the lane that turns least. It stops early where the road ends. For a car's headlights, a guide line on the road or a racing line. It costs about 1 µs of work, 0.2 µs for each lane it runs along and 15 ns for each point, and with a place as much as `lane_route`. Nil when the work the call has left can't pay for it all, leaving what it didn't spend.

Takes:

- `lane` (integer): the lane's number, from 1
- `along` (number): how far along it to start, metres
- `metres` (number): how far to go, more than 0 and at most 2,000
- `x` (number, optional): a place to head for, across; with `y` and `z`, or all three left out to go straight on
- `y` (number, optional): the place to head for, up
- `z` (number, optional): the place to head for, towards the viewer
- `uses` (text, optional): the lanes the vehicle takes, its own kind first, as `lane_at` reads it; `cars` when left out

Returns `points` (points or nil): points down the lanes' middle, at most 1,024; `lanes` (numbers or nil): the lanes it runs along, in order; `end_lane` (integer or nil): the lane it ends on; `end_along` (number or nil): how far along that lane, metres.

Stops with an error when it is called outside a hook, while the script loads; or the lane is not a whole number from 1 to the roads' lanes; or a number is not a number, not finite or too large; or metres is not more than 0 and at most 2,000; or `uses` is not text naming cars, buses, bikes or trams.

Added in script API 86.

## `game.lane_route(lane, along, x, y, z, [uses])`

The way along the roads from a lane to a place, the way the game's AI drivers of the vehicle `uses` names would go there: along the lanes to where the roads come nearest the place, within 250 metres. It gives points down the lanes' middle (at most 1,024, evenly spread on a long way, the first and last among them), the lanes in order, by number, and how far it is along them, metres: a route to draw on a minimap, a sat-nav's next turn, or the distance left in a race. Nil when no lane is near the place, none leads there, or the way is too far for the work the call has left. It costs about 7 µs of work and 0.5 ns for each of the roads' lanes; 80 ns for each part of the roads near the place and 30 ns for each lane piece in them; 0.12 µs for each lane its search reads, and a long way with many forks reads more; 0.2 µs for each lane it runs along and 15 ns for each point. It stops before it would spend more than the call has left, giving nil and leaving the script a little work to carry on with. At 60 ticks a second one call may search about 800 lanes, enough to cross a town of a thousand lanes or so: in a bigger town a route across it is too far for any call, so keep routes to places nearer than that. Work a route out once and keep it, rather than every tick, from a rule or object of its own.

Takes:

- `lane` (integer): the lane's number, from 1
- `along` (number): how far along it to start, metres
- `x` (number): the place to go, across
- `y` (number): the place to go, up
- `z` (number): the place to go, towards the viewer
- `uses` (text, optional): the lanes the vehicle takes, its own kind first, as `lane_at` reads it; `cars` when left out

Returns `points` (points or nil): points down the lanes' middle, at most 1,024; `lanes` (numbers or nil): the lanes it runs along, in order; `length` (number or nil): how far it is along the lanes, metres.

Stops with an error when it is called outside a hook, while the script loads; or the lane is not a whole number from 1 to the roads' lanes; or a number is not a number, not finite or too large; or `uses` is not text naming cars, buses, bikes or trams.

Added in script API 86.

## `game.lane_light(lane)`

The traffic light a lane's stop line obeys this tick: `green`, `amber` or `red`, and the seconds until it changes, nil for a light that never does. Nil alone for a lane with no light. Every machine reads the same light on the same tick, as the AI drivers see it. It costs about 0.5 µs of work.

Takes:

- `lane` (integer): the lane's number, from 1

Returns `light` (text or nil): `green`, `amber` or `red`; `seconds` (number or nil): until it changes.

Stops with an error when it is called outside a hook, while the script loads; or the lane is not a whole number from 1 to the roads' lanes.

Added in script API 86.

## `game.find_buildings(x, y, z, radius)`

The buildings the game's recipes make near a place, as cheap stand-ins: every copy a road network's lots fill draw, and every building a building set or a lot made from its footprint, within `radius` metres across the ground (0 inside a footprint), nearest first and by name where distances tie, at most 64. It gives each one's stable name (`town.b1.3/building`, `way/123`), the same on every machine and through every rebuild, where it stands, and whether it is a copy, which `take_building` takes, rather than a building made from its footprint, which `own_building` gives an object. Buildings switched already, and those real in the game itself, are left out. It costs about 1.5 µs of work and 40 ns for each building it looks at.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer
- `radius` (number): how far to look, metres, above 0 and at most 128

Returns `names` (values): the buildings' names, nearest first; `places` (points): where each stands: a copy's foot, a building's middle on its ground floor; `copies` (values): for each, true for a copy and false for a building made from its footprint.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the radius is not above 0 and at most 128.

Added in script API 111.

## `game.take_building(name)`

Makes a copy a lot's fill draws real, by its name from `find_buildings`: its recipe draws and collides it no more, on every machine, saved and rolled back with the game, and it answers what it copies, where it stood, its turn and its scale, so the script makes an object of that kind there with `spawn_xyz` and `set_copy_size`, which plays like any other and counts towards the game's ceilings: a house a mission starts in. `give_building` gives it back. A building made from its footprint has no kind of its own: give it to an object with `own_building`. A copy switched already, or real in the game itself, answers nothing. A game keeps 16,384 buildings switched; past that it raises, as it does when the world has no room for another object of its kind now, keeping the building a stand-in. It costs about 4 µs of work. Switching one also costs the game's frame a little time.

Takes:

- `name` (text): the copy's name from `find_buildings`

Returns `kind` (kind or nil): the document object it copies; nothing when it isn't a stand-in now; `x` (number or nil): where its foot stood, across; `y` (number or nil): its foot's height; `z` (number or nil): its foot, towards the viewer; `qx` (number or nil): its turn, a unit quaternion's x; `qy` (number or nil): its turn's y; `qz` (number or nil): its turn's z; `qw` (number or nil): its turn's w; `sx` (number or nil): its scale across; `sy` (number or nil): its scale up; `sz` (number or nil): its scale towards the viewer.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text of 1 to 200 bytes; or it is made from its footprint, not a copy; or the game already keeps 16,384 buildings switched; or the world has no room for another of its kind now, so it stays a stand-in.

Added in script API 111.

## `game.own_building(name, object)`

Gives a building made from its footprint to an object, by its name from `find_buildings`: it stays drawn where its recipe makes it, and from now on it collides as that object, so rays, touches and the physics name the object, on every machine, saved and rolled back with the game. When the object leaves play, the building goes with it, until `give_building` gives it back. Each building needs an object of its own, which owns no roads: an object with no model and no collider of its own suits. A copy is taken with `take_building` instead. A building switched already, or real in the game itself, answers false. A game keeps 16,384 buildings switched; past that it raises. It costs about 2 µs of work. Switching one also costs the game's frame a little time.

Takes:

- `name` (text): the building's name from `find_buildings`
- `object` (object): the object to own it

Returns `owned` (boolean): whether the object owns it now: false when it wasn't a stand-in.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text of 1 to 200 bytes; or the object does not exist (see `exists`); or it is a copy, not made from its footprint; or the object owns a building or roads already; or the game already keeps 16,384 buildings switched.

Added in script API 111.

## `game.give_building(name)`

Gives a building a script took, owned or lost back to its recipe, which draws and collides it as a stand-in again, on every machine, saved and rolled back with the game. Delete the object made of a copy first: this leaves objects as they are. It costs as `own_building` does.

Takes:

- `name` (text): the building's name

Returns `given` (boolean): whether it was switched: false when it was a stand-in already.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text of 1 to 200 bytes.

Added in script API 111.

## `game.street_at(x, y, z)`

Finds the road at a place: its name, which `remove_street` and `change_street` take, and what it is there between the junctions on either side, so a game can light that stretch up under a pointer or price it. The place is on the road or at most 8 metres beside it, and no more than 4.5 metres above or below; where roads cross, the nearest answers. It answers with the streets as scripts last asked for them: one just removed is gone at once, and one just laid is there with `open` false until it is built. Nil when no road is there. It costs about 20 µs of work, and 10 ns for each change the running game has made to its streets.

Takes:

- `x` (number): the place, across
- `y` (number): the place, up
- `z` (number): the place, towards the viewer; 0 in a flat game

Returns `name` (text or nil): the road's name, or nil when none is there; `street_class` (text or nil): `"main"`, `"side"` or `"lane"` for a town's street, `"road"` for any other road; `length` (number or nil): how long the stretch between its junctions there is, metres; `width` (number or nil): how wide the road is there, kerbs and pavements too, metres; `open` (boolean or nil): whether it stands: false while it is being built; `points` (points or nil): points down the middle of that stretch, at most 64.

Stops with an error when it is called outside a hook, while the script loads; or a number is not a number, not finite or too large.

Added in script API 253.

## `game.plan_street(points, [settings])`

Answers whether `lay_street` could lay a street now, without laying it, for a preview that follows the player's pointer and a price shown before they pay. It takes what `lay_street` takes and answers how long the street would be and points down its middle, bends, bridges and all; or the word and the sentence `lay_street` would refuse with. It costs what `lay_street` costs.

Takes:

- `points` (numbers): the points it runs through from its start to its end, each point's three numbers in turn, metres: 2 to 64 points (Luau may hand a list of Vector3s, or of Vector2s in a flat game)
- `settings` (settings, optional): its settings: a table of them, or the same as JSON text

Returns `ok` (boolean): whether it could be laid; `length` (number): how long it would be, metres; 0 when it can't be laid; `points` (points): points down its middle from its start to its end, at most 64; none when it can't be laid; `code` (text or nil): one word for why not, for the script to tell it by: `points`, `nothing`, `short`, `long`, `sharp`, `close`, `along`, `itself`, `steep`, `water`, `closed`, `class`, `strips`, `none`, `unknown`, `roads`, `full` or `tangled`; nil when it can be done; `why` (text or nil): why not, in a sentence a player can read, naming the road in the way; nil when it can be done.

Stops with an error when it is called outside a hook, while the script loads; or the points are not a list of numbers, are not 2 to 64 points of three numbers, or a part of one is not a finite number from -1,000,000 to 1,000,000; or the settings are not a table or text, are longer than 4,096 bytes or not a JSON object, or one is unknown, of the wrong type or out of its range.

Added in script API 253.

## `game.lay_street(points, [settings])`

Lays a street while the game plays, as a city builder's player draws one. It runs through the points given, curving where they bend, on the ground unless `raised`. An end drawn on or beside a road joins it, a road it runs across gets a junction, a bend too tight to drive becomes a corner, and it bridges water it crosses. The street answers its name at once and opens a moment later, the same moment for every player: its surface, junctions and lanes, the town's blocks and lots cut again round it with their buildings, the ground shaped under it, and trees and grass out of its way. AI drivers and walkers use it from then on. Every rule hears `game_streets_opened` that tick, and lanes have new numbers from it, so ask `lane_at` again. Several streets laid together open together. Streets are kept in saves and shared online. `settings` are all optional: `town` (the road network whose street it is, or nothing to take that of the road it joins or the land it starts on), `like` (a road or a network it copies its look from), `class` (`main`, `side` or `lane`; a side street when left out), `strips` (its own cross-section, as a road's `road_strips` writes one), `speed_limit` (metres a second, 0.5 to 150) and `raised` (true to run at the points' own heights). A game whose town starts as empty land gives its network `network_layout: none`. A street that can't be laid lays nothing and answers why. A game holds 2,000 streets of its own, each at most 4,000 metres long. It costs about 20 µs of work, 0.6 µs for each metre of the line through its points, 2 µs for each point, 50 ns for each byte of its settings written out and 10 ns for each change the running game has made to its streets, so a long street may be more than one call can pay for: lay it in parts, or raise the World's `call_share`.

Takes:

- `points` (numbers): the points it runs through from its start to its end, each point's three numbers in turn, metres: 2 to 64 points (Luau may hand a list of Vector3s, or of Vector2s in a flat game)
- `settings` (settings, optional): its settings: a table of them, or the same as JSON text

Returns `ok` (boolean): whether it is laid; `name` (text or nil): the street's name; nil when it isn't laid; `code` (text or nil): one word for why not, for the script to tell it by: `points`, `nothing`, `short`, `long`, `sharp`, `close`, `along`, `itself`, `steep`, `water`, `closed`, `class`, `strips`, `none`, `unknown`, `roads`, `full` or `tangled`; nil when it can be done; `why` (text or nil): why not, in a sentence a player can read, naming the road in the way; nil when it can be done.

Stops with an error when it is called outside a hook, while the script loads; or the points are not a list of numbers, are not 2 to 64 points of three numbers, or a part of one is not a finite number from -1,000,000 to 1,000,000; or the settings are not a table or text, are longer than 4,096 bytes or not a JSON object, or one is unknown, of the wrong type or out of its range.

Added in script API 253.

## `game.remove_street(name, [x], [y], [z])`

Takes a street away while the game plays: one `lay_street` laid, or any road of the game's own. With a place, only the stretch there between the junctions on either side goes, as `street_at` found it; without one, all of it. The town closes over it a moment later, the same moment for every player, and every rule hears `game_streets_opened`: junctions nothing meets any more go, the blocks on either side become one with new lots, and AI drivers on it find another way. Nothing it cleared grows back. It costs about 20 µs of work, and 10 ns for each change the running game has made to its streets.

Takes:

- `name` (text): the street's name, from `street_at` or `lay_street`
- `x` (number, optional): a place on the street, for only the stretch there between its junctions, across; with `y` and `z`, or all three left out for all of it
- `y` (number, optional): that place, up
- `z` (number, optional): that place, towards the viewer; 0 in a flat game

Returns `ok` (boolean): whether it goes; `code` (text or nil): one word for why not, for the script to tell it by: `points`, `nothing`, `short`, `long`, `sharp`, `close`, `along`, `itself`, `steep`, `water`, `closed`, `class`, `strips`, `none`, `unknown`, `roads`, `full` or `tangled`; nil when it can be done; `why` (text or nil): why not, in a sentence a player can read, naming the road in the way; nil when it can be done.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text of 1 to 300 bytes; or only some of the place is given, or a part of it is not a number, not finite or too large.

Added in script API 253.

## `game.change_street(name, settings, [x], [y], [z])`

Makes a street wider, narrower or faster while the game plays: one `lay_street` laid, or any road of the game's own. `settings` are one or more of `class` (`main`, `side` or `lane`), `strips` (its own cross-section, as a road's `road_strips` writes one) and `speed_limit` (metres a second, 0.5 to 150). With a place, only the stretch there between the junctions on either side changes; without one, all of it. It opens a moment later, as a new street does, with the junctions and the lots beside it made to fit. It costs what `remove_street` costs, and 50 ns for each byte of its settings written out.

Takes:

- `name` (text): the street's name, from `street_at` or `lay_street`
- `settings` (settings): what to change: a table of settings, or the same as JSON text
- `x` (number, optional): a place on the street, for only the stretch there between its junctions, across; with `y` and `z`, or all three left out for all of it
- `y` (number, optional): that place, up
- `z` (number, optional): that place, towards the viewer; 0 in a flat game

Returns `ok` (boolean): whether it changes; `code` (text or nil): one word for why not, for the script to tell it by: `points`, `nothing`, `short`, `long`, `sharp`, `close`, `along`, `itself`, `steep`, `water`, `closed`, `class`, `strips`, `none`, `unknown`, `roads`, `full` or `tangled`; nil when it can be done; `why` (text or nil): why not, in a sentence a player can read, naming the road in the way; nil when it can be done.

Stops with an error when it is called outside a hook, while the script loads; or the name is not text of 1 to 300 bytes; or only some of the place is given, or a part of it is not a number, not finite or too large; or the settings are not a table or text, are longer than 4,096 bytes or not a JSON object, name nothing to change, or one is unknown, of the wrong type or out of its range.

Added in script API 253.
