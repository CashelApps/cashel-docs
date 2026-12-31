---
title: "Locomotion warps"
description: "This guide gets many movements from a few walking clips: strafing sideways, moving at different speeds, walking up hills and leaning into turns."
part: "making-games"
slug: "making-games/locomotion-warps"
order: 39
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Locomotion warps

This guide gets many movements from a few walking clips: strafing sideways, moving at different speeds, walking up hills and leaning into turns. Read it when a character needs to move in many ways but has only a few clips.

Locomotion warps (Unreal's orientation and stride warping): four looks a walking character shows as it is drawn, fitting the clip it plays to how it really moves, so a few clips cover every direction and speed and its feet don't skate. Set `warps` on any object showing a model with legs (a player's character, a creature, a person in a crowd) to `all`, `none` (the default) or a list such as `stride, lean`:

- `orientation` turns the hips and legs towards the way it really travels while the chest and head keep facing where they faced, so one forward walk strafes up to 60 degrees to either side: a hero who faces its aim walks diagonals with no strafe clips. `distributed_bone_orientation_alpha` (0 to 1, 0.5) is how much of the turn the hips take, the spine turning the rest back; `rotation_interp_speed` (10 unless set, up to 60, 0 for at once) is how quickly it turns to a new way.
- `stride` lengthens or shortens each step to the speed it really goes, between `stride_scale_min` (0.5 to 1, 0.8) and `stride_scale_max` (1 to 2, 1.3) of its clip's step; past that its clip plays faster or slower too. So one walk serves from 0.8 to 1.3 times its own speed, and a blend tree needs a clip only where the gait changes, not every speed.
- `slope` rolls a two-legged walker's pelvis with a hill across it, shortens its steps going up and lengthens them going down, and leans it into the climb. Its feet meet the ground with or without it.
- `lean` tips the body into a bend, forward as it sets off and back as it stops, and lets it come upright again: `lean_amount` 0 for a stiff robot, 1 for a person, up to 4 for a cartoon.

A new animal has its steps fitted already: the change that gives a `creature` a model with a walk, a trot or a run also sets its `warps` to `stride`, unless it sets `warps` itself (`none` keeps its clips' own steps). A file you write again whole keeps them too, unless it says `none`. An animal made before keeps what it has: if its feet slide, say so and offer to set the same on it.

A move graph state's `warps` takes the place of the object's own while it is in that state: `none` for a roll, a climb or a vault, whose clip must play exactly, or `lean` alone for a swim. They are the world's `pose_stack` step `warp`, so a stack without it, or a `pose_off` naming it, shows none. They warp what the clips, the blend tree or motion matching draw, legs in pairs for four- and many-legged animals (up to eight legs; any more keep their clips' steps), and find the legs from the skeleton (name them with `foot_ik_legs` if it finds the wrong ones). check_motion_library, given a character with warps, drives its library through them too, says what they cover, and measures how far its feet slide strafing on diagonals and changing speed with them and without.

For the height and timing of each foot's swing and how much the knees give, see foot placement in the `movement feel` guide.

Every art style takes them: realistic people `all` with the defaults; cartoon `all` with `lean_amount` 2 to 3 and `stride_scale_max` 1.6 for stretchy legs; low-poly and blocky legs `orientation, stride`, with `lean_amount` low; animals `stride, lean`, with `orientation` for one that sidesteps. They are looks only: the game moves, saves and rolls back the same on every machine with them on or off. The world's `orientation_warping`, `stride_warping`, `slope_warping` and `lean_warping` (true unless set) turn each off for the whole game: speed switches the `tune` guide measures. Prove it in play: playtest the character strafing on a diagonal and walking slower and faster than its clip, and film it near the camera.
