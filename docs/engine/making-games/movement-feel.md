---
title: "Movement feel"
description: "This guide sets how characters speed up, slow down and turn."
part: "making-games"
slug: "making-games/movement-feel"
order: 34
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Movement feel

This guide sets how characters speed up, slow down and turn. It also shows how to give each 3D walker a distinct step by changing foot lift, timing and how the knees give on landing.

Movement feel. The game moves a character with code and its clips play in place, so it answers on the tick the key goes down. How it then gets up to speed, slows down and turns is its feel. It works the same for everything that walks, in 3D and 2D alike: players, AI characters and the walks the engine runs itself.

The world's feel: `set movement_feel = "weighty"` on the world object (`world` true) gives every walker that feel. Pick it by the kind of game:
- `snappy` (unless set): answers at once, with full grip both ways. Right for a platformer, an arcade game or a retro game.
- `balanced`: leans into a start, eases to a stop and holds some speed through a bend. Right for an action or adventure game.
- `weighty`: takes longer to start and to stop, coasts to rest and swings round bends. Right for a survival game or a realistic person.

Steps in 3D: set `step_height` on `character.move` for the tallest automatic step up (0.3 m), `snap_to_ground` for how far to follow a drop (0.2 m) and `max_slope` for the steepest walkable incline (45 degrees). Try a weighty hiker with 0.25 m up and 0.25 m down on 0.22 m stairs. For a snappy platformer try 0.12 m up and 0.04 m down so a ledge starts a fall quickly. Zero turns off that direction's assistance. Tune `air_control` and `coyote_time` separately. Walk both ways, stop midway, jump off a moving platform and check the landing before keeping an edit.

What characters stand on: `set character_mover = 2` on the world object holds every walker to its floor. In 3D it stays put on a train, a lift or a rocking deck, wades over rubble and takes steps under a low ceiling. In a 2D game seen from the side a `platformer.move` hero or a walking enemy goes along with a platform that moves sideways, lands back on it after a jump, stands still on a slope and keeps its feet down over the top of one, with nothing to script. That needs `fixed_rotation = true` and one box or ball as its shape. A loose crate can still slide out from under it, so make a ride a `moving` body. Try it when a game has any of these. Leave an existing game at 1 (the default) unless the person asks: changing versions can change paths, landings and replays.

Fit the legs to the character: watch one full stride side-on, then from the front. Check which way the joints fold and whether a planted foot slides, sinks or floats. Read the model's bone names and the walker's current `foot_ik_legs` before editing. Leave it blank for automatic placement. Keep an existing list such as `hip > knee > pad` if it already fits.
- For different knees, hocks, paws or mechanical feet, set `foot_ik_legs` to JSON text listing every supporting leg once. For example, a two-legged walker with one boot and a replacement foot might use `[{"bones":["Hip.L","Knee.L","Boot.L"],"bend":[0,-1],"roll":30},{"bones":["Hip.R","Knee.R","Pad.R"],"bend":[0.4,-1],"sole":[0,-0.06,0],"print":[0.07,0.09,0.05],"slope":0.65,"roll":0}]`. Use the exact bone names, up to 32 printable ASCII characters each. Each list runs from top to foot. Use three bones for a jointed leg, two for a leg and its foot or one for a single stiff leg. Include up to eight legs in 8192 characters.
- For a long limb that bears weight, list four to ten bones from root to tip. Skip helper bones at the same pivot. Try `[{"bones":["Hip","Knee","Hock","Hoof"],"bend":[0,-1],"curve":[1,-0.6],"roll":0}]`. The knee leads and the hock folds back. A planted tentacle could use six bones and `"curve":[0.4,1,1,0.4]` for one smooth bow, or `"curve":[1,0.3,-0.3,-1]` for an S. Keep a free tip off the walker’s foot list.
- Leave `curve` out to follow the clip. When using it, give one number per inner joint from -1 to 1. At least one needs a magnitude of 0.0001 or more. Positive goes towards `bend` (forward by default), negative away. These guide the shape as the tip reaches. Try the same step stretched out and crouched, then turn the character and check that each pad still meets the ground.
- Start with just `bones`. Add `bend` only to steer a joint. It gives [x,z] in the model's facing direction, with each number from -1 to 1. Give at least one a magnitude of 0.0001 or more. Try [0,-1] for knees forward, [0,1] for a backward hock, or mirror [-1,-0.3] and [1,-0.3] for a wide, low scuttle. Check front and rear pairs separately. Keep the clip's own bend if it looks right.
- Measure the resting model in metres before scaling. `sole` is the [x,y,z] offset from the foot pivot to contact, with positive y up and negative z forward. A pad 6 cm below the pivot uses [0,-0.06,0]. `print` gives the distances back to the heel, forward to the toe and out to either side. Use up to 100 m per number. A single stiff leg takes these two options too.
- On jointed feet, `slope` goes from 0 for the clip’s own angle to 1 for following the hill. `roll` caps heel lift from 0 to 45 degrees on feet long enough to roll. Start a metal pad at 0 degrees and a flexible boot at 35. Try the same stairs both ways and watch the toes at each edge. Keep these measurements separate from the rhythm of the walk.

Give each 3D walker its own step: read its settings and watch its walk or run first. Keep a good clip's character. With `foot_ik` on (the default), set these on the walker object, outside `character.move`. They change the pose only. Leave the game's speed, jump and step limits alone for a request about looks.
- `foot_ik_lift` adds 0 to 0.2 of leg height while the foot swings, even on level ground. `foot_ik_peak` puts the extra height early (0.2) or late (0.8) in that swing, halfway (0.5) unless set.
- `foot_ik_dip` lets the body sink by up to 0.08 of leg height after each landing. Lift and dip start at 0. `foot_ik_settle` sets how quickly it follows a change in ground (0 to 1 second, usually 0.1). On three or more legs, `foot_ik_lean` sets how much it follows a slope (0 to 1).
- Choose by weight and mood. For a quiet scout try `set foot_ik_lift = 0.03`, `set foot_ik_peak = 0.25` and `set foot_ik_dip = 0.01`. A marching toy might lift 0.15 late at 0.7 with no dip. A springy companion might lift 0.09 at 0.35 and dip 0.055. Mix the values to suit the character and keep any deliberate overrides.
- For a custom run or sprint, read the character's exact repeating clip and foot bone names. Model loops and bone loops made in Studio both work. Set `foot_ik_steps` on that walker as JSON text, with a different entry per animation. Keep any other entries when editing it. For example `{"Jog":{"lift":0.025,"lock":0.45},"Dash":{"lift":0.09,"peak":0.35,"dip":0.02,"lock":1,"contacts":{"LeftFoot":[0.95,0.12],"RightFoot":[0.45,0.62]}}}`. Replace those names with the game's own. Omit lift, peak or dip to inherit the walker's value. Try low lift and firm grip for a skater pushing off, a later peak and more give for a bounding giant.
- Start with measured timing. If a foot slides, increase `lock` from 0 toward 1 to hold it during contact, including on moving ground. If feet slide as a walker strafes, changes speed or climbs a hill, read the `locomotion warps` guide too. If it grips too soon or too long, set `contacts` for that foot only. Give landing then takeoff as fractions of a loop, in its playback order. On a 20-frame cycle [0.95,0.12] lands at frame 19 and lifts just after frame 2 of the next cycle. Short contacts leave both feet airborne between sprint steps. Use `take_game_screenshot` to check landing, takeoff, flight and the change from jog to sprint.
- Compare a full stride before and after at the same speed. Watch the soles on level ground, stairs and a moving floor, then stop and crouch. If nothing changes, check the repeating clip has a stride, `foot_ik_legs` names the right bones and the `feet` pose step runs. Use an upper-body mask to wave while walking.

One walker's own feel: set `feel` on its `character.move` (3D), `platformer.move` (2D side-on) or `topdown.move` (2D top-down). It is `world` unless set, which takes the world's `movement_feel`; or set `snappy`, `balanced` or `weighty`.

The feels as numbers: they are times, so a big and a small character with the same feel take as long to reach their own top speeds.
- `balanced`: 0.25 s to full speed, 0.2 s to stop, `turn_strength` 6, `directional_acceleration` 0.3, `acceleration_smoothing` 0.05, `braking_smoothing` 0.03, `turn_speed` 540, `turn_smoothing` 0.06.
- `weighty`: 0.6 s to full speed, 0.35 s to stop, `turn_strength` 3, `directional_acceleration` 0.6, `acceleration_smoothing` 0.1, `braking_smoothing` 0.05, `turn_speed` 360, `turn_smoothing` 0.15.

Each number by itself: set any of these on the walker's move and it wins over the feel:
- `acceleration`: how fast it gains speed, in metres a second each second (tiles in 2D).
- `braking`: how fast it loses speed when the stick is let go or eased. `topdown.move` calls it `stopping`.
- `acceleration_smoothing` and `braking_smoothing`: seconds. A start leans in and a stop coasts out; 0 is none. A start never feels late: it eases into its top speed over about its smoothing.
- `turn_strength` (`character.move` and `topdown.move`, which go more than one way): how quickly the way it is going swings round to the way asked, without losing speed. 0 never swings, so a sharp turn dips through slower speeds; higher holds its speed through a bend.
- `directional_acceleration` (the same two): 0 to 1. 0 speeds up straight towards the speed asked; 1 keeps what it had sideways and slides round.
- `turn_speed` (`character.move`, whose body turns to face the way it goes): degrees a second its body turns. `turn_smoothing`: seconds, so the turn eases in and out.
A side-on runner (`platformer.move`) goes one way at a time, so it has the speed numbers only.

Nothing to declare. Attaching the move brings the `momentum` state it keeps, and only when a feel or a smoothing is set. It is game state: saved, replayed and rolled back like the rest.

Match the clips: `check_motion_library` reports the `acceleration`, `braking` and smoothings that match the model's own start and stop clips, so its feet don't slide. Use those numbers instead of guessing.

A weighty character's AI, animation and camera all agree with how it really moves: AI characters ease off before the end of a route by the same braking, motion matching follows the same path, and a 2D follow camera eases in with the player to where they stop.

Changing it later: under Movement feel in Game settings' Gameplay tool the person can choose `movement_feel` and `character_mover`. You can change either on the world with apply_game_edits. It changes only how the game plays, so it is no `/tune` knob. The feel settings are offered as sliders too.

Leaving all of this unset changes nothing.
