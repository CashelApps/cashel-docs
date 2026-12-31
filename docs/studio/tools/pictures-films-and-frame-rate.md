---
title: "Pictures, films and frame rate"
description: "These tools let an AI see the game: screenshots, close looks at one thing in a viewer, short films, and checks for glitches that only show over several frames."
part: "tools"
slug: "tools/pictures-films-and-frame-rate"
order: 6
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pictures, films and frame rate

These tools let an AI see the game: screenshots, close looks at one thing in a viewer, short films, and checks for glitches that only show over several frames. Others measure how smoothly the game runs and try the engine's settings to find the best ones for it. Use them to check how a game looks and plays, not only whether it works.

## `take_game_screenshot`

*Take a screenshot.*

Draws the game as it starts, or a moment of a playtest run with its object trails, and returns the picture. It says when the picture is flat, too dark or washed out, or misses the game; name a `subject` (an object) to hear whether it is in frame, cut off, tiny or hidden, and fix what it says before calling a look done, unless the game means it. Set `reading` true to describe the view instead, to check behaviour without a picture. For 3D, choose an `angle`, or stand a free camera anywhere with `from` and `look_at`. `beside_design` true sets the picture beside the design document's look pictures, so after changing how the game looks you can see whether it still looks as the person's pictures show. For more detail, zoom the object angle with `focus`, which re-renders detail, or zoom the player angle for a close-up of the player's own frame. To judge a 3D world's sky through the day, give `hours`. Pictures default to full HD (1920 by 1080); `size` sets another, and `shape` draws one of the players' screens the Studio's game panel previews. A replay with pointer input draws a cross at each pointer, red while a button is held and white after release. The picture reaches you at most as big as your model reads one (2,576 pixels a side for models that read high-resolution pictures, 2,000 for others), saying so, and is kept at full size: look_closer shows any part of it at its own pixels. PNGs over 10 MiB are refused explicitly: choose a smaller size or a focused close-up. The picture is drawn with the full look, every drawing switch (`bounced_light`, `screen_reflections` and the rest) as the world sets it. The person's window may draw with less; read_live_performance says what it draws with. A browser draws with less too (`quality` `webgpu` or `webgl2` shows how much) and leaves out a picture it couldn't fetch, naming it in its console: when they play in a browser and see something these pictures don't show, say so plainly rather than guess.

What it changes: plays the game headlessly on this device.

Input:

- `angle` (one of several shapes): Where a 3D game is seen from; `player` if absent, or `free` when `from` is given. 2D games have only `player`.
- `at_second` (number): The moment in the run, in seconds; its end if absent.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It works from the game as it was when it started, so keep building while it runs. At most three jobs run at once in a chat.
- `beside_design` (true or false): Sets the picture beside the look pictures of the game's design document, those pinned to a Look and feel rule or to none, on one sheet, and says in numbers how its light, contrast, colour and warmth differ from theirs. Off if absent; not with `reading`, `screen` or `hours`.
- `drive` (true or false): With `roads` true, run the screenshot's own unfiltered test drives. The map marks their findings in red after the layout findings. Takes seconds. Off if absent.
- `field_of_view` (number): A free camera's field of view from top to bottom, 5 to 120 degrees; 50 if absent.
- `focus` (list): The point to centre on, as fractions from 0 to 1. For the object angle, [x, y, z] in its drawn bounds, in world axes: [0.5, 0.9, 0.5] centres near the top for a face close-up with zoom, and [0.5, 0.5, 0.5] is the middle. For the player angle with zoom, [x, y] in the frame from its top left: [0.5, 0.5] is the middle (if absent) and [0.9, 0.08] near the top right, where a HUD often is. Changes only the screenshot. With `screen`, the same fractions of that state: [x, y] from the top left, or [x, y, z] with y up.
- `from` (list): A free camera's place, [x, y, z] in metres in the world: it stands there and looks at `look_at`, for a view no named angle frames, such as through a gap in a wall. Give both.
- `game` (text, required): The game.
- `hours` (list): Hours of the day, 0 to just under 24, to draw the 3D world's sky at: one sheet of the same moment with the sky at each hour, labelled, in reading order, `size` being the whole sheet's. An empty list is dawn (6.5), noon (12), dusk (18.5) and night (0); at most 8. Only the sky moves (the sun, moon, stars, the sky's light and the camera's own exposure); the game, and what its behaviours did at its own hour, stay as they are. The world must set `clock_time`, or a script have set the clock.
- `look_at` (list): The point a free camera looks at, [x, y, z] in metres.
- `looks` (true or false): Who looks at what, over a 3D game's picture: an arrow from the eyes of each character looking at something to what it looks at, red for a look a script asked for (`game.look_at`), blue for where its player looks, amber for someone talking to it, calling or a bang, white for someone passing, cyan for a thing with `look_here`, green for what it uses and grey for the way it goes or a look about. The answer counts them by reason. Characters look, up to the world's `look_budget`; past that, some may not. Off if absent.
- `motion_matching` (text): A character drawn by motion matching, its object's id or name: the run's moment with that character drawn as its motion matching posed it and its search drawn over it, as the animation stage draws them; the answer says what each colour shows. Needs `run`; not with `reading`, `screen` or `hours`.
- `narrow_view` (true or false): With the player angle and zoom: true turns the game's own camera towards `focus` with a view that many times narrower instead of cropping, for full detail past 2×. The HUD, the game's screens and any pointer are left out (places and the road map are drawn). Away from the frame's middle a turned 3D camera takes in more of the world than that part of the frame (about 1.5 times at its side with a 60° view, four times closer), which the answer gives as `wider`, and level of detail, shadows and screen effects can differ from the player's frame, so a fault may show or hide that the player sees otherwise. False if absent.
- `object` (text): The object the `object` angle looks at, by id.
- `places` (true or false): Labelled markers on the scene's places: player starts, checkpoints, exits and their arrivals, spawners and `marker` places. On for overhead and wide if absent, off for player and object, so a 2D picture needs it true.
- `player` (whole number): Whose screen the `player` angle shows, from 1, with their HUD values, as their screen shows it online or in their part of a split screen: the game's camera, the first object with `camera` on, or that player's own camera where the game's follows another player (in 2D, the camera on their own object). Player 1 if absent.
- `quality` (one of several shapes): Sets the picture beside itself as a level draws it, on one sheet, each side half of `size`: `webgpu` (a browser with WebGPU, as most players at a shared link see it), `webgl2` (an older browser's simple look) or `low` to `ultra` (a computer on that level). Off if absent; not with `screen`, `hours`, `reading` or `beside_design`.
- `reading` (true or false): A written reading of the view in place of the picture: what is in view, each object's share, place, distance, brightness and what hides it, what is in front but hidden, how light it is and the game's screens as roles and names, all measured from the same frame the picture would be drawn from, less the place markers an overhead or wide picture draws. For checking behaviour, such as whether something is in view or a HUD shows a value; take the picture to judge looks. Off if absent.
- `roads` (true or false): The road map over the picture: each lane down its middle in the colour of what uses it (white cars, amber buses, green bikes, violet trams) with arrows the way it runs, turns through junctions fainter, the roads' edges and pavements, each junction's name, each lane's speed limit in km/h, and in red what check_roads finds, its lanes and a ring with check_roads' number. Off if absent; clearest with the `overhead` angle.
- `routes` (true or false): With the `run` of a playtest that followed its `routes`: the road map, as `roads` draws it, with the places that playtest found an AI driver or character went wrong marked in red in place of check_roads' findings, numbered as the playtest numbers them. Off if absent.
- `run` (text): A playtest run to picture; the game as it starts now if absent.
- `scene` (text): The scene, when picturing the game as it starts; the one it starts in if absent.
- `screen` (text): A screen's id: a sheet of its states. `size`, `zoom` and `focus` apply.
- `screen_states` (list of object): With `screen`, draw only these named states (up to 9) instead of sampling the screen's conditions. Each state's nested `values` overlay the game's starting screen values without changing the game.
- `shape` (text): A player's screen to draw at, instead of `size`: its own pixels, with the HUD and menus laid out as on it (`4k` as 1080p, twice as sharp; `phone` 844 by 390, three times). With `screen`, its layout size.
- `show` (list of one of several shapes): What the game is really made of, drawn over a 2D or 3D game, to find why something falls through a floor, stops at nothing or can't get through a door: `shapes` (what things bump into, whole green lines, or dots with a cross when turned off), `triggers` (areas that notice what enters them, amber dashes), `walkable` (where each size of walker can walk, with its gaps) and `routes` (the way each character is going; needs `run`, as nobody has set off when a game starts). They are the physics' own shapes, so a shape that differs from its picture is the fault to fix. A line behind something solid is fainter. The answer counts them and says what was left out.
- `show_hud` (true or false): Defaults to true. False hides the game's HUD and menus, keeping screens on world objects. Applies to game views, including readings. A `screen` sheet always shows its screen.
- `size` (list): Picture [width, height] in pixels; [1920, 1080] if absent. Up to 3840 per side and 3840 × 2160 pixels together; upright pictures work too. Smaller sizes are available for previews. A replay with pointer input keeps its recorded screen shape at about this many pixels. With `screen`, this is one state's size: 1280 by 720 unless that screen has its own.
- `subject` (text): What the picture is of, an object's id or name: the answer says whether it is in frame, cut off at an edge or out of frame, how much of the picture's height it spans, and, in 3D, whether something drawn is in the way of every look at it. The `object` angle's object if absent. Without one, the answer says only when none of the game's largest things is in the picture or the game fills a sliver of it.
- `traffic` (true or false): With the `run` of a playtest that watched its `traffic`: the road map, as `roads` draws it, with the places that playtest found traffic stopped marked in red in place of check_roads' findings, each ringed on its lane and numbered as the playtest numbers them. Off if absent.
- `white_water` (true or false): Water drawn with each kind of white water in its own colour where it starts, and the setting that stops each kind that doesn't. 3D only.
- `yaw` (number): Turns the `overhead`, `wide` or `object` camera round what it looks at, in degrees: 0 looks from +z towards -z, and 180 from -z, the side an unturned model faces. If absent, the object angle stands in front of the object, a little to one side, and the others have their own.
- `zoom` (number): Magnification, 1 if absent. For overhead, wide or object, 0.25 to 8: a narrower lens shows more detail without moving the camera inside the subject. For player (2D games' only angle), 1 to 8: a close-up of the player's own frame from the game's own camera, HUD and all, around `focus`. It is a crop of the same frame drawn bigger, with the HUD laid out as the player sees it; drawn bigger, far screens and textures can come out sharper than at the player's size, so judge a one-pixel fault at that size with look_closer on the normal picture. Past what a 4K frame holds (about 2× at full HD) the crop comes back smaller rather than sharper, and look_closer enlarges it. With `screen`, 0.25 to 8 crops each state the same way.

## `look_closer`

*Look closer at a picture.*

Shows part of a picture this chat holds at the picture's own pixels: the person's picture, a screenshot, a Focus viewer's picture, a film's contact sheet or a reference photo. Each picture you are given comes with a note naming its id (`pic-` and twelve letters and digits) and its full size, and says when what you see was shrunk or turned into a JPEG on the way, which can blur away a one-pixel seam, a single wrong pixel, shimmering edges or small HUD text. Give `picture` and a `region` as shares of the whole picture from its top left (`left`, `top`, `right`, `bottom`, each 0 to 1; the whole picture if absent). The answer is that part at its own pixels: a small part is drawn bigger, each pixel a square block, unless `enlarge` is false, and a part longer than you can see at once is shrunk, which the answer says, so ask for a smaller part. Look closer before you judge a small fault or read small text. It changes nothing. A chat keeps its newest 32 pictures, and one started again keeps none from before: a picture it no longer holds is refused, so take the screenshot again.

What it changes: reads the game.

Input:

- `enlarge` (true or false): Draws a small part bigger, each of its own pixels a square block of 2 to 8 pixels, so one pixel's colour, a seam or a gap is plain to see; on if absent. False gives the part at exactly its own pixels.
- `picture` (text, required): The picture's id, as the note with it names it: `pic-` and twelve letters and digits, such as `pic-3fa29c01b2de`.
- `region` (one of several shapes): The part to look at, as shares of the whole picture from its top left corner, each 0 to 1; the whole picture if absent.

## `check_game_picture`

*Check the picture for glitches.*

Watches a moment of the game frame to frame for the glitches no single picture shows, drawn as the game window draws it at its quality level: broken light (NaN or negative light, which shows as black or white squares), flicker (pixels fizzing back and forth once the picture should have settled), fighting surfaces (two faces in one place whose pixels swap or speckle), light that pops (a step in brightness that stays, named with what was being drawn that frame), fireflies (a lone pixel far too bright for one frame), drifting light (still getting darker or brighter) and an object drawn only as its shadow (in view with nothing in front of it, its shadow drawn and none of it). Each finding names what shows it, how big it is, how it was measured and whose change fixes it: two placed objects fighting are the game's to fix (move one a few centimetres proud of the other), and so is a surface whose own shader's lines shimmer finer than a pixel (fade them by `fwidth`); for an engine finding, tell the person what the finding says. It also gives the frame report's advice on how the game looks (a tone curve that changes a cartoon game's colours, flat light washing out bounced light, bloom over everything and the like), in words and as `look_advice`, so the look can be put right before measuring frames. The moment is held still, clock and all, unless `clock_runs` keeps a 3D world's clock going with the camera still, when clouds, water, plants and animation move and are named as moving, not as glitches. A change seen through water, particles, smoke or rain can't be pinned on one object, so it is said to be unsure, never guessed. Its models are drawn as the window draws them, simpler far away (`drawn_by_distance`). It takes a few seconds, sometimes longer, and changes nothing: after a change to the look, lighting, materials or what overlaps, run it in the background and keep working. Like take_game_screenshot, it draws the full look, which a browser may not.

What it changes: plays the game headlessly on this device.

Input:

- `at_second` (number): The moment in the run, in seconds; its end if absent.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It answers for the game as it was when it began, and says so if you changed it meanwhile, so keep building while it runs. At most three jobs run at once in a chat.
- `clock_runs` (true or false): Keep a 3D world's clock running while the camera holds still: clouds, water, plants and animation move, and are named as moving, not as glitches. Held still if absent, clock and all, so any change once the picture settles is the renderer's own.
- `frames` (whole number): How many frames to watch once the picture settles: 8 to 60, 24 if absent.
- `game` (text, required): The game.
- `quality` (one of several shapes): The quality level to draw at; the world's own `quality` if absent, and this computer's level where that is `auto`, as the game window draws. Glitches differ by level: check the level the person plays at, and more than one when the world leaves it to the computer. `webgpu` and `webgl2` draw as a browser does.
- `run` (text): A playtest run whose moment to check; the game as it starts now if absent.
- `scene` (text): The scene, when checking the game as it starts; the one it starts in if absent.

## `open_focus_viewer`

*Open a Focus viewer.*

Opens a Focus viewer: a close look at one thing on its own stage, or `scene` over the whole scene, with camera state outside the game. For scene, give subject {"scene":"\<id>"} and view {"view_of":"assistant"} for your own view, or `person` to read their current scene camera and chosen object. Give `viewer` (its kind, such as `object`), its `subject` (such as {"object": "hero"}) and, if wanted, `tick`, `part` and `view`; or give the `link` of a viewer someone shared with you. Leave `viewer` and `link` out to list the viewers and their keys. It returns the viewer's id, its address (the whole state as data, and as a text link you can put in chat), a plain summary, a reading under the game's own keys, findings about what would stop the thing showing, the viewer's action list and a picture of the thing on its stage (`picture` sets what is drawn, `none` for no picture). Set `size` to [width, height], up to [1920, 1080], and `clean` to true for a picture without outlines, grids or labels. In the model viewer, `part: {"node": "Head"}` frames a named node or bone close up. Read it again with read_focus_viewer and move it with control_focus_viewer. Opening a link only opens and shows: it never edits.

What it changes: plays the game headlessly on this device.

Input:

- `clean` (true or false): Omit viewer grids, outlines and labels from the picture.
- `game` (text, required): The game.
- `link` (text): A viewer link, `cashel://game-studio/focus/...`, in place of `viewer`, `subject`, `tick`, `part` and `view`. A link only opens and shows; it never changes the game.
- `part` (object): One thing inside the subject, under the viewer's part keys, such as `{"child": "arm"}`.
- `picture` (text): What to draw: `now` (one picture at the viewer's tick, the default), `reading` (that moment read in words in place of the picture: what is in view, what hides what and the light, measured from the frame `now` would draw), `angles` (a contact sheet of the subject from all round, in 3D games), `moments` (a contact sheet from the viewer's tick to `until`) or `none`.
- `show` (true or false): Also open the viewer's window in the Studio, when the person isn't playing. Without it the viewer runs with no window.
- `size` (list): Picture width and height, each at least 16, at most [1920, 1080]. A sheet fits inside this size; without it, existing sizes are kept.
- `subject` (object): What it looks at, under the viewer's subject keys, such as `{"object": "hero"}`.
- `tick` (one of several shapes): The tick it shows, or a span such as `[412, 470]` where the viewer supports one; the game's start if absent.
- `tiles` (whole number): How many pictures a contact sheet holds, 2 to 16 (4 if absent), laid out in a grid up to 4 by 4, fitting inside `size` (1,280 by 720 pixels if absent).
- `until` (whole number): The last moment of a sheet of moments, as a tick; the end of the viewer's tick range if absent.
- `view` (object): How it is shown, under the viewer's view keys, such as `{"background": "sky"}`; each key left out takes its default.
- `viewer` (text): The kind of viewer, such as `object`. Leave it out, with no `link`, to list the viewers and their keys.

## `read_focus_viewer`

*Read a Focus viewer.*

Reads what an open Focus viewer shows now: a plain summary; the reading, with the subject's settings, state and behaviours under the Game document's own keys; findings, each with a stable `rule`, a plain `cause`, a `suggestion` naming the game's own keys and the address it is about (left out when it is the viewer's own); and the names of the viewer's actions, which opening it describes with their arguments. Ask for a picture with `picture`: `now`, or a contact sheet, one image of several labelled tiles (2 to 16, fitting within `size` or 1,280 by 720 by default), of `angles` (the subject from all round, in 3D) or of `moments` (from the viewer's tick to `until`, or to the end of its tick range). Set `size` up to [1920, 1080] and `clean` to true for bigger pictures without outlines, grids or labels. Read the reading first: a picture is for what a reading can't say, and one sheet shows more than several separate pictures. Use it after a change to see what the thing does now. For an effect comparison, `version` reads one candidate without changing the selected version or the game.

What it changes: plays the game headlessly on this device.

Input:

- `clean` (true or false): Omit viewer grids, outlines and labels from the picture.
- `game` (text, required): The game.
- `picture` (text): What to draw: `none` (the default), `now` (one picture at the viewer's tick), `reading` (that moment read in words in place of the picture, measured from the frame `now` would draw), `angles` (a contact sheet of the subject from all round, in 3D games) or `moments` (a contact sheet from the viewer's tick to `until`).
- `size` (list): Picture width and height, each at least 16, at most [1920, 1080]. A sheet fits inside this size; without it, existing sizes are kept.
- `tiles` (whole number): How many pictures a contact sheet holds, 2 to 16 (4 if absent), laid out in a grid up to 4 by 4, fitting inside `size` (1,280 by 720 pixels if absent).
- `until` (whole number): The last moment of a sheet of moments, as a tick; the end of the viewer's tick range if absent.
- `version` (whole number): Read one of an effect's trial versions without moving or editing it.
- `viewer_id` (text, required): The viewer's id, from `open_focus_viewer`.

## `control_focus_viewer`

*Control a Focus viewer.*

Runs one action from an open Focus viewer's action list, such as `seek`, `step`, `play`, `speed`, `loop`, `preset`, `camera`, `orbit`, `zoom`, `spin`, `fit` or `close`, or one of that viewer's own (the object viewer has `part` and `edit`; the effect viewer has ordinary `emit_*` edits, `paths`, `try_versions`, `choose_version`, `keep`, `cancel_versions` and `mark`). Every action is listed with a button label and keys too, for the Studio's Focus window to show, so you and the person do the same things. It returns the viewer's new address and reading, or a bounded frozen `mark` for the person's unsent chat draft. Effect `try_versions` makes two or three previews; edits tune only the selected preview until `keep` applies its emitter settings as one undo step. `keep` refuses if the original emitter changed meanwhile. `edit` changes the game from the viewer as apply_game_edits does, but only within what the viewer shows: it needs an open request, and anything reaching beyond that or beyond the request is held for the person.

What it changes: changes the person's own game, live and undoable.

Input:

- `action` (text, required): The action's name from the viewer's action list, such as `step`.
- `args` (object): The action's arguments, as the action list gives them; none if absent.
- `game` (text, required): The game.
- `viewer_id` (text, required): The viewer's id, from `open_focus_viewer`.

## `film_game_shot`

*Film a shot.*

Films a video in the game, the way a film-maker would in Unreal's Sequencer or Unity's Timeline with Cinemachine, and keeps it as a film the person sees in their assets library and the game's Films tab. Each frame includes the object trails built up during the shot. Models draw as in the game's window, simpler far away (`drawn_by_distance`). Write the shot as data: what happens (a kept playtest `run`, or an `action` played for the film: held controls, the `route` player that runs and jumps, AI characters), any `film_only_edits` made to a copy of the game for this film alone, and the `shots` in order, each with a `camera` (`follow` an object at a framing, side and angle, pushing in or craning as it goes; `orbit` round it; `still`, a tripod that pans after it; `path`, a drone or crane flying through points; or `game`, what a player sees: player 1, or the `player` it names), a `lens_mm`, `speed` (0.25 is slow motion, 0 a frozen moment the camera still moves round), `shake`, `roll` and a `blend` from the shot before rather than a cut. The film is made offline, frame by frame, from the replayed run, so it is smooth at full quality and never changes the game; making it may take at most 10 minutes on this computer, and one whose pace says it would take longer is stopped early, saying how long it would take. Check a new shot with `draft` first: it returns a contact sheet of labelled moments and says, shot by shot, whether the subject stays in the picture, whether its head or feet are cut off, how much of the picture it fills, whether it leaves play, and whether the camera is inside something or the subject hidden. Then film it without `draft`. Filming the same name again keeps a new take.

What it changes: plays the game headlessly on this device and films it, keeping the film beside the game; the game itself doesn't change.

Input:

- `action` (one of several shapes): What happens: held controls, the route player, AI characters.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It works from the game as it was when it started, so keep building while it runs. At most three jobs run at once in a chat.
- `draft` (true or false): Plays every frame but draws only the contact sheet, to check the shot quickly, and keeps no film (an action played on the game itself is kept as a playtest run, so the film can use the same run). Check a new shot as a draft first.
- `draw` (one of several shapes): How each frame after the first is drawn; `play` if absent. The first frame is always settled.
- `fade_in` (number): Seconds of fade from black at the start; none if absent.
- `fade_out` (number): Seconds of fade to black at the end; none if absent.
- `film_only_edits` (list of object): Changes for this film only, exactly as apply_game_edits takes its edits, in the Game document's edit grammar version 1: a stunt double, a sunset, a crowd. They are made to a copy of the game, which the film plays and keeps a note of; the game itself never changes. At most 256, and only with an action (or neither a run nor an action), since a kept run already happened.
- `fps` (whole number): Frames a second: 24 (cinema), 25, 30, 50 or 60; 30 if absent.
- `from_second` (number): Where in the action the film starts, in game seconds; 0 if absent.
- `game` (text, required): The game.
- `motion_matching` (text): A character to draw as its motion matching posed it, with its search over it, by object id or name. 3D games only.
- `name` (text, required): The film's name, as the person reads it in their assets library and the game's Films tab: 1 to 80 characters. Filming the same name again keeps a new take beside the earlier ones.
- `run` (text): A kept playtest run to film. Give this or `action`, not both; with neither, the game plays with nobody at the controls.
- `shots` (list of object, required): The shots, in order: at most 32, together at most 60 seconds.
- `show_hud` (true or false): Adds the game's score, health and buttons. Game camera shots also draw the authored HUD as it was at the capture tick, and the menus a `run` opened with its `screens` steps, pressed as they were, when the run's `pointer_view` is the film's shape. Off by default.
- `silent` (true or false): A film with no sound: its video leaves the game's own sounds out. With sound if absent.
- `size` (one of several shapes): The picture's size; `720p` if absent.

## `find_game_optimisations`

*Find what to change to make a game faster.*

Find what to change in this game to make it faster, in one call of about half a minute. It plays the newest playtest through on the game as it is now, stops at the slowest moment, makes each change worth trying on a copy there and times it beside the game as it is: still or scattered things that cast shadows, lamps, detailed far models, see-through and glowing things, grass, weather, screens. Then it names each problem that costs time, the objects or model, the fix with its edits, and the milliseconds it saves, biggest first, with whether the picture changes; which scripts and parts of the step take the rest of the frame; and what it tried that saves nothing, so nobody spends time there. Changes nothing: try a fix on a copy, and show the person both, with apply_game_optimisation. A fix the person would see is theirs to choose. Playtest the busiest part of the game first, since a moment nobody played is never looked at. For the engine's own settings use tune_game_settings. A 3D game's answer has `optimise` too: the thin parts of that moment that could share one trim sheet and what the camera can't see there, with settings for apply_game_optimisation.

What it changes: plays the game headlessly on this device.

Input:

- `at_second` (number): The moment to look at, in seconds of the run; its slowest if absent.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It works from the game as it was when it started, so keep building while it runs. At most three jobs run at once in a chat.
- `game` (text, required): The game.
- `quality` (one of several shapes): Draw as this quality level does, or a browser (`webgpu`, `webgl2`); as this computer plays it if absent.
- `run` (text): The playtest run to look through; the newest if absent, or with none kept, a few seconds nobody plays.
- `scene` (text): The scene, when there is no run; the first if absent.
- `seconds` (number): How long it may measure for once the game is ready to draw; 30 if absent, 10 to 90. More tries more changes and tells smaller savings apart.

## `apply_game_optimisation`

*Try a faster way and show the person both.*

Try one change that could make the game faster on a copy, beside the game as it is, and show the person both. It plays the same controls in the two, times a frame in each and compares the pictures and where things end up. The Optimise page of the person's Performance tab comes up with it: what the method is in plain words, the two games running side by side to look round in, and the times. Give the `finding` alone when find_game_optimisations has its edits ready; or your own `edits` and `say` for any finding or method (the `optimize` guide lists the methods); or `made` and `say` for a change a tool of its own put in the game, such as a picture's most size; or for a trim sheet or hidden objects `revision` and `settings` from `optimise`, changed first if you like (rename or recolour a strip, move a part to another or take it off with null). Nothing in the game changes until you call again with the same `finding` and `keep` true, which puts in exactly what was tried as one undoable step; the person can press Keep or Leave it themselves. Say the verdict as it is told: anything but `win` true is no gain, so don't keep it unless the person wants it. When the person asked to be guided, or a change they would see, ask them before you keep it.

What it changes: changes the person's own game, live and undoable.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It works from the game as it was when it started, so keep building while it runs. Left off, a call still running after 45 s becomes a job too. At most three jobs run at once in a chat.
- `edits` (list of object): The change itself, exactly as apply_game_edits takes its edits, when the finding has none ready or you would do it another way. They are made to a copy until you keep them.
- `finding` (text, required): What the change puts right: a `finding` as find_game_optimisations names it, or a method's id for one of your own. Alone it tries the edits that finding came with, and for `speed/trim-sheets` and `speed/hidden-objects` times what the game has now.
- `game` (text, required): The game.
- `keep` (true or false): Put the change tried last in the game, as it was tried.
- `made` (text): With `say`: the `group` of a change the game has already, for one made with a tool that can't try it on a copy, such as a picture's most size, a saved far picture, a clip or a model made again. The game without it is played beside the game as it is.
- `revision` (text): The `revision` find_game_optimisations gave, with `settings`.
- `say` (text): With `edits`: what the change does, in one plain sentence of up to 200 letters that the person reads beside the two games.
- `settings` (text): For a trim sheet or hidden objects, its `suggested`, as given or with your changes: `strips` with their names and colours, `assignments` with the strip each of `parts` wears in their order (null for its own look), and `culling`.

## `measure_game_frames`

*Measure frame costs.*

Draws the game as it starts, or a moment of a playtest run, for some frames and reports what they cost: the time of each drawing step, three.js-style counts (calls, triangles, textures, lights, shadow views) and causes with suggestions that name the game's own keys, how many frames a 3D moment held still takes to stop changing, which the world's keep_still_picture needs, and how much the frames' times spread. The answer always fits: it leaves out the device and per-system sections and, when still too long, the largest other sections, naming each in `omitted`; name the ones wanted in `details`, which measures again. `noise` marks GPU timings as provisional when other drawing may have slowed them. Repeat when other drawing stops before deciding whether a game is over budget. A run replays the game as it was when it was recorded, so edits since then don't show; the result says when the run is from an older version (run_is_current), and leaving out run measures the game as it is now. To see what something costs, or whether a switch is faster for this game, give `measure_only_edits`: they change a copy of the game as it is now that is measured, with a run's recorded controls played on it, never the game or its change list. With `with_and_without` the game is measured without them and with them, in alternating rounds on the same chip, and the result gives both reports and their difference, saying when it is within the frames' own spread. With a run and `seconds`, it times every tick of a stretch of the run, replayed exactly, and gives the middle (p50) and slowest (p99) frame over the whole stretch, and `late_frames` names the work its slowest 1% of frames ran more often than the rest, each with the share of late and other frames that ran it, to tell what makes the stutter; it needs 100 timed frames or more (about 2 seconds at 60 a second) and names only work the late frames ran far more often, so none named means the cost is elsewhere. To choose a drawing switch for this game, give `compare` (`reuse_light` or `pick_lamps`) with a run: the stretch is drawn with the switch off and on, taking turns each frame, and `verdict` keeps it on only when it is clearly faster at both the typical and the slowest frames, beyond the frames' own spread, timed on the graphics chip. When GPU timing is provisional the verdict leaves the choice open for a quiet measurement. The tool changes nothing. Saving the choice as the world's `reuse_light` or `pick_lamps` setting: offer the person the `suggested_edit`, apply it with apply_game_edits and say so in one line; they can flip it like any setting. `reuse_light` and `pick_lamps` force that switch for one measurement, and `volumetric_clouds`, `cloud_detail` (`full` or `reduced`), `cloud_shadows` and `cloud_dome` force the world's cloud switches likewise, to see what the cheaper clouds save before choosing them for the look. `screen_bounced_light` and `screen_reflections` force those two switches the same way: measure once with each, at the same moment, to see what the light a game's screen bounces and reflects costs it. `time_sky` times the sky's own pixels apart from the objects, as the report's `parts` (`solid objects`, `sky`, `see-through`), and counts them in the sky's advice; timing them apart costs a little, so compare frames only with measurements that also set it. Each drawing step's `gpu_span_ms` is the most its time can be: read it for a short step whose `gpu_ms` reads 0. Some steps' times can't be told apart: `gpu_shared_ms` says how much of a step's `gpu_ms` may belong to the step `shared_with` names; the `slow_frame` advice then names both. To tell which costs it, measure with `with_and_without` and a measure-only edit that takes away what one of them draws: the frame's own time moves only for the one that costs it. A 3D game draws with `specialised_drawing` on unless the world sets it false, and while it is false the report's `specialised_drawing` advice says so, first when drawing the objects is the slowest step; to choose, measure with_and_without that setting the other way, or let tune_game_settings (/tune) time it, and keep it on unless off is clearly faster at both p50 and p99. Likewise a 3D game draws with `bindless_pictures` on where the computer can, unless the world sets it false: measure with_and_without that setting false the same way, or let tune_game_settings time it, and keep it on unless off is clearly faster at both p50 and p99; the report's `pictures` says which way each side drew. The game's screens draw over every frame as in the game window, and `game_screens` says how often each screen changed, what that cost and which of its values or endless animations changed it; initial layout and later redraws are timed separately. It draws with the world's drawing switches (`bounced_light`, `screen_reflections` and the rest) as the game window does, but at 1280 by 720 on the full look, without the world's quality, render_scale or frame-rate cap: the full look's cost, not what the person's window draws, which read_live_performance's settings in force give. Advice, never a limit: use it when a game may run slowly.

What it changes: plays the game headlessly on this device.

Input:

- `at_second` (number): The moment in the run, in seconds; its end if absent. With `seconds` or `compare`, where the stretch starts; the run's start if absent.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It works from the game as it was when it started, so keep building while it runs. Left off, a call still running after 45 s becomes a job too. At most three jobs run at once in a chat.
- `cloud_detail` (one of several shapes): Draw tall clouds at the device's own detail ("full") or more cheaply with softer edges ("reduced") for this measurement only, whatever the world's `cloud_detail` says. The game's own setting if absent.
- `cloud_dome` (true or false): Draw tall clouds the cheaper way (true: cheaper, most of all on big screens) or the full way (false: costs more on a bigger screen), for this measurement only, whatever the world's `cloud_dome` says. The game's own setting if absent.
- `cloud_shadows` (true or false): Let clouds cast moving shadows (true) or dim the sun evenly under them (false) for this measurement only, whatever the world's `cloud_shadows` says. The game's own setting if absent.
- `compare` (one of several shapes): A drawing switch to measure both ways over a stretch of the run: off and on, taking turns every frame, which side draws first alternating. The result says which to keep, on only if both the middle and the slowest frames are faster with it, and gives the edit that saves that choice on the scene's world object. Needs `run`.
- `details` (list of text): The sections to include, by name: the per-system ones a brief answer leaves out, such as `device`, `culling`, `residency`, `detail`, `crowd`, `flying_bits` or `trim`, or any other an answer named in `omitted`, such as `game_screens` (a path there, such as `with.game_screens`, names its last part), at most 32. Each comes back as long as the answer fits, kept while others can go; what doesn't is named in `omitted`. Asking again measures again, so its timings can differ from the first answer.
- `frames` (whole number): How many frames to draw and time; 30 if absent, at most 120. Not with a stretch, which draws each of its ticks once.
- `game` (text, required): The game.
- `measure_only_edits` (list of object): Changes for measuring only, exactly as apply_game_edits takes its edits, in the Game document's edit grammar version 1: hide the flowers, turn a switch on, add a crowd. They are made to a copy of the game, which is measured; the game and its change list never change. With a run, the run's recorded controls play on the copy, made from the game as it is now. At most 256.
- `pick_lamps` (true or false): Draw with the world's `pick_lamps` switch on or off for this measurement only, whatever the game sets: on, scenes with many lamps cost less to draw; light from many small lamps can look slightly softer. The game's own setting if absent. Not with `compare` of the same switch.
- `quality` (one of several shapes): Measure one moment as a level draws it: `webgpu` or `webgl2` for a browser's work, `low` to `ultra` for a computer on that level; the full look if absent. The times are this computer's chip doing that level's work, not a browser's frame rate. Not with `seconds`, `compare` or `with_and_without`.
- `reuse_light` (true or false): Draw with the world's `reuse_light` switch on or off for this measurement only, whatever the game sets: on, the picture costs less in mostly still scenes, and looks all but the same. The game's own setting if absent. Not with `compare` of the same switch.
- `run` (text): A playtest run to measure; the game as it starts now if absent.
- `scene` (text): The scene, when measuring the game as it starts; the first if absent.
- `screen_bounced_light` (true or false): Bounce light off what is on screen onto what is beside it (true) or not (false) for this measurement only, whatever the world's `screen_bounced_light` says, to measure what its colour costs before turning it on. The game's own setting if absent.
- `screen_reflections` (true or false): Let shiny floors and water reflect what is on screen (true) or the sky alone (false) for this measurement only, whatever the world's `screen_reflections` says. The game's own setting if absent.
- `seconds` (number): Measure a stretch of the run this many seconds long, from `at_second`, instead of one moment: the run replays exactly (checked against its recorded states) and every tick of the stretch is drawn once and timed, and the result gives the middle (p50) and slowest (p99) frame over all of them. Needs `run`; at most 10, and 5 with `compare` if absent.
- `time_sky` (true or false): Time the sky's own pixels apart from the objects for this measurement: the report's `parts` then lists `solid objects`, `sky` and `see-through`, and the sky's advice counts its pixels. Timing them apart costs a little, so compare frame times only between measurements that both set it or both leave it out. Off if absent.
- `volumetric_clouds` (true or false): Draw clouds tall (true, where the device draws them) or as the flat layer (false) for this measurement only, whatever the world's `volumetric_clouds` says, to measure what the flat layer saves. The game's own setting if absent.
- `with_and_without` (true or false): Measure the game without the measure-only edits and with them, in alternating rounds on the same graphics chip, and report both and their difference. Needs `measure_only_edits`.

## `read_live_performance`

*Read live performance.*

Reads what Cashel Studio measured while the person played the game on this computer: frame times and stutters (hitches) with what caused each, where each frame's time went (the game's scripts, physics, AI drivers, cars and wheels, what AI characters observe, objects moved instantly (teleports), animation and other parts, each part of the picture), what was drawn, how busy the processor and graphics chip were, press to screen (the time from the game reading input to the display showing the frame, absent on computers that cannot report it), memory, heat and Low Power Mode, and findings that name each likely cause with what to try. Use it when the person says the game stutters, drops frames or runs slowly, and again after a change to see whether it helped. It reads the latest play; if the game hasn't been played in Cashel Studio, ask the person to press Play for a few seconds first.

What it changes: reads the game.

Input:

- `game` (text, required): The game.

## `look_at_game`

*Look at what the person sees.*

Says what the person sees right now in the game they have open or play in Cashel Studio's live view: where the camera is and which way it faces, the player, what the person points at (and which part of its model, or which cell of a flat game's tile map), the things in the picture with the largest first (one hidden behind another is listed too), the things nearest the player, or nearest the ground under the camera when the game has no player (the middle of the picture in a flat game), and how clear, steep or wet the ground is on each side. It answers a few plain lines and the same look as data, where each thing has the id of its object in the game, for an edit to name; a copy made in play has the id of the object it was copied from. In a game of several scenes it starts with the one on show. Use it when the person speaks of what is in front of them ("that", "over there", "the tree on the left"), and before putting something near them. It changes nothing and never pauses the game. It refuses when this game isn't open in the live view: take_game_screenshot draws a game nobody has open.

What it changes: reads the game.

Input:

- `game` (text, required): The game.

## `tune_game_settings`

*Tune engine settings.*

Finds what holds this game's frames back and which engine settings make it faster or better looking, by measuring on this computer. Its answer says first whether the graphics chip or the processor holds the drawing back, with a `run` which of them makes frames late in play, which steps of drawing take the most and what the engine suggests. Then it tries the settings of the engine's menu (quality, render scale, upscaler, smooth edges, reflections, bounced light, detail levels, reuse light, pick lamps, water splashes, specialised drawing, character detail (`ai_detail`) and the rest) and every per-game speed switch on the world (clouds, sky, grass, shadows, film-quality detail, particles, and with a `run` multi-core physics and vehicles, cheaper AI looking and cheaper wheels) that this game has something for, the likeliest to help first. Each value is set on a copy of the game, drawn as the game's own window draws it and timed against the game as it is; one that shows no gain is left after one round, and the others get a second round and a picture compared with the game's own. Each row gives the middle (p50) and slowest (p99) frame with and without it, whose time that is, how the picture changed (`same`, `all but the same`, `a little different` or `clearly different`, with fine detail lost and brightness), a verdict (`keep`: faster and looks the same, or a return to a held default the game's own value didn't clearly beat; `trade`: faster but looks different; `upgrade`: looks better for little or no time; `no gain`; `slower`) and the `suggested_edit` that saves it on the scene's world object, with a sheet of the pictures that changed. Trades and upgrades are the person's choice. With a `run` that starts the game afresh (its start scene, no starting save), it also times in play the settings whose saving shows only there (streaming, `slide_sun_shadows`, `far_sun_layer`, `binned_clusters`), in the game's own window. Kept choices are timed together too; when they are no faster together, save only the one the answer names. It ends when nothing useful is left to try, or when `budget_seconds` (150 unless set, at most 160) would run out, naming what it left. When the person's message starts with /tune, read read_game's `tune` guide and follow it: one call of this tool, then save the keeps and offer the trades and upgrades. The tool changes nothing; the times are this computer's.

What it changes: plays the game headlessly on this device.

Input:

- `at_second` (number): The moment in the run, in seconds; its end if absent. A busy moment measures what matters most.
- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. Left off, a call still running after 45 s becomes a job too. At most three jobs run at once in a chat.
- `budget_seconds` (number): How long it may measure, in seconds; 150 if absent, at most 160, so a whole `/tune` ends inside three minutes.
- `frames` (whole number): Frames each side draws in each round; 8 if absent, at most 30.
- `game` (text, required): The game.
- `run` (text): A playtest run whose moment is measured, and whose ticks time the processor switches; one that starts the game afresh also has its route played in the game's window to time the settings whose saving shows only in play. The game as it starts now if absent.
- `scene` (text): The scene, when measuring the game as it starts; the first if absent.
- `settings` (list of text): Only these settings, by their world keys (`render_scale`, `bounced_light`), a plugin's as `<plugin>/<setting>` and a compute's budget as `compute/<id>` (`budget_ms` for every compute); every setting this game has if absent. `shader/<id>` times what one of the game's own shaders costs a frame (`shader_costs` for every one), only when asked for.

## `bake_bounced_light`

*Bake bounced light.*

Measures a 3D scene's bounced light (light that hits one surface and lights another: a red floor tinting a white wall, a room lit through its door) from its shapes, terrains, lamps, sun and sky, and keeps it as the scene's bake, saved beside the game. Computers that measure bounced light as they play (Medium and above) use it so a room isn't dark as the scene opens or the camera cuts, unless a still level's world sets `prefer_baked_light` to be lit by it there too, which costs them less; the Low setting and browsers (WebGPU and WebGL2) light the scene by it, and by the sky alone without one. Bake once a scene's shapes, lamps and sun are settled: any edit to the game leaves the bake unused until it is baked again, and the result says how big the bake is. A tool answer that ends "baked bounced light is out of date" drew a scene whose bake is from before an edit: bake it again before judging how a room looks on Low or in a browser. Publishing measures out-of-date scenes again before it makes the build. `rays` (64 to 4096, 256 if absent) trades time for smoothness; `levels` (1 to 3, 3 if absent) trades bake time and size for finer detail in bounced light. Left out, both are fitted to a wide level, which open ground needs little of: 2 levels and 128 rays past 256 m across, 1 and 64 past 512 m; the answer says when it did.

What it changes: draws a scene on this device's graphics chip and keeps its baked bounced light beside the game; the game itself doesn't change.

Input:

- `background` (true or false): Run it as a background job: the call answers at once with a job id, the work goes on while you take other steps, and the Studio sends you its answer in a new turn when it ends (outside the Studio, ask with check_job). Use it for long work unless your next step needs the answer. It keeps its result only if the game doesn't change while it runs, so make no edits meanwhile. Left off, a call still running after 20 s becomes a job too. At most three jobs run at once in a chat.
- `game` (text, required): The game.
- `levels` (whole number): How much detail the bake keeps, 1 to 3: more gives finer detail in bounced light and a longer, bigger bake. If absent 3, or fewer for a wide level: 2 past 256 m across, 1 past 512 m.
- `rays` (whole number): How carefully each bit of light is worked out, 64 to 4096: more gives smoother light and a slower bake; 1024 clears soft patches from plain walls. If absent 256, or fewer for a wide level: 128 past 256 m across, 64 past 512 m.
- `scene` (text): The scene to bake; the one the game starts in if absent.

## `make_far_picture`

*Make a far picture.*

Takes a 3D model's far picture (an impostor, as Unreal's Impostor Baker or Amplify Impostors in Unity bake one: photos of the model from every side on one card, drawn for a few dozen triangles in place of the model once it is a few pixels tall) and shows it: a picture with the model as a player sees it on a 1080p screen at each of `distances` (top row) beside its far picture there (middle row), and one photo as taken beside the sheet of photos (bottom row), with the distance it fully becomes its picture (`switch_metres`), the triangles each far copy saves, the graphics memory its photos take, how many objects show it and whether the engine pictures it by itself (`automatic_would`). Name the `object` (its far_picture keys choose the photos, and `save` sets it) or the `model` (`save` sets every object showing it); import a model file first. `photos` (64, 144 or 256; 144 if absent) trades memory for a smoother turn, `quality` (32 to 256 pixels a photo) for sharpness, and `views` `all_round` adds photos from below for a thing seen from beneath. Without `save` nothing in the game changes; with `save` and a `reason` it keeps the photos as one picture in the game and sets each object's far_picture_sheet, far_picture_photos, far_picture_quality and far_picture_views to load it rather than take the photos as the game loads, and says how many bytes the game grew. A copy wearing a game material, or asking `far_picture` `never`, is left as it was. Compare the rows before saving: a far picture that looks wrong at the first distance wants more photos, a higher quality or a farther `far_picture_from`.

What it changes: changes the person's own game, live and undoable.

Input:

- `distances` (list of number): Up to 4 distances, metres, to show the model beside its picture at. The distance it changes over at, twice and four times it if absent.
- `game` (text, required): The game.
- `model` (text): The model asset to picture; `save` sets every object showing it. A model file the person gives is imported first, then named here.
- `object` (text): The object whose model to picture, as its `far_picture` keys ask; `save` sets this object. Give this or `model`.
- `photos` (whole number): How many photos over the upper half: 64, 144 or 256. The object's `far_picture_photos` if absent, else 144.
- `quality` (whole number): Pixels along each side of each photo: 32, 64, 128 or 256. The object's `far_picture_quality` if absent, else the engine's own (64 for a solid model, 128 for a tree).
- `reason` (text): Why, in plain words, for the change feed: needed with `save`.
- `save` (true or false): Keep the photos in the game as one picture and set the object (or every object showing the model) to load it, so the game doesn't take them as it loads. Without it nothing in the game changes.
- `views` (one of several shapes): `above` or `all_round`. The object's `far_picture_views` if absent, else the engine's choice (all round for a thing floating or sunk).

## `thin_game_lights`

*Thin overlapping lamps.*

Offers a smaller set of a 3D scene's decorative lamps that lights it the same, for a scene with many overlapping lamps whose frame is slow. It changes nothing: it returns `edits` to measure, then apply. Only point lights with `cast_shadow` false that stand still are changed; a lamp a script, module or screen names, another object's setting points at, or that has a script, behaviours, state, an animation, a moving body, its own data a script could read, a light bake, or moves or changes in the scene's first second (or at a shot's moment of `run`) stays as it is, listed in `kept` with why; when the game's scripts read or change lights without naming them (`set_light`, `light`, a `Brightness`, a tween of `brightness`, `set_setting`), every lamp stays. Lamps of different parents or colours are never combined: lamps held by separate room or control objects stay apart, so give each room's lamps their own parent. A lamp may be turned off (`light` none) or given a new brightness and `range`; a lamp that shows something (a shape, a label, an effect) keeps its place, and one that only gives light may move between the lamps it takes over from. `fit` and `held_out` give the light's mean and worst error before and after, in the places it worked from and in others, with whether any pool of light is lost or new light falls where it was dark. Before offering anything it checks other views, the game's camera and any `shots` before and after, and offers the edits only when every picture looks the same; the picture shows original, thinned and their difference eight times as bright with the worst square in red, worst view first. `plain_pruning` shows what turning off the weakest lamps alone would keep, for comparison. Then measure the edits with measure_game_frames `measure_only_edits` and `with_and_without` (a run times a stretch), offer them only when the frame is clearly faster, and apply them with apply_game_edits; take_back_game_steps undoes them. Give `shots` for shiny floors, corners, doorways or a night street, and a `run` with `at_second` for a moving character or an opened door. `lights` narrows it to those lamps; lamps that light too little of what its views see (too far from the busiest groups, or behind walls from them) are counted in `unseen` and need naming. `seconds` caps how long it searches for steps once its views are drawn (10 if absent, at most 60), and a call looks at up to four busy groups of lamps, so call it again after applying to reach the rest. A scene with no such lamps, or lamps already lean, gets no edits. Not available with the simple look.

What it changes: reads the game.

Input:

- `game` (text, required): The game.
- `lights` (list of text): Only these lamps, by object id, may change; every eligible lamp of the scene if empty. At most 1,000.
- `run` (text): A kept playtest run whose moments the shots' `at_second` name, so a check sees a moving character or an opened door.
- `scene` (text): The 3D scene; the scene the game starts in if absent.
- `seconds` (number): How long it may look, seconds: 10 if absent, at most 60.
- `shots` (list of object): Up to 6 more views to check the thinned lights from, beside its own views and the game's camera: shiny floors, corners, doorways, a night street. The set is never chosen from them.
