---
title: "take_game_screenshot"
description: "Draws the game as it starts, or a moment of a playtest run with its object trails, and returns the picture."
part: "plugins"
slug: "plugins/studio-calls/take-game-screenshot"
order: 27
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# take_game_screenshot

Draws the game as it starts, or a moment of a playtest run with its object trails, and returns the picture. It says when the picture is flat, too dark or washed out, or misses the game; name a `subject` (an object) to hear whether it is in frame, cut off, tiny or hidden, and fix what it says before calling a look done, unless the game means it. Set `reading` true to describe the view instead, to check behaviour without a picture. For 3D, choose an `angle`, or stand a free camera anywhere with `from` and `look_at`. `beside_design` true sets the picture beside the design document's look pictures, so after changing how the game looks you can see whether it still looks as the person's pictures show. For more detail, zoom the object angle with `focus`, which re-renders detail, or zoom the player angle for a close-up of the player's own frame. To judge a 3D world's sky through the day, give `hours`. Pictures default to full HD (1920 by 1080); `size` sets another, and `shape` draws one of the players' screens the Studio's game panel previews. A replay with pointer input draws a cross at each pointer, red while a button is held and white after release. The picture reaches you at most as big as your model reads one (2,576 pixels a side for models that read high-resolution pictures, 2,000 for others), saying so, and is kept at full size: look_closer shows any part of it at its own pixels. PNGs over 10 MiB are refused explicitly: choose a smaller size or a focused close-up. The picture is drawn with the full look, every drawing switch (`bounced_light`, `screen_reflections` and the rest) as the world sets it. The person's window may draw with less; read_live_performance says what it draws with. A browser draws with less too (`quality` `webgpu` or `webgl2` shows how much) and leaves out a picture it couldn't fetch, naming it in its console: when they play in a browser and see something these pictures don't show, say so plainly rather than guess.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `angle`: Where a 3D game is seen from; `player` if absent, or `free` when `from` is given.
- `at_second` (number or null): The moment in the run, in seconds; its end if absent.
- `beside_design` (boolean or null): Sets the picture beside the look pictures of the game's design document, those pinned to a Look and feel rule or to none, on one sheet, and says in numbers how its light, contrast, colour and warmth differ from theirs.
- `drive` (boolean or null): With `roads` true, run the screenshot's own unfiltered test drives.
- `field_of_view` (number or null): A free camera's field of view from top to bottom, 5 to 120 degrees; 50 if absent.
- `focus` (array or null): The point to centre on, as fractions from 0 to 1.
- `from` (array or null): A free camera's place, [x, y, z] in metres in the world: it stands there and looks at `look_at`, for a view no named angle frames, such as through a gap in a wall.
- `hours` (array or null): Hours of the day, 0 to just under 24, to draw the 3D world's sky at: one sheet of the same moment with the sky at each hour, labelled, in reading order, `size` being the whole sheet's.
- `look_at` (array or null): The point a free camera looks at, [x, y, z] in metres.
- `looks` (boolean or null): Who looks at what, over a 3D game's picture: an arrow from the eyes of each character looking at something to what it looks at, red for a look a script asked for (`game.look_at`), blue for where its player looks, amber for someone talking to it, calling or a bang, white for someone passing, cyan for a thing with `look_here`, green for what it uses and grey for the way it goes or a look about.
- `motion_matching` (string or null): A character drawn by motion matching, its object's id or name: the run's moment with that character drawn as its motion matching posed it and its search drawn over it, as the animation stage draws them; the answer says what each colour shows.
- `narrow_view` (boolean or null): With the player angle and zoom: true turns the game's own camera towards `focus` with a view that many times narrower instead of cropping, for full detail past 2×.
- `object` (string or null): The object the `object` angle looks at, by id.
- `places` (boolean or null): Labelled markers on the scene's places: player starts, checkpoints, exits and their arrivals, spawners and `marker` places.
- `player` (integer or null): Whose screen the `player` angle shows, from 1, with their HUD values, as their screen shows it online or in their part of a split screen: the game's camera, the first object with `camera` on, or that player's own camera where the game's follows another player (in 2D, the camera on their own object).
- `quality`: Sets the picture beside itself as a level draws it, on one sheet, each side half of `size`: `webgpu` (a browser with WebGPU, as most players at a shared link see it), `webgl2` (an older browser's simple look) or `low` to `ultra` (a computer on that level).
- `reading` (boolean or null): A written reading of the view in place of the picture: what is in view, each object's share, place, distance, brightness and what hides it, what is in front but hidden, how light it is and the game's screens as roles and names, all measured from the same frame the picture would be drawn from, less the place markers an overhead or wide picture draws.
- `roads` (boolean or null): The road map over the picture: each lane down its middle in the colour of what uses it (white cars, amber buses, green bikes, violet trams) with arrows the way it runs, turns through junctions fainter, the roads' edges and pavements, each junction's name, each lane's speed limit in km/h, and in red what check_roads finds, its lanes and a ring with check_roads' number.
- `routes` (boolean or null): With the `run` of a playtest that followed its `routes`: the road map, as `roads` draws it, with the places that playtest found an AI driver or character went wrong marked in red in place of check_roads' findings, numbered as the playtest numbers them.
- `run` (string or null): A playtest run to picture; the game as it starts now if absent.
- `scene` (string or null): The scene, when picturing the game as it starts; the one it starts in if absent.
- `screen` (string or null): A screen's id: a sheet of its states.
- `screen_states` (array): With `screen`, draw only these named states (up to 9) instead of sampling the screen's conditions.
- `shape` (string or null): A player's screen to draw at, instead of `size`: its own pixels, with the HUD and menus laid out as on it (`4k` as 1080p, twice as sharp; `phone` 844 by 390, three times).
- `show` (array): What the game is really made of, drawn over a 2D or 3D game, to find why something falls through a floor, stops at nothing or can't get through a door: `shapes` (what things bump into, whole green lines, or dots with a cross when turned off), `triggers` (areas that notice what enters them, amber dashes), `walkable` (where each size of walker can walk, with its gaps) and `routes` (the way each character is going; needs `run`, as nobody has set off when a game starts).
- `show_hud` (boolean or null): Defaults to true.
- `size` (array or null): Picture [width, height] in pixels; [1920, 1080] if absent.
- `subject` (string or null): What the picture is of, an object's id or name: the answer says whether it is in frame, cut off at an edge or out of frame, how much of the picture's height it spans, and, in 3D, whether something drawn is in the way of every look at it.
- `traffic` (boolean or null): With the `run` of a playtest that watched its `traffic`: the road map, as `roads` draws it, with the places that playtest found traffic stopped marked in red in place of check_roads' findings, each ringed on its lane and numbered as the playtest numbers them.
- `white_water` (boolean or null): Water drawn with each kind of white water in its own colour where it starts, and the setting that stops each kind that doesn't.
- `yaw` (number or null): Turns the `overhead`, `wide` or `object` camera round what it looks at, in degrees: 0 looks from +z towards -z, and 180 from -z, the side an unturned model faces.
- `zoom` (number or null): Magnification, 1 if absent.

Answers `TakeGameScreenshotAnswer` in each compiled helper:

- `text`: its words.
- `angle`, text, not always: Where it looked from.
- `width`, a whole number, not always: The picture's width, in pixels.
- `height`, a whole number, not always: The picture's height, in pixels.
- `mime`, text, not always: The picture's type.
- `reading`, any JSON, not always: What it read of the picture, given `reading`.
