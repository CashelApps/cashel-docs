---
title: "Luau"
description: "Luau is the scripting language Cashel games use, the same one Roblox uses."
part: "making-games"
slug: "making-games/luau"
order: 17
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Luau

Luau is the scripting language Cashel games use, the same one Roblox uses. This guide gives common script patterns, worked examples and the full list of game calls. Read it before writing any script.

Scripts: write the game's own code, using engine behaviours where they fit. A script is a file `scripts/<id>.luau` named by an object's `script` in its scene file or by a game rule; attach it to an object with the `use_script` edit, not `set_setting`, and connect its events at top level. Unless the world's `scripts_keep_memory` is on (the `Variables and waits` section of the `luau` guide), a script's own variables start fresh every call and it cannot wait. Keep an object's changing values in its shared state, and what the game's scripts work out once and use every call (the enemies to watch, a plan, a support script's orders) with `game.keep(key, value)`, read back next call with `game.kept(key)`: any text, number, true or false, or table of them, under a key of up to 50 bytes, up to 64 KiB in all, shared by the game's scripts, saved and rolled back with the game and undone with a call that stops; `game.keep(key, nil)` forgets one. Each read of a kept table costs work by its size, up to 3 million a kilobyte (the `script speed` guide), more than a call online may use for half of one, so keep a big table in parts under their own keys and read only what a call needs. Use game time rather than a wall clock so every machine can replay the same game. Shared code belongs in a module; keep changing state outside it, unless the world's scripts keep their memory (`Variables and waits`). An AssemblyScript script may instead be `scripts/<id>.ts`; the `assemblyscript` guide explains how to write and compile one. AssemblyScript 0.28.20 cannot read a call after `<` whose name is a word such as `get` (`a < o.get(1)`): flip the comparison or read the value into a local first. Prefer an event, timer, tween, behaviour or one rule over many objects to a per-tick script on each object.

When you update a game people already play, put new content in the scene so it appears in worlds already started. The start-up hooks `on_start` and `game.Loaded` run once when each world begins. To add content through a script, run it during play and check whether the content is missing before creating it.

Script cost and budgets: Find costly scripts in a playtest's diagnostics.scripts_time and speed one up with the `script speed` guide. Each tick shares a work budget and each call may use at most a quarter of it, or the world's `call_share` of it (25 to 100 percent); the limits depend on the tick rate, the world's `script_share` (5 to 50 percent of a tick's time, 25 unless set) and how the game is played. After a playtest, its `diagnostics` gives this game's `tick_work_budget` and `call_work_budget` as played alone, and `online_tick_work_budget` and `online_call_work_budget` for the same game played online with `online_preset` `action` or `duel`. For example, at 60 ticks a second a game played alone has 41.66 million work in a tick and 10.415 million in a call; online in `action` or `duel` a tick has 4.62 million work and a call 1.155 million. A game that is only ever played alone can give up online play for the whole tick with the world's `offline_only`, set only after the person says yes (the `online play` guide says when to suggest it and how to ask): its playtests then give the alone budgets as its budgets, and going past the online ones only warns. Find objects by what they are, not by looking at every one: `game.find(kind)` gives the first object made from a document object and `game.find_all(kind)` every one. Use `game.first_object(component)` for just the first live object carrying a component, or nil. `game.objects(component)`, `game.nearby(x, y, r, component)` and `game.nearest` with a component look only at the objects carrying it, so each costs by what it finds, not by the scene. What a script costs: every hook call has a fixed price even when it only reads a value, so a thousand tiny per-object hooks can cost more than one rule doing the same work over a group. A nonempty `on_tick` runs for every live copy carrying that script, at the game's tick rate; declaring a hook does not make its reads free. Prefer an event, timer or tween when the value changes occasionally. Keep engine-timed work in its native behaviour: camera behaviours keep mouse look responsive, and weapon behaviours judge hits fairly online; a per-tick movement or shooting script is not a replacement for those abilities. For a group, collect its current handles with `game.objects("health")`, read `game.get_many(handles, "health.points")`, compute the values together and write `game.set_many(handles, "health.points", values)`. `game.positions(handles)` and `game.velocities(handles)` each return three parallel arrays (x, y and z), in handle order, rather than one table per object. Keep the handles and value rows aligned, and refresh a changing group rather than saving stale handles when objects spawn or leave. For a moving crowd, use its shared component or kind once per update instead of finding each numbered name. For example, `local ids = game.objects("traffic")`, then `local xs, ys, zs = game.positions(ids)`. Compute the new entries by index and call `game.set_positions(ids, xs, ys, zs)` once. Group independent moves and keep the order of any gameplay effects. Split large groups across calls or ticks to stay inside the measured budgets, and use the generated `api` guide for exact types and refusals. Grouped calls cost less per object; they don't remove work or the per-call limit. Use this game's playtest `diagnostics.scripts_time` and the `script speed` guide to measure both the individual-hook and grouped versions, checking the game still plays the same; never assume one universal microsecond cost. A stopped call is undone with everything it changed and kept, and the same call the next tick stops the same way, every tick; its fault says where its work went (its costliest game functions and its own code), so look once and keep what you found, and split heavy per-tick work across rules and ticks; use the profile's `largest_play_call` to find the largest call during play separately from start-up.

Actions and packs: A player's action is transactional: if it fails, its changes and saves roll back. An error can explain to the player why an action such as buying or crafting was refused; put `{note}` in a screen object's text to style that message in the game. What an object's `pack` carries is the engine's, not shared state: count, give and take it with `game.pack_count(object, item)`, `game.pack_give(object, item, count)` and `game.pack_take(object, item, count)`, an item named by its object's id, so a script's loot or crafting and the engine's `recipe`, `trader` and `build.piece` share one pack; a give or take is all or none and says whether it happened.

Faults, API and debugging: playtest_game shows script faults and their lines. Read the `api` guide for the generated script API and its exact types and errors, and read the `script meshes` guide first when building meshes during play. A component needs at least one field: use a one-field component to mark objects, or find them by `game.kind`. The negative number `game.spawn` or `game.spawn_xyz` returns lasts only for that call. In that call, set the copy up before it enters play with `game.set`, `game.set_value`, `game.set_size`, `game.set_rotation`, `game.set_velocity` and `game.set_velocity_xyz`, as you would an object in play, in the order you call them: a bullet is `local b = game.spawn_xyz("bullet", x, y, z)` then `game.set_velocity_xyz(b, 0, 0, -40)` in the same call, and leaves the gun already flying (its kind needs a dynamic body; `game.set_anchored` on the copy counts only once it is in play). Keep no copy's number past its call: a later call or tick may find it names another copy, or none, and a whole-number field with minimum 0 would keep 0. Give copies a component and find them later with `game.objects(component)`, or use `game.kind`. People the game runs, such as guards, workers, rivals and townsfolk, are AI characters (the `set_ai_player` edit, or `talking_character` for one the player talks with in its own words): the engine picks among the moves you give them by what they sense, keeps their routines, checks their talk and reports in every playtest what each one pressed. Monsters and animals that only patrol, chase or flee can instead carry the `enemy` behaviour, or in 3D the `creature` behaviour (the `zombies` guide). Read the `ai players` guide before writing one in a script, and keep scripts for the game's own rules. The `ai` guide says which piece fits which job. Every name a script may call is in the `api` guide, generated from the engine: read `api` for its pages and `api <name>` (such as `api game.spawn` or `api Part.Touched`) for one name's exact type, parameters and errors, and never write a call it doesn't have. Debug scripts with print, warn or game.log and read playtest_game's diagnostics before adding temporary shared-state fields. Faults name scripts/\<id>.luau or modules/\<id>.luau and a line when known: read that source with read_game_file. A script error also gives `stack`, the functions that led to it with the innermost first, and `values`, what the failing function's variables held at that moment (`speed = nil`): read both before adding a print to find out. A local that only ever holds one written number, text or true/false isn't in `values`: the script's own line says it. Of the same mistake on several objects, the first fault has them. The profile counts deterministic script work, total calls, the largest call and budget stops, each work figure also in milliseconds on the work meter (its `_meter_ms` fields: 10,000,000 work is 1 ms, the same on every computer), with each script's time a tick on this computer (`median_ms`, `p95_ms`); scripts_time says whether they fit the frame and why the busiest are slow. replay_game_moment shows originals and copies by stable uid and document source. For more evidence follow its faults_from/fault_text_from, logs_from, profile_from, checks_from and objects_from cursors; checks_kind selects play, sync or advice evidence. report_field pages omitted notes, problems, players, dropped checks, not_covered, characters or talk_lines from that same run. To see how something changed over a run, ask for up to 8 moments in one call, which replays the run once: {"game":"g","run":"run-3","moments":[{"at_second":52,"objects":["car"]},{"at_second":60,"objects":["car"]},{"at_second":68,"uid":12,"reading":true}]}. Fault totals count faults the log had no room to keep, so a page cannot hide a script failure. A full log is reported without inventing a game failure. Shorter runs capture a log flood's later messages. To verify a window recording, keep its .recording file in the game's recordings folder beside its document and give that filename as run in replay_game_moment, with no at_second or moments, to verify the whole recording. The replay uses the game's current models and reports any skeleton mismatch.

### Variables and waits

A world whose `scripts_keep_memory` is true runs Luau much as Roblox does. A variable kept outside a function keeps its value from call to call, a table kept there keeps what is put in it, `task.wait`, `wait`, `task.delay`, `delay` and an event's `Wait` pause the running function and carry it on later, a `Connect` or `Once` made inside a call keeps listening, and `Disconnect` stops one. Each object that carries a script has its own copy of those variables, as each part does in Roblox: `local open = false` in the script of forty doors is forty doors' own. A rule's script has one. The Studio turns the setting on for every scene's world when it saves a script that changes such a variable, writes into such a table, waits or connects inside a call, and says which script, which line and why. It never turns the setting off, and a world set false by hand stays false, where those scripts are refused or stop when they run. Off, every call starts from the scripts as they loaded, and only object values and `game.keep` last.

To share something on purpose, keep it in a module: `require` gives every script the same one, so a variable its functions change, or a table it returns, is one for all of them. An attribute of one object they all look up and `game.keep` are shared as well. A script with `on_before_step`, `on_after_step` or `on_show`, which run once for all its objects, keeps one copy for them all. When a change writes a module or script whose variables several objects share, the Studio names them and says how many objects of the scene do, not counting copies made in play. An object's copy runs its script from the top at the object's first call, so make a big table once in a module, not at the top of a script a thousand doors carry; the top also runs once for no object, as the game loads, so count or list objects in a module from a function the game calls. An object that leaves play, that a round puts back or whose region stops playing loses its copy and its waits, and starts afresh. A table may be keyed by a player or a part, which is the same key in every call: use what an event gives or `script.Parent`, not a name written out such as `workspace.Wall`, which stands for every object made from it. Take a player's entry out in `Players.PlayerRemoving`, and a part's when it is destroyed.

Waits are counted in ticks. `task.wait(seconds)` pauses for at least one tick (one when left out or 0) and at most a year, then gives the seconds that passed; `wait` gives `time()` as well. A wait works only inside a function the game calls, such as an event's function or `Heartbeat`, never while the script loads, and not in a `BindAction` function, a metamethod or a sort's comparison, where `task.spawn(function() ... end)` starts the part that waits. `task.delay(seconds, fn, ...)` calls `fn` later as a call of its own, dropped if its object has left play by then. `task.spawn` calls a function straight away, and when that function waits, the caller carries on; `task.defer` calls it once the function that asked has ended. All three give back the thread, and `task.cancel(thread)` calls it off while it waits: keep it in a variable, as in `closing = task.delay(3, close)`, and cancel it when the player comes back. A thread that has already ended is left alone, and one that is running can't be cancelled. Each object has at most 64 functions waiting and makes at most 64 connections inside calls, a rule's script 1,024 of each, and the whole game has at most 16,384 waiting. The one past a limit stops with an error that says what to write instead. A playtest's `waiting` lists what still waits at its end, by script and line, and `replay_game_moment` what waited at any moment.

What the scripts keep is game state. Rewinds, replays, saves and players joining late carry it, and every player's copy keeps the same. An edit while the game plays starts only the scripts it changed again, with those that `require` a module it changed: their variables are as they load and their waits end, and every other script keeps its own. The edit's answer names them. An edit that adds, renames or takes out an object, value, action, sound or module starts every script again, and so does a world opened after an engine update, so keep in a variable only what the script can work out again. What a player earned, such as points, an unlocked door or a quest step, belongs in the object's attributes, `game.keep` or `game.save_set`.

Kept memory costs speed. With the setting on, every script call does more work, so a busy world's tick can take a few times as long, and once one script needs it the whole world pays. A small game rarely notices, but a big online game near its budget can leave the setting off and use timers (`game.start_timer`), object values and `game.keep` instead of waits and variables. A kept world plays online on every preset. On Action and Duel a tick's script budget is much smaller, about a ninth of what a game played alone has: compare a busy tick with `online_tick_work_budget` in the playtest diagnostics. In a persistent world, or with `online_runs` set to `own` or `own_and_launched`, a tick keeps the whole budget a game played alone has. `multi_core_scripts` does nothing in a kept world, and an AssemblyScript script starts fresh every call either way.

The Studio's check can miss a table changed in a roundabout way, such as through a function that was handed the table. If what a script changes is gone again at its next call, set the world's `scripts_keep_memory` true yourself.

### A door, a trap and a cutscene that wait

Three scripts written for this guide, each for a world whose scripts keep their memory: the calls in use, not a door to copy. The door and the trap each declare their value (`open`, or `ready` starting true) in the game's shared state, and the cutscene is a rule's script, whose variable the whole game shares.

```luau
-- scripts/door.luau: the door turns see-through and lets players pass for three seconds.
-- Every door runs this one script, and each has its own `open`.
local Players = game:GetService("Players")
local door = script.Parent
local open = false

door.Touched:Connect(function(other)
    if open or not Players:GetPlayerFromCharacter(other) then
        return
    end
    open = true
    door.CanCollide = false
    door.Transparency = 0.7
    task.wait(3)
    door.CanCollide = true
    door.Transparency = 0
    open = false
end)
```

```luau
-- scripts/trap.luau: the plate glows a warning, strikes a second later if anything
-- still stands on it, and is ready again five seconds after that. Every trap runs
-- this one script, and each has its own `ready`.
local trap = script.Parent
local ready = true

local function rearm()
    trap.Color = Color3.fromRGB(90, 90, 90)
    ready = true
end

trap.Touched:Connect(function()
    if not ready then
        return
    end
    ready = false
    trap.Color = Color3.fromRGB(255, 140, 0)
    task.wait(1)
    if #trap:GetTouchingParts() > 0 then
        game.emit_with("trap_struck", { by = trap })
    end
    task.delay(5, rearm)
end)
```

```luau
-- scripts/opening.luau, the game's rule: a three-step opening when the first player joins.
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local played = false

Players.PlayerAdded:Connect(function()
    if played then
        return
    end
    played = true
    local lamp, gate = workspace.Lamp, workspace.Gate
    TweenService:Create(lamp, TweenInfo.new(1), { Brightness = 6 }):Play()
    task.wait(1.5)
    TweenService:Create(gate, TweenInfo.new(2), { Position = gate.Position + Vector3.new(0, 4, 0) }):Play()
    task.wait(2)
    game.emit("opening_done")
end)
```

### From Roblox-style Luau to Cashel

- a checkpoint and lap counter: `race` on every racer counts its laps and places it ({player-1.race.position} of {player-1.race.of}), and save points keep checkpoints and respawns, without a script
- a script attached to a part: a file `scripts/<id>.luau` attached with `use_script`, or a rule for the whole game
- a pressure plate releasing when another part leaves: connect `script.Parent.TouchEnded` while the script loads; the callback receives the other part. Read `script.Parent:GetTouchingParts()` there: the plate is up once it is empty. A part a script removes while hearing events ends its touches on the next tick, with its Parent nil
- finding parts in an area: for a healing zone, capture point or blast use `workspace:GetPartBoundsInBox` (turned by its CFrame), or `GetPartBoundsInRadius` with `OverlapParams.new()`, to find parts by their bounds, and `workspace:GetPartsInPart` for exact shapes. OverlapParams include or exclude up to 32 parts and cap the answer with MaxParts. Each question costs about a ray, and an exact one more per mesh part it tests, so ask once a tick, not once per object
- a thrown spear, a wide sword swing or whether something fits: sweep a shape instead of casting a ray, which is a line and slips through gaps a body won't: `workspace:Spherecast(position, radius, direction, params)` moves a ball, `workspace:Blockcast(cframe, size, direction, params)` a box turned by its CFrame, and `workspace:Shapecast(part, direction, params)` the part's own shapes from where it stands. Each answers a RaycastResult (`Instance`, `Position` met, `Normal` out of it, `Distance` the shape moved) or nil, and `direction`'s length is how far it goes. A shape that starts touching or inside something meets it at `Distance` 0, unlike Roblox, so `Distance` 0 means it doesn't fit there, and a swing from the hand leaves the wielder out with the params' filter. Use `Spherecast` for thrown things and wide swings, `Blockcast` for 'would it fit'. A sweep costs about four rays

### State and signals

- state kept in local variables between callbacks: in a world whose `scripts_keep_memory` is on, which the Studio turns on when it saves a script that needs it, a variable kept outside the function keeps its value (the `luau` guide's `Variables and waits` section), and each object that runs the script has its own. Keep what other scripts read, or what a player earned, in shared state, which also outlasts an engine update. An attribute can create a value without a declaration; quote its name and keep the same value kind on later writes: a number, true or false, a `Vector3` (a 3D position in a 3D game), a `Color3`, another object, or text. One set to an object (`turret:SetAttribute("target", enemy)`) gives the object back, and nil by itself once that object leaves play; set nil to clear it. A text attribute, first set to text such as `SetAttribute("owner", "")`, also holds a table or list of plain values with `Vector3`s, `Color3`s and objects in play inside (a quest log, an inventory, a route), read back as a new table by `GetAttribute` and as that list by a screen (the `screen lists` guide); one object keeps at most 384 bytes of text across its text attributes, so keep longer or private data with `game.keep`. A `Vector3` attribute is kept within 16,383 of the middle on each axis, and other players see it to 1/64; a `Color3` comes back in steps of 1/255, so compare a colour read back with a small tolerance, not `==`
- a BindableEvent, RemoteEvent or signal that passes arguments: make it in each script that uses it with the same Name, which is what the scripts share: `local scored = Instance.new("RemoteEvent") scored.Name = "Scored"`. A rule hears `scored.OnServerEvent:Connect(function(player, points, at) ... end)` when the script of the object a player controls calls `scored:FireServer(3, part.Position)`; `scored:FireClient(player, ...)` and `FireAllClients(...)` reach `OnClientEvent` in the script of each player's character, and a `BindableEvent`'s `Fire(...)` reaches its `Event` in every rule and in the firing object's own script. Connect while the script loads. The arguments arrive as they were sent: text, numbers, true or false, nil, a `Vector3`, a `Color3`, an object in play or a table of them, up to 1,024 bytes in all; a function can't be sent. An event lasts that tick only, so write what must last into an attribute, and each counts towards `game.emit`'s 64 events a tick, `FireAllClients` once for each player. Without an event object, `game.emit_with("scored", { by = part, points = 3 })` raises one with data, read with `game.event_data()` in each hearing script's `on_event(self, name)`

### Speed, walking, waits and input

- a speed boost, a slow zone or a low-gravity hop: `Humanoid.WalkSpeed`, `JumpHeight`, `JumpPower`, `MaxSlopeAngle` and `GetState`: set them on the character's `Humanoid` as the game plays. `WalkSpeed` is its walking behaviour's `walk_speed` (`platformer.move`'s `run_speed` in 2D, `topdown.move`'s `speed` seen from above) in metres a second, tiles in 2D, not studs, so Roblox's 16 is about 4.5; `JumpHeight` is `jump_height` in metres; `JumpPower` sets the height a jump leaving the ground that fast reaches under the world's gravity; `MaxSlopeAngle` is `max_slope`, the steepest ground it walks up, in degrees. A change is game state from its tick on, on every player's copy, kept by saves, replays and rewinds, and the character keeps its seat and its camera. `game.set_setting(character, "air_control", 0.8)` changes any other setting of the behaviour, as it does most settings of any object (the `live settings` guide), and `nil` gives one back: keep when a boost ends in an attribute, `hero:SetAttribute("boost_until", game.time() + 5)`, so a save keeps it. A value outside the setting's range stops the script and keeps the old one. Writing the value it already has costs nothing, but each real change costs a little, so change it when the game changes, not every tick; a copy from `game.spawn` starts from the game's own values, and a `Clone` from its original's as they are. `humanoid:GetState()` says what it was doing as the tick began: `Enum.HumanoidStateType.Running` on the ground, `Jumping` rising, `Freefall` falling, `Climbing`, `Swimming`, `Seated`, `Physics` knocked limp and `Dead` out of play. `FloorMaterial` isn't offered: cast a ray down and read its `Material`
- a scripted character walking somewhere: `Humanoid:MoveTo` and `Humanoid:Move`: `humanoid:MoveTo(position)` or `game.walk_toward(character, x, z, speed)` walks a 3D character with `character.move` that no player, AI or routine moves, by its own walking, as a stick held that way: it slides along walls, steps up kerbs, faces its way and plays its walk (its run when `speed` is above its `walk_speed`). Never move such a character by setting its position each tick, which teleports it through things. The walk ends within 0.3 m of the place or after 8 seconds, so ask again on the way, and `game.walk_toward` answers the metres left. `humanoid:Move(direction)` walks it along a direction; a zero one stops it. `humanoid.Jump = true` or `game.jump(character)` makes it jump as its player's press of jump would, or gets it up from its seat. To walk it round walls, over gaps or up ladders, follow a path (the `finding the way` guide). An AI character takes `game.order`'s `go_to` instead (the `ai orders` guide)
- a dash, a dodge roll, a slide, a vault, a wall run, a zipline or a grappling hook: setting `AssemblyLinearVelocity`, a `LinearVelocity` or a `CFrame` each frame: `game.move_character(character, x, y, z, facing_x, facing_z, crouched)` asked every tick moves a 3D character with `character.move` by that velocity in metres a second in place of its walking and its fall, and is still stopped by walls and floors; the first tick you don't ask, it walks on from the speed you left it. Add the fall yourself for a jump or a wall run (`y` less 9.8 a second each second), turn it with the two facing numbers, and make it low with `crouched`. It moves a player, an AI character or a scripted one alike, online too. Never do it by setting a position each tick, which goes through walls. For a whole set of such moves with their poses and a map of where a player can go, offer the Parkour plugin
- waiting in a callback: `task.wait(seconds)` inside the function, in a world whose `scripts_keep_memory` is on, which the Studio turns on when it saves a script that waits; a big online game near its budget can leave it off and instead store the deadline in shared state and check game time when the event is next relevant
- a full turn or continuous spin: orientation tweens take the short way around, so use a rotation clip or derive the pose from game time for a full spin
- a mesh built during play: read the `script meshes` guide first
- a picture drawn during play: read the `script pictures` guide first
- a script playing model clips: read the `animation` guide first
- input from one player: declare controls for the game and bind them in the controlled object's script; the callback does not receive a Player

The `luau parts` guide teaches placing and highlighting parts. A script is load-checked as part of a finished scene that uses it; until then its write says it was not load-checked. Guides for scripts: `physics` (pushes, joints, anchors, gravity, collision groups and how hard things hit), `object data` (a game's own data on objects and models' glTF extras), `data assets` (a game's own kinds of data its scripts read by name: weapons, items, enemies, quests), `script speed` (measuring scripts and making a slow one faster), `show box` (swinging capes and hair after the animation, one-frame pieces and sounds, on the drawing computer only), `connectors` (a game reading and changing the person's live data through their connectors as it plays), `live inputs` (microphone, clock, phone tilt or webcam in a game played alone), `scenes` (a game of several stages: changing between a menu, levels and an end screen), `live settings` (a script changing an object's settings, model or material in play: power-ups, upgrades, harder waves), `regions` (far places in one game, each played from its own middle, and crossing between them: orbits, planets, caves); read one before using what it covers.

A small script: scripts/plate.luau, which a plate carries as its script attachment:

-- scripts/plate.luau: the first player to step on the plate makes the lamp glow brighter.
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local plate = script.Parent

plate.Touched:Connect(function(other)
    if Players:GetPlayerFromCharacter(other) and not plate:GetAttribute("pressed") then
        plate:SetAttribute("pressed", true)
        local glow = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        TweenService:Create(workspace.Lamp, glow, { Brightness = 8 }):Play()
    end
end)
