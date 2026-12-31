---
title: "Camera"
description: "This guide sets each player's own camera, and makes cutscenes, pans and zooms."
part: "making-games"
slug: "making-games/camera"
order: 92
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Camera

This guide sets each player's own camera, and makes cutscenes, pans and zooms. Read it when a game needs a camera other than the default.

Each player's own camera: `camera.third_person`, `camera.first_person`, `camera.orbit` or `camera.fixed`, with `follows` set to a player such as `player_2` or `follows_seat` to their seat. The first object with `camera` on sets the shared camera, which watchers use. Give each co-op player their own, player 1's first: their pointer picks through it and scripts read it as `game.camera_cframe(2)` for player 2. Check each view with take_game_screenshot's `player`, a playtest's `pictures_player` or a film `game` shot's `player`. For local co-op, read `split screen`.

Co-op on one screen: on `camera.fixed` set `frame` to `all_players`, `frame_fov` to its field of view, and `lowest` and `highest` to keep the view in the level.

Chase camera: for a banking flyer or drifting car, `camera.third_person`'s `position_lag` eases its boom round the target and `rotation_lag` where it looks, in seconds (0 is instant; try 0.45 and 0.25). `bank_roll` follows that fraction of its roll (0 to 1) and `ahead_from` picks its heading. The probe still pulls it in at walls and ground; `return_lag` times the swing back.

Speed you can feel: `camera.third_person` and `camera.first_person` take `speed_fov`, the degrees the view widens as the player nears `speed_full` (metres a second; 70 is about 250 km/h), mostly near the top and easing back as they slow; try 8 to 14 for a fast car. `speed_shake`, 0 to 1 (try 0.3), adds a smooth rumble the same way. Both are only drawn: aim, saves and online play never move, a script's camera place or field of view wins, and `graphics.camera_motion` turns them down.

Keeping the player in view: `fade_in_way` on the camera or world fades what is between camera and player (terrain trees' crowns too) to `in_way_opacity` (default 0.25), held half a second against flicker, and `cutaway_inside` hides the roof, upper floors and near walls while a player is inside. Both change only that player's view from outside them, never collisions. A rolled camera (sideways or inverted gravity) uses its own up for the fade's sight lines and floor check; pitch and cutaways use world height. A one-model building needs parts named `roof`, `ceiling`, `attic` or `upper_floor`, or listed in `cutaway_parts` (and its recipe's `cutaway` list). `game.set_camera_subject(0, thing)` keeps a ragdoll or kill-cam target in view instead; nil gives the player back. Check with screenshots from inside and from behind a tree.

A scripted cutscene moves or tweens the camera, then hands the camera back: play long enough to check. A scope narrows the field of view and keeps the usual controls. A rule sets the shared camera, a controlled object's script its player's. Changes are saved, rolled back and checked by the sync test, and in a big world reach players a round trip later. In a 2D game, pan or cut by moving the object with `camera` on, one with no camera behaviour. The `api` guide has exact types and errors.

Impacts: `game.shake_camera(player, strength, seconds, frequency?)` adds fading motion and 3D roll (player 0 for all seats); aim stays steady. Bind `graphics.camera_motion` (0 to 1) for comfort. Online, shake shows where its script runs.

Bullet time or a hit-pause (Unity's `Time.timeScale`, Unreal's global time dilation): `game.set_time_scale(0.3, 2)` plays at 0.3 speed (0.05 to 4) for 2 real seconds, or until set again without the seconds; `game.set_time_scale(0, 0.08)` holds the next tick 0.08 s. Falls, timers, tweens, particles, clips and sounds (pitched lower) slow with it; input and the camera keep real time. It is saved game state (replays, rollbacks and the sync test agree), read by `game.time_scale()`. Online it stays 1 and says why, unless the world sets `time_scale_online = true`, slowing every player. Use it, not `game.set_slow_motion(0.25)`, which only paces a game played alone until set to 1, unsaved and never online; the slower request wins while a wheel is open.

Familiar names | Cashel setting | Units or meaning
---|---|---
arm_length, target_arm_length, camera_distance, zoom | camera.third_person.distance | Metres (Unreal cm / 100).
socket_offset, shoulder | camera.third_person.shoulder_offset | Metres right, sideways part only.
smoothing, camera_smoothing | camera.third_person.return_lag | Seconds back after a wall.
camera_lag, CameraLagSpeed, position damping | camera.third_person.lag | Seconds: try 1 / Unreal's speed.
CameraLagMaxDistance | camera.third_person.lag_max | Metres (Unreal cm / 100).
CameraRotationLagSpeed, rotation damping | camera.third_person.rotation_lag | Seconds: try 1 / Unreal's speed.
camera_radius | camera.third_person.collision_margin | Metres.
ProbeSize | camera.third_person.probe_size | Metres, with collision swept.
follow_mode, look_ahead_from | camera.third_person.ahead_from | Where ahead comes from.
seat_camera | camera.third_person.follows_seat | Seat number.
dynamic_fov, fov_kick, speed_fov_boost | camera.third_person.speed_fov | Degrees wider at speed_full.
max_pitch, pitch_max | min_polar_angle | 90 minus the highest pitch above level.
min_pitch, pitch_min | max_polar_angle | 90 minus the lowest pitch: -60 becomes 150.
sensitivity, look_sensitivity, mouse_sensitivity | pointer_speed | 1 is the usual speed.
Names apply only where the behaviour has that setting.
