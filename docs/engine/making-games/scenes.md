---
title: "Scenes"
description: "A game can have several scenes, such as a title menu, each level and an end screen, and one plays at a time."
part: "making-games"
slug: "making-games/scenes"
order: 105
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Scenes

A game can have several scenes, such as a title menu, each level and an end screen, and one plays at a time. This guide covers making them, changing from one to the next, and what a player keeps on the way. Read it when a game has more than one stage.

Scenes: a game can have several, each a stage of its own: a title menu, each level, a boss's arena, a house's inside, an end screen. One plays at a time. Changing scene clears the one in play away whole (its objects, physics, sounds, timers and shared state) and starts the next one fresh from the game's own files, so a level played again is as it was made.

Which to use: a scene for a stage that starts fresh each time; a region (the `regions` guide) for far places of one world that keep what happened in them, crossed with nothing lost; copies of one object for one thing placed in many spots. A pause menu, a score or a shop drawn over the game is a screen (the `screens` guide), not a scene.

Screens stay over every scene: `game.scene` in one is the id of the scene in play, so `v-if="game.scene == 'cave'"` on a part of the HUD shows it in that scene alone. A button that changes scene presses a control, `@click="press('go', 'cave')"`, and a rule reads it with `game.pressed_with(object, "go")` on an object the player controls, checks the id is one of `game.scenes()`, then calls `game.load_scene`. Rules wait while a pause or start screen stops the world.

Making them: write scenes/\<id>.json for each, or use the edit `create_scene`. Every scene is whole by itself, so give each its own World object, light, ground, camera and a player object for every player the game takes, and give every World the same `tick_rate`. Ids are unique in the whole game, so call the heroes `hero-cave` and `hero-town`. Rules, scripts, controls, materials, assets and declared state are the game's, shared by every scene. The game starts on `start_scene` in game.json (the edit `set_start_scene`), or on its first scene. The edit `describe_scene` gives a scene a `kind`, a word of the game's own such as `menu` or `level`, and a `description`.

Changing scene: a script calls `game.load_scene(scene, carry)` with a scene's id or exact name, and the game changes once that tick has ended. Only these cross: what `game.keep` kept, what `game.save_set` saved, the players and their seats, the clock, and `carry`: text, a number, true or false, or a table of them, at most 16 KiB. Put the score, lives and what the players hold in one of those; anything in shared state goes with the scene. Naming the scene in play starts it again, which is how to play a level again after losing it. `game.restart` starts the whole game again instead.

Hooks a rule may have: `on_scene_exit(to)` runs once as the old scene's last tick ends, the last chance to `game.keep` something. `on_scene_enter(from, carry)` runs once in the new scene, after every rule's `on_start` and before its first tick: put the players by the door they came through. The scene a game starts on runs `on_start` only. Neither hook may change scene. Every rule runs in every scene, so a rule for one begins its hooks with `if game.scene() ~= "cave" then return end`: `game.find` refuses the id of an object only another scene has.

Asking: `game.scene()` is the id of the scene in play and `game.scene_name(scene)` the name people read. `game.scenes(kind)` lists the ids in the game's order, only those of a kind when given one, so a level list or "next level" needs no names in the script. `game.scene_from()` and `game.scene_carry()` say what `on_scene_enter` was given for as long as the scene plays, and `game.scene_to()` where this tick has asked to go.

No wait at the door: `game.preload_scene(scene)` gets a scene's models, pictures and sounds ready in the background. Call it as the player nears the door or the level's end. It never changes the game, and each scene made ready takes memory.

Online, everyone changes scene together, on the same tick. A saved world opens in the scene it was saved in, and a player who joins late comes straight into it. The game's `ending` is judged in the scene that has the objects it names, as each tick ends: change scene once `game.ending()` says won or lost, never on the tick that reaches the goal. Its time, which a leaderboard scores, counts from that scene's start.

Prove it with playtest_game: a `route` player walks its points through the door and on into the next scene, each check is read in the first scene that has its objects, and the answer says when the game changed scene. Name another scene's object by its id. `scene` starts the run in another scene. Then run_game_sync_test. Read the `api` guide for the exact calls.

### From level to level

```luau
-- scripts/levels.luau, a rule: a level's flag opens the next level, and the last one opens the scene "finish".
local function next_level()
  local levels = game.scenes("level")
  for at, id in levels do
    if id == game.scene() then
      return levels[at + 1] or "finish"
    end
  end
  return nil
end

local function apart(a, b)
  local ax, _, az = game.position_xyz(a)
  local bx, _, bz = game.position_xyz(b)
  return math.sqrt((ax - bx) * (ax - bx) + (az - bz) * (az - bz))
end

function on_scene_enter(from, carry)
  print("from", from, "with", if carry then carry.levels else 0, "levels done")
end

function on_tick(dt)
  local level = next_level()
  if not level then
    return
  end
  local hero = game.find("hero-" .. game.scene())
  local flag = game.find("flag-" .. game.scene())
  if not (hero and flag) then
    return
  end
  local gap = apart(hero, flag)
  if gap < 8 then
    game.preload_scene(level)
  end
  if gap < 1.5 then
    local before = game.scene_carry()
    game.load_scene(level, { levels = (if before then before.levels else 0) + 1 })
  end
end
```
