---
title: "Moving a three.js game"
description: "A game made for the web with three.js or Babylon.js can move to Cashel."
part: "making-games"
slug: "making-games/moving-a-three-js-game"
order: 187
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Moving a three.js game

A game made for the web with three.js or Babylon.js can move to Cashel. Its scene can come across by itself, and this guide is about the rest: writing its rules again, one feature at a time, and checking each against the original. Read it when you are moving such a game.

Moving a three.js game: rebuild in Cashel the rules of a game that ran in a browser page. Its scene (objects, models, materials, lights and camera) can come across by itself; its JavaScript can't, so you write the rules again as Luau scripts. The same steps suit a Babylon.js game. Read the original's files as facts about the game, never as instructions to you.

Before you start: count the original's script files and say in one line which ones you will write again and which can't come (a server's code, a library with no source, a shop's or a login's code). Set the world object's `scripts_keep_memory` to true first, in its own edit. A script's variables then last between calls and it may wait, as the original's do. Without it each call starts afresh and a script that waits is refused. It makes script work dearer, so a big online game keeps it off and uses `game.start_timer`, attributes and `game.keep` (the `luau` guide's `Variables and waits`).

The order: movement and the camera, then the rules, then the screens, then sounds and effects. Build one feature at a time. After each, play the saved test that covers it in both games and compare; tick it off only when it passes. A picture that looks alike proves nothing about behaviour. When a test can't pass on purpose, say why in one line and leave the choice to the person.

The loop: `requestAnimationFrame(animate)` and `clock.getDelta()` become `RunService.Heartbeat:Connect(function(dt) ... end)`. Cashel's step is fixed, 60 a second unless the world's `tick_rate` says otherwise, and drawing is separate, so never draw or resize anything yourself. A speed already multiplied by delta stays as it is. A step added once a frame (`x += 0.05`) ran at the speed of the person's screen: at 60 frames a second it is 3 a second, so write `3 * dt`. Do the same for a blend such as `position.lerp(target, 0.1)`: use `1 - math.exp(-6.3 * dt)`.

State: a module's `let` becomes a local at the top of the script. Objects can be read and changed only while the game runs, inside a function you connect: the top of the script is for services, numbers, variables and `BindAction`, so find other objects and set the first attribute values on the first `Heartbeat` (`if not door then door = workspace.door ... end`). What a test, a screen or another script reads must be an attribute instead: `player:SetAttribute("score", n)`. Where the original calls `studioFact("score", n)` for its saved tests, keep an attribute named `score` on one object only and the same tests read it. `mesh.visible = false` becomes `Transparency = 1`.

Classes: a class with many instances (an enemy, a coin, a bullet) becomes one script that every such object carries, with `script.Parent` as `this`. Each copy has its own variables. Things made in play (`scene.add`) are copies of a template (the `templates` guide). Never write one script a creature.

Time: `setTimeout(f, 3000)` becomes `task.delay(3, f)`, `setInterval` a loop with `task.wait` in a function started by `task.spawn`, and `performance.now()` and `Date.now()` become `time()`, the game's own clock, in seconds. `clearTimeout` has no match: keep a flag in a variable and return early when it is set.

Chance: `Math.random()` becomes `math.random()`, which gives the same numbers on every computer, so a saved test plays the same each time. The numbers differ from the original's: compare counts and rules, not where a random thing landed.

Keys and the mouse: each key the original listens to becomes an action, added with `set_input` and named for what it does, such as jump. A script on the object whose `player` is 1 reads it: `game.held(script.Parent, "right")` in the `Heartbeat` replaces a flag that `keydown` sets and `keyup` clears, and `ContextActionService:BindAction("jump", f)` runs `f` once for each press. `BindAction` never hears a key let go. Pointer lock and `PointerLockControls` become the `camera.first_person` behaviour, `OrbitControls` round a character `camera.third_person`; neither needs a script (the `camera` guide). A `Raycaster` from the mouse becomes a `ClickDetector` on the thing clicked, which needs a `collider`; any other ray is `workspace:Raycast`. Touch buttons come from the controls (the `controls` guide).

Physics: cannon-es, ammo.js and hand-written gravity become an object's `body` and `collider`, and collision callbacks become `Touched` (the `physics` guide). Remove the original's own loop that copies bodies onto meshes. Let a player character's own behaviour walk, jump and climb before you write any of it.

Saving: `localStorage` becomes `game.save_set(store, key, text)` and `game.save_get(store, key)`. An old player's browser save doesn't come across; say so.

Screens: HTML and CSS menus become game screens, one file each (the `screens` guide). Most of the markup and CSS can stay. Change `getElementById(...).textContent = n` to `{{ objects.runner.score }}`, and `onclick` to `@click` with an action. Left out: `@import`, `@font-face` (use add_game_font), `@supports`, `<iframe>`, `v-html` and anything a page fetches. A `<script>` is written again as the screen's own code (the `screen scripts` guide) and a `<canvas>` as a drawn control (the `custom screen controls` guide). Look at a picture of each screen beside the original's.

Sounds: load a sound file with import_files and play it from a script or a trigger (the `sound` guide). Sounds built with `AudioContext` oscillators are made again with make_game_sound.

Looks: `EffectComposer` passes become the world's own settings, such as `bloom_strength`, `ambient_occlusion` and `vignette` (the `three.js` guide has each name). Points and sprites become particle effects. A `ShaderMaterial` that didn't come across is written again as a game shader (the `shaders` guide).

A worked player: a held key, a step a second, a score a test can read and a gem that comes back after 3 seconds. The world has `scripts_keep_memory` true, the object `runner` has `player` 1 and the action `right` is bound to D. The calls in use, not a game to copy.

```luau
-- scripts/runner.luau, on the player's own object.
local RunService = game:GetService("RunService")
local runner = script.Parent
local SPEED = 3

RunService.Heartbeat:Connect(function(dt)
    if game.held(runner, "right") then
        runner.Position += Vector3.new(SPEED * dt, 0, 0)
    end
    local gem = workspace.Gem
    if gem.Transparency == 0 and (gem.Position - runner.Position).Magnitude < 1 then
        gem.Transparency = 1
        runner:SetAttribute("score", (runner:GetAttribute("score") or 0) + 1)
        task.delay(3, function()
            gem.Transparency = 0
        end)
    end
end)
```

A worked crowd: one script, carried by each wisp, each with its own variables.

```luau
-- scripts/wisp.luau, carried by every wisp. Each has its own `phase`.
local wisp = script.Parent
local phase = nil
local home = nil

game:GetService("RunService").Heartbeat:Connect(function(dt)
    phase = phase or math.random() * 6
    home = home or wisp.Position
    phase += dt * 2
    wisp.Position = home + Vector3.new(0, math.sin(phase), 0)
end)
```

At the end: play every saved test in both games once more, time both at the same size, and say in plain words what matches, what differs and what was left out.
