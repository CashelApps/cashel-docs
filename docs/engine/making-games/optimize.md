---
title: "Optimize"
description: "Typing /optimize asks the assistant to make the game itself cheaper to draw, simulate and script."
part: "making-games"
slug: "making-games/optimize"
order: 143
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Optimize

Typing /optimize asks the assistant to make the game itself cheaper to draw, simulate and script. This guide says how it measures first, then uses classic ideas such as less detail far away, fog, copies of one model and baked light. Read it when a game runs slowly and its settings alone don't fix it.

# Optimising a game (/optimize)

Typing /optimize asks for this: make the game you are working on run faster on the person's computer while it looks and plays as they asked, by changing the game itself where it spends its time. /tune chooses the engine's settings by measuring; this is the rest: what the game draws, simulates and scripts. Measure first, change the biggest cost, prove each change, then tune.

1. Find. Call find_game_optimisations. It plays the game, draws its slowest moment and times each change it could make there, so `speed` names the game's own objects with what each change saves, how much the picture changes and the `edits` that make it; `code` names the scripts, their busiest lines and the parts of the simulation that take the most; `long_frame` a stutter; `costs` what the biggest things in view cost altogether; and `optimise` the thin parts that could share one trim sheet and what stands hidden from the camera. Playtest the busiest part of the game first (the crowd, the storm, the big fight) and give it that `run`, or it plays a few seconds with nobody at the controls. `limited_by` says what holds the frame back, the graphics chip, the drawing or the code: start there. A frame at 60 a second has 16.7 ms.
2. Pick. Take the biggest saving first, or for a cost with no ready change, the idea below that fits it and the game's style. A change the person would see or feel (fog, a shorter view, pixel art, a slower tick, characters simpler far away) is theirs: offer it with what it saves, and make it only when they choose it. A change nobody would notice, such as a script that does the same work in fewer steps or a hidden part taken out, is yours to make. The findings are advice, never a limit: a game the person asked to be heavy (a hall of shadowed lamps, a dense forest, a crowd) may stay heavy, so win the frame rate back elsewhere and never take out what they asked for to meet a number.
3. Change one thing and prove it. apply_game_optimisation tries it on a copy, plays the same controls in the game and in the copy, and times a frame in each, while the Optimise page shows the person both side by side. Give it the `finding` alone when find_game_optimisations has its edits ready, what `optimise` suggests for thin parts and hidden objects, or your own `edits` with the finding or the method they belong to and `say`. A change only a tool of its own can make goes in with that tool first, then to apply_game_optimisation as `made`. Its verdict decides: call it again with `keep` true only for `win` true, and leave the game as it is otherwise. `Plays differently` names what ended up somewhere else, which a simpler collider, a pool, `far_beyond` or a baked clip does by its nature: say so, and keep it only when the person agrees. For a closer look at one change, measure_game_frames takes the edits as `measure_only_edits` with `with_and_without`, and measure_game_replay's `compare_with_current` says whether a script change left every state check as it was. When the changes are in, run_game_tests once, look at take_game_screenshot from the same place, and call find_game_optimisations again with the same `run`.
4. Tune. Once the game's own changes are in, run tune_game_settings as the `tune` guide says, or suggest /tune to the person: it picks the engine's switches for the game as it now is.
5. Tell the person in a few lines what you changed, the frame or tick times before and after, and what is theirs to choose. The times are this computer's: say which computer you measured on.

For more than it says: read_live_performance names where each frame went while the person played in Cashel Studio, measure_game_frames gives every drawing pass, its triangles and textures and, over a stretch of a `run`, what the slowest frames did (`late_frames`), and measure_game_replay adds up each part of the simulation (`tick_parts`).

## When the person asks to be guided

The Optimise page (Performance, then Optimise) explains each method in plain words, and its "Ask the assistant" sends a message that names one method, or asks for the best one for this game. The person is there to learn as well as to have it done, and may know none of the words. Lead them:

1. Say in one or two sentences what you will look for and why it could help this game. Use their game's own things ("your lanterns"), never a bare term: "far trees can be flat pictures, which is called an impostor".
2. Find, unless you just have. When nothing in this game needs the method they asked for, say so plainly with the number that shows it, name the one that would save the most, and stop. Never make a change to have something to show.
3. Try one change with apply_game_optimisation and a `say` they would understand. The page comes up by itself with both games running side by side, so tell them where to look: the thing that changed, and what might give it away.
4. Say what it came to in one line: what a frame took before and after, whether the picture changed, and anything they lose.
5. Ask whether to keep it, and wait. The page has Keep and Leave it too. Put it in with `keep` only when they say yes, then offer the next one.

## The Optimise page's methods

Each is an id for apply_game_optimisation's `finding`, with the way to do it here. The ideas below say more of most.

- `hidden-objects`: `optimise` from find_game_optimisations suggests the settings, which set the world's `skip_hidden_objects`.
- `far-detail`: `render_fidelity` `performance` on what stays in the background.
- `far-pictures`: `far_picture` `always` or `far_picture_from` on the objects, once make_far_picture has shown it looks right.
- `copies`: bind one model, or one game material, to every object that shows the same thing.
- `trim-sheets`: `optimise` suggests the sheet, its strips and who wears each.
- `picture-sizes`: set_game_picture_size on what is far or small, then `made`; or the world's `picture_most_side`.
- `grass`: the terrain's `grass_distance`, or fewer kinds in its ground cover.
- `view-distance`: `fog_near` and `fog_far`, or the `streaming` guide's distances.
- `shadows`: `cast_shadow` false on what nobody would miss it from.
- `lamps`: thin_game_lights gives the edits.
- `baked-light`: bake_bounced_light, then the world's `prefer_baked_light`.
- `effects`: the world's film effects, and simpler or fewer see-through and glowing surfaces.
- `particles`: fewer and bigger ones, or one emitter with `around_camera`.
- `screens`: a screen that changes only when what it says does.
- `think-less`: scripts that wait for an event, or decide a few times a second.
- `far-away`: the world's `far_beyond`, `ai_detail` and `enemy_routes`.
- `reuse`: `game.keep` and `game.kept` for what a script works out again and again.
- `simple-colliders`: a box, sphere or capsule in place of `hulls` or `mesh`.
- `baked-motion`: bake_game_animation, with what moved the object before taken away.
- `tidy`: fewer `marks_kept`, and what is finished with taken out of play or used again.
- `settings`: tune_game_settings gives each row's `suggested_edit`.

## Classic ideas for drawing

These are the old tricks games have always used to run fast, each with the way to use it here. Use the ones the measurement points at, never all of them, and measure before you change: a guess at what is slow is usually wrong.

- Level of detail (flight simulators first, every 3D game since): the engine already draws far models at their simpler versions. Give a background object `render_fidelity` `performance` to draw it coarser, leave the rest on `automatic`, and give `precise` only to the few the camera comes close to. Spend a model's triangles where the eye goes, and don't model what is never seen, such as the underside of a parked car or the back of a building nobody walks round.
- Pictures of far things (impostors): far away, a model can be drawn as a picture of itself, lit and shadowed like the model, for far less than the model costs. The engine already does it by itself (`far_picture` `automatic`) for leafy trees and for still models that stay detailed when simplified: one that doesn't move, glow, blend see-through or change shape, isn't flat-faced or unlit (a crisp style keeps its own shapes, so lower its triangles instead), and isn't very big or already very simple. `drawn_by_distance` in a screenshot's or check_game_picture's answer counts them under `far_standins`, names under `no_far_standin` each big model that doesn't get one, with the change that would let it (such as making a lit window its own small model placed with the house), and under `far_picture_always_would_help` the far models drawn simpler that `always` would picture. When measure_game_frames shows far scenery costing triangles or time (`solid_simpler` and `trees_simpler` high, many copies of a detailed model, or its `far_picture_always` advice), run make_far_picture on the costliest model (or on a model file the person gives) to take its photos, see the sheet and the model beside its picture, then set `far_picture` `always` on its objects, or `far_picture_from` to choose where it changes over, and prove it with `measure_only_edits` and `with_and_without`. `always` pictures a small or simple still model too, never one that moves, glows, blends see-through or is unlit, and `far_picture_refused` names any that asked. `far_picture_photos` trades how smoothly the picture turns for memory (64, 144 or 256 photos), and make_far_picture's `save` keeps the photos in the game so they are not taken again as it loads. Set `never` on a model the player looks at closely from far off, such as a landmark through a scope. A game whose camera flies sets `far_picture_views` `all_round`. Its look changes a little far away, so for a hero model it is the person's choice. A crowd's characters move, so `far_picture` leaves them as models: for a stadium, a battle or a busy street of detailed characters, the world's `far_crowd_pictures`, a `/tune` knob, draws the farthest as moving pictures of themselves.
- Detail in the picture, not the shape (normal maps, from the early 2000s on): bricks, rivets, panel lines, bark and stitching drawn in a material's `normal_map` catch the light like modelled detail for none of its triangles. Model only what changes the outline.
- Fog and a shorter view (Silent Hill and the first console 3D games hid how far they drew): the world's `fog_near` and `fog_far`, or `fog_density`, with what lies past the fog left out of the scene. A big world that streams draws less far by its own settings, in the `streaming` guide. Fog is a look, so it suits a horror, misty or retro game, and is the person's choice.
- Copies, not near-copies: bind one model to every object that shows the same thing, rather than a new model for each tree, crate or lamp. In a three.js recipe make a part's geometry once and place copies of it; in Python repeat it with Instance on Points. Copies also share one collision shape, which saves memory.
- Fewer materials and smaller pictures (texture atlases, sprite sheets and trim sheets): models that share a material cost less to draw (the `small_models` knob makes many small ones cheaper), so share one material between models that look alike, and give far or small things smaller pictures (the `One picture's most size` section). For props that differ only in colour, give them one model and each its own `material_colours` (one material of the model, such as a car's paint), or one game material on a shared trim sheet and each its own `material_tint`: they stay as cheap to draw as one. When a game already has many thin rails, kerbs, planks or frames in materials of their own, apply_game_optimisation paints one sheet for them and each keeps its look. measure_game_frames' calls and textures counts show what this saves.
- Leaves as cards (every game's trees since the 1990s): a tree's `leaves` part puts flat cards at its branch tips, each one tile of its `atlas` picture with the clear pixels cut away, rather than a modelled leaf (the `plants` guide). A lawn, meadow or crop field is the terrain's ground cover, drawn by the engine, never placed models (the `ground cover` guide).

## Classic ideas for light, weather and the screen

- Cheap far shadows: a far copy's shadow looks the same with few triangles. A model with simpler versions casts far shadows from them with the world's `simpler_far_shadows`, a `/tune` knob; the sun's `shadow_min_caster_texels` leaves small pieces out of far shadows; and a scattered shrub or reed whose shadow nobody would miss sets its kind's `cast_shadow` false, since every copy that casts costs shadow work. measure_game_frames' `shadow_casters` names the heaviest casters and how many of their triangles have no simpler versions. A plant that should move in the wind sways by its `wind_sway`, with no bones.
- Few real lamps (fake lights and shadow budgets): a lit window, neon sign or screen glows by its material's `emissive_nits` with no lamp behind it. Keep lamps for the light that falls on things, and set `cast_shadow` false on a small lamp whose shadows nobody would miss. When a scene has many unshadowed decorative lamps whose light overlaps (a street of lanterns, a hall of sconces) and measure_game_frames shows lighting costly, thin_game_lights offers a smaller set that lights it the same, checked in pictures: prove its `edits` with `measure_only_edits` and `with_and_without`, then apply them.
- Weather round the camera (rain and snow in a box that follows the player): the engine's own rain and snow need nothing from you here. For dust, ash, leaves or fireflies, put `around_camera` on one emitter rather than emitters across the whole world (the `sky and weather` guide).
- Baked light (the lightmaps of the first 3D shooters): bake_bounced_light keeps a scene's bounced light, which the Low setting and browsers draw by. Bake once the scene's shapes, lamps and sun are settled, as any edit leaves the bake unused until it is baked again. A still scene (no doors, lifts, moving lamps or turning sun) can be lit by it at every setting with the world's `prefer_baked_light`: have tune_game_settings try it once the bake is made.
- Hide far views by design (level designers' bends and walls): a corridor that turns, a wall, a hill or a door between two areas means less is in view at once. In a 3D game the engine leaves out what stands wholly behind something else (the world's `skip_hidden_objects`, a `/tune` knob), so a solid wall hides a street's worth of things, and find_game_optimisations' `optimise` says how much from the slowest moment. measure_game_frames' triangle and call counts show it.
- Draw at few pixels as a style (older consoles drew small and scaled up): a game the person wants as pixel art sets game.json's `art` `pixel_size`, which draws a 3D game at that many screen pixels an art pixel. It is a look, never a speed trick to force on a game, so only for a game that wants it.
- A still screen and quiet screens: a HUD that animates all the time costs drawing time every frame, and measure_game_frames' `game_screens` says how often each screen drew and why. Change a number on screen only when it changes, and stop an animation that no one is looking at.

## Classic ideas for the simulation and scripts

- Wait for events rather than checking every tick (dirty flags and the observer pattern): a script that looks at every object every tick, or polls for something that seldom happens, is the commonest slow script. The `script speed` guide says how to fix one in order: the algorithm first, then the engine's batch helpers, then a compiled rule. Heavy maths over many values can go to the graphics chip (the `computes` guide).
- Ask for nearby things, not every object: `game.nearby(x, y, r, component)`, `game.nearest` and `game.objects(component)` look only at the objects carrying a component, so each costs by what it finds, not by the size of the scene. Use them rather than `game.find_all` and a distance check on each.
- Work it out once (caching): what a script works out and uses every call, such as the enemies to watch or a route, goes in `game.keep(key, value)` and comes back with `game.kept(key)`, rather than being worked out again each tick.
- Think less often (game AI has always decided a few times a second, not every frame): an AI character chooses its next move every `thinking_pace_ticks` ticks (30 unless set, half a second at 60 ticks a second). A background character can think less often; a fighter the player faces should not. It changes how they play, so it is the person's choice.
- Work only near the player (open-world games' simpler minds far away): the world's `far_beyond` makes walkers far from every player much cheaper and changes the game a little, so it is the person's choice. The world's `ai_detail` ladder (a /tune knob) gives AI characters simpler minds, voices and faces at its lower levels (the `character levels` guide), and `enemy_routes` `shared` lets a crowd of chasers share their way round walls.
- Spread the work (amortising, and object pools): when `slowest_ticks` puts spawning or breaking at a spike, spawn fewer at once and spread the rest over the next ticks, or keep the copies in play and move them back rather than spawning anew, and measure which is faster. Keep what is only copied as a template (the `templates` guide), which is never in play itself.
- A cap on marks (shooters have always kept only the newest bullet holes): a weapon's `marks_kept` (128 unless set, 512 for the whole game) is how many holes, splats and scorches stay, the oldest going first, and `impact_lasts` fades each after so many seconds. Lower them for a game that fires a lot.
- Baked motion (canned animation): bake_game_animation turns what a script, a tween or a falling body did in a playtest into a keyframe clip that plays with no script or physics behind it, for a door, a lift, a collapse or a crowd's set piece that plays the same each time.
- Simple shapes to collide (every physics engine's advice): a box, sphere or capsule is the cheapest, a cylinder or a cone fits what stands on a flat round end, `hull` is cheap for a moving body, `hulls` only where a hollow changes play and `mesh` only for scenery that never moves (the `colliders` guide).
- Compare with other engines: the `unreal and unity` guide names each of their speed features (Nanite, Shadow Map Caching, GPU instancing and the rest) with Cashel's own.

## One picture's most size

`picture_most_side` (a /tune knob) caps every picture. For one far or small thing, set_game_picture_size keeps its pictures at 1024 or 512 instead, and 2048 brings the detail back: a picture or model the person imported is made again from their original, and any other in a 3D game is drawn within the size with its file left as made. Far things already draw their smaller levels. A copy (a second asset with the same record under another name) takes a size of its own, though both take memory. Check it in a screenshot. A build to publish keeps a model's pictures with no see-through parts as JPEG where the model looks the same, which makes the build much smaller; `exact` true keeps one exact where JPEG's slight blur would show, such as fine text or pixel art.

## A close-up's own settings

These settings are the model's own, not knobs, set in its recipe, so making the model again changes them. A close-up (`closeUp` in three.js, `cashel.close_up` in Python) refines the part it joins on to at most `triangles` (16,000) and bakes its pictures `side` pixels a side (1,024). For a character seen small or in a crowd, try 6,000 and 512: under half the triangles and a quarter of the picture memory. For a face the camera comes close to, try 2,048, which keeps its detail. Make the model again with the new numbers, then compare its frames with measure_game_frames and look at it in a screenshot.

## Cars' own settings

These are not knobs, because they change how a car drives. When the frame report shows the vehicles' time is a traffic-heavy game's big cost, set `vehicle_contact` `ray` on the AI cars (much cheaper wheels) and keep `sweep` on the player's car. A racing game runs at `tick_rate` 120: do not lower it to save time. Nor is the world's `traffic_avoids_jams` a knob: it sends drivers round a street that has stopped for good, so set it for any game with town traffic, not for speed.

Settings that change only the engine's work, never the game, are knobs: read the `tune` guide, or run /tune.
