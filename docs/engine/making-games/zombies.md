---
title: "Zombies"
description: "This guide covers hordes of creatures, how they hear, the noises that draw them and the barricades they break."
part: "making-games"
slug: "making-games/zombies"
order: 175
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Zombies

This guide covers hordes of creatures, how they hear, the noises that draw them and the barricades they break. Read it before making a zombie or horde game.

Zombies, hordes and creatures that hunt by noise: use the shared `creature` behaviour for sensing, walking and attacks, rather than moving enemies towards a target from a script. This is gameplay advice for the game being made, not a finished enemy or a look. The same hearing supports a stealth game's animals, wolves and guards; use the behaviour and character body appropriate to that game.

Give a zombie a kinematic capsule body, the library's `character` and `creature` states, and the `creature` behaviour with `acts_like` set to `zombie` (one that decides its own way names a creature kind of the game's: the `creature kinds` guide). `hearing` scales how far its ears reach, while `sight`, `field_of_view` and `walls_block_sight` govern seeing. Choose `home_range`, `herd_range`, movement speeds and attack settings for the game; a horde is several such creatures sharing the walking map, not a polling script on each one. A bite that lasts, such as bleeding, is an `effect` object (`template` on) named by the creature's `gives`, and only what carries `status` takes it. A zombie goes after players unless `hunts` says otherwise: `among`, with `among_carrying` `health` and `among_team` `other`, has it go after anyone carrying health on another team than its own `team.number`. Put the horde on a team of its own (a `team` state with `number` set), since zombies carry health too and would otherwise turn on each other. Supply a walking map covering their route. Their ordinary character movement handles the bodies and obstacles.

Use the `noise` behaviour for an alarm, generator or other thing creatures should hear. Its `reach` is metres at ordinary hearing, `every` is seconds between sounds, and `when` is `always` or `moving`. Players' footsteps carry further as they move faster. This is a gameplay stimulus, separate from audible sound assets: playing a sound alone is not a promise that a creature hears it, and a noise source needs no model or sound asset.

A zombie that only briefly heard a quiet survivor may search near the last sound and wait outside a barricade. To draw it through, keep an audible source inside. Give the blocking door or barricade a static box collider, `health` with positive `points` and `most`, and `when_out` set to `remove`. Set the zombie's `breaks_through` true and choose its `attack_damage` and `attack_every`; a wall with no health is not something it can batter down. A creature going to investigate can then attack the obstacle in its way. Banging can attract other listeners too. Silencing an alarm stops future sounds; it does not erase what a creature already heard or immediately cancel its search.

Worked setup: make your own `alarm-source` object with `template` true and a `noise` behaviour (`when` always). The original stays out of play; the rule below makes one live copy. Choose the source position, reach and cadence for the room, and read the `templates` guide for the distinction between originals and copies. Declare the library state schemas when adding the creature and health states. Attach the controller as one game rule. The game's interaction, car alarm or story rules call `game.emit("alarm_on")` or `game.emit("alarm_off")` during play; repeated on events do not make more sources. Emit from a running handler, not `on_start`: the start-up step builds the world before anything can hear an event. The example uses one central tick callback to apply the requested change once the previous tick's copy is live, so an on/off change in the same tick can still remove it. It keeps only booleans, never the pending copy returned by `game.spawn_xyz`. For several independently controlled alarms, give each its own declared state and identity instead of sharing these two example keys.

```luau
function on_event(name, source, target, note)
  if name == "alarm_on" then
    game.keep("alarm-wanted", true)
  elseif name == "alarm_off" then
    game.keep("alarm-wanted", false)
  end
end

function on_tick(dt)
  local wanted = game.kept("alarm-wanted") == true
  local active = game.kept("alarm-active") == true
  if wanted == active then return end
  if wanted then
    game.spawn_xyz("alarm-source", 0, 1, 0)
  else
    for _, source in game.find_all("alarm-source") do
      game.despawn(source)
    end
  end
  game.keep("alarm-active", wanted)
end
```

Prove the setup with playtest_game before adding a crowd. Start with a closed room, a health-bearing barricade across its only entrance, a listener outside and the alarm source inside. First run quietly with sight disabled to isolate hearing: the barricade should retain its health. Then emit alarm_on and check that the creature first comes to investigate and that a `removed` expectation names the barricade with a suitable `by_second`. Check that the creature reaches the inside too; removal alone does not prove it passed through. Use replay_game_moment to inspect the creature's state and location. Emit alarm_off and verify that no live alarm-source copies remain, allowing the controller a tick to remove them. Try repeated on/off events, an indestructible wall, and more than one listener. Choose deadlines from the distance, walking speed, health and attack cadence, rather than treating one example's timing as universal. Read the `script speed` guide and measure the intended crowd on the target machine. The native creature and noise behaviours do the ongoing sensing and movement; scripts coordinate the game's events. For barks, yelps and battle cries when something happens, read the `happenings` guide.
