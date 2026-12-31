---
title: "Aim pose"
description: "This guide turns a body's back, neck, head and gun arms toward where it looks."
part: "making-games"
slug: "making-games/aim-pose"
order: 180
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Aim pose

This guide turns a body's back, neck, head and gun arms toward where it looks. Read it when characters should aim or watch something while they move.

Aim pose: a character looks where it is looking. Any object that wears a model and keeps a `look` (the `look` state: `look.yaw` and `look.pitch`, hundredths of a degree, yaw 0 facing the world's -z and growing to the left, pitch growing upwards) has its back, neck and head turned towards that look as it is drawn, over whatever clips it plays: a player looking up looks up, one glancing left turns its head and shoulders before its feet. It needs no clip, no script and no setting. It works on any skeleton whose head the engine finds by its bones' names, in any style: a person, a robot, a creature with a neck, a cartoon; the hips and legs never turn, so feet stay planted, and a model with no head keeps its pose but for arms found by name. It turns the same bones as looking at things (the `looks` guide): one that keeps a look looks there, glancing at what passes only as far as its aim lets go, and a look a script asks for with `game.look_at` wins over it.

Who has a look: a player's character with `character.move` or `character.fly` keeps one as the player turns the camera, and so does a saved AI character aiming (the `ai players` guide), so both follow it with nothing added. Anything else follows a look once it carries the state and something sets it: add `state look` to the object and set `look.yaw` and `look.pitch` from a script with `game.set`, for a guard that watches the player, a shopkeeper who looks at whoever speaks, a turret, a security camera or a creature. They are world angles, not angles from its body, so a body that turns keeps looking at the same place.

Holding a weapon: when a hand holds a thing that aims, the arms turn with the look as one piece, carrying the thing, so a gun points where its holder looks, up and down as well as round, further than the head tips. A `weapon` that fires (`hitscan` or `projectile`) aims by itself; a sword, a tool or a cup doesn't, as its clips swing it. Set `aims_with_look` on the held thing to choose: true for a torch, a camera, a wand or a hose pointed where its holder looks, false for a rifle carried at ease. On the character, `aim_pose_arms` is `held` (that rule) unless set, `always` for a body that points its arms where it looks with empty hands (a boxer, a zombie, a wizard casting), or `never`. Give a character holding a gun clips that hold it level and forward (the `held things` guide's `rifle_idle` and `rifle_aim`): the look is laid over them, so a clip that already points the gun at the floor still points it at the floor.

Through a player's own eyes (a first-person camera, or a third-person camera's inside view) their arms and what they hold turn with the camera about its eye, so the gun stays in the same place on the screen however far they look up or down. In a seat or climbing, only the neck and head follow, as the hands are busy (through the eyes, nothing); knocked limp or down, nothing follows until the body is up again.

Making it the game's own, on the character: `aim_pose_spine` is the share of the look the back takes (0.4 unless set; 0 only the neck and head, for a stiff robot or a knight in plate; 0.7 a bendy cartoon); `aim_pose_turn` how far the head turns to each side in degrees (80 unless set; past it the head eases back to the front as the look goes on round behind, so nothing snaps; 170 an owl or a turret, the most it takes) and `aim_pose_tilt` how far it tips (60 unless set). `aim_pose` false switches it off: on the world object for every body, for a game whose clips already aim; on one character for that one, and a character's own `aim_pose` true keeps it on in a world that turned it off. To fade it while the game plays, give the character `state aiming` and set `aiming.follow` (0 to 100, 100 unless set) from a script: 0 for a cutscene whose clip must play as made (it may still glance at things, as the `looks` guide says), back to 100 after. The person can set each in Game settings' Gameplay tool.

Where it looks is the game's state, saved and the same for every player. The pose drawn from it is drawing only: it adds nothing to saves or online play, looks the same on every machine and never changes what a shot hits. Check it with a picture: playtest_game with the character looking up or to the side (give its `look` state a starting `pitch` and `yaw`, or turn the pointer in a run) and look at the head, the shoulders and the gun.

A worked example, a guard's own script that watches the player wherever they go (give the guard `state look`): the calls in use, not a guard to copy.

```luau
function on_tick(self, dt)
  local player = game.find("player")
  if not player then return end
  local x, y, z = game.position_xyz(self)
  local px, py, pz = game.position_xyz(player)
  local dx, dy, dz = px - x, py - y, pz - z
  local flat = math.sqrt(dx * dx + dz * dz)
  game.set(self, "look.yaw", math.floor(math.deg(math.atan2(-dx, -dz)) * 100))
  game.set(self, "look.pitch", math.floor(math.deg(math.atan2(dy, flat)) * 100))
end
```
