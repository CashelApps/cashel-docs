---
title: "Move graphs"
description: "A move graph decides which animation a character plays."
part: "making-games"
slug: "making-games/move-graphs"
order: 38
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Move graphs

A move graph decides which animation a character plays. It blends clips by speed and direction, and moves between states such as idle, walk and jump. Read this guide when a character needs more than one animation.

Move graphs: blend spaces and a state machine, written as data. An object's `animation` setting names a clip, or a move graph: a file `animations/<id>.graph.json`, put in with the `set_move_graph` edit {"edit": "set_move_graph", "graph": "\<id>", "definition": {...}} (or by writing the file) and taken out with `remove_move_graph`. 3D games only; one graph serves every object that names it. Its words are Unity's Animator Controller's: parameters, layers, states, blend trees, transitions with conditions and `any` for Any State. Godot's AnimationTree words are read too (BlendSpace1D and BlendSpace2D, blend_points, start_node, xfade_time, advance_condition, switch_mode `at_end`) and saved in the graph's own. Write it the way you already know.

Parameters: each has a `name`, a `type` (float, int, bool or trigger) and a `default`. The engine sets the standard ones each tick from what the object does, under these names: `speed` (float, how fast it moves along the ground, metres a second (character.move, creatures and walking enemies with landing or turn clips)); `direction` (float, which way it moves against the way it faces, degrees: 0 forward, 90 right, -90 left, 180 back (character.move)); `move_x` (float, how fast it moves to its right, metres a second, below 0 to its left (character.move)); `move_z` (float, how fast it moves forward, metres a second, below 0 backwards (character.move)); `vertical_speed` (float, how fast it rises, metres a second, below 0 falling (character.move, creatures and walking enemies with the relevant clips)); `grounded` (bool, whether it stands on something, or has only just stepped off (character.move, creatures and walking enemies with the relevant clips)); `running` (bool, whether it is running rather than walking (character.move and creatures with landing or turn clips)); `crouching` (bool, whether the player holds the crouch control (character.move)); `jumped` (trigger, it jumped from the ground this tick (character.move)); `air_jumped` (trigger, it jumped again in the air this tick (character.move)); `landed` (trigger, it touched down from the air this tick (character.move, creatures and walking enemies with the relevant clips)); `landing_speed` (float, how fast it was falling when it last touched down in metres a second (character.move, creatures and walking enemies with landing clips). A drop of half a metre reaches about 3 m/s and a drop of four metres about 9 m/s); `turn_speed` (float, how fast it turns itself, degrees a second, to its left, below 0 to its right (character.move, creatures and walking enemies with the relevant clips)); `turn_pace` (float, how fast to play its turn_left or turn_right clip to match the walker's turn (character.move, creatures and walking enemies with turn clips). The clip turns 90 degrees per loop and 1 plays it at its original speed); `mood` (int, a creature's mood, as its `mood` value holds it: 0 calm, 1 alert, 2 fleeing, 3 stalking, 4 chasing, 5 looking, 6 resting, 7 returning, 8 dead, 9 searching, 10 feeding, 11 drinking, 12 bedding (creatures)); `resting` (bool, whether a creature rests or sleeps (creatures)); `dead` (bool, whether a creature has died (creatures)); `attacked` (trigger, a creature began an attack this tick, whose bite lands at its attack clip's `hit` marker when it marks one (creatures)). Any other name is the object's shared value of that name, matched ignoring case and underscores: declare it in the object's state and set it from a script with `obj:SetAttribute("aiming", true)` or from a rule. A trigger a script sets stays up until a transition uses it, then goes back to false; a standard trigger lasts its one tick.

States: each has a `name` and plays a `motion` (a clip of the object's model or one of the game's keyframe clips, by name), a `blend_tree`, or nothing (an empty state, so the layers below show through). `loop` (true unless set) plays it round and round; false plays it once and holds its last pose. `speed` plays it faster or slower, times `speed_parameter`'s value when it names one; `cycle_offset` starts it part way round. `warps` names the locomotion warps the character shows while in it in place of its own `warps` setting, such as `none` for a roll or a climb (the `locomotion warps` guide). A state on a layer with no `mask`, such as the base, may also hold `motion_matching`, a motion library of the clips it plays: the state as written still plays wherever motion matching isn't drawn, the game unchanged (the `motion matching` guide).

Blend trees: `blend_type` `1d` (the default) mixes the two clips either side of `parameter`'s value, each child at its `threshold`. `simple_directional_2d` takes one clip per direction and one at [0, 0] (idle and four strafes); `freeform_directional_2d` takes several speeds in a direction (walk and run strafes); `freeform_cartesian_2d` takes anything else, such as lean and aim. A 2D tree reads `parameter` along x and `parameter_y` along y, each child at its `position` [x, y]. A child's `time_scale` plays it faster. A tree's clips play in step, so the feet land together (`sync`, on unless set false). A 1D tree on `speed` also plays faster or slower, 0.5 to 2 times, so the stride its mix walks at matches the speed: put each walk and run child at the speed its clip walks at (its `stride` in make_game_model's facts, times the object's `scale`), and the feet never slide.

Transitions: `from` a state or `any`, `to` a state, and `conditions` that must all hold: `if` for a bool or trigger, `if_not` for a bool, `greater` and `less` against a `threshold` for a float or int, and `equals` and `not_equal` against a `threshold` for an int (Unity's rules). `duration` is the change's length in seconds (0.2 unless set; `fixed_duration` false makes it a share of the state it leaves), drawn as the object's `clip_blend` says: by inertia unless set, the new state playing at once with the body carrying on from how it moved, or `dead_blend`, or `cross_fade` to mix the two states throughout. `has_exit_time` waits until `exit_time` of the state has played (0.9 is 90% of one time round; above 1 waits more rounds), and a transition with no conditions needs it. `offset` starts the next state part way in; `can_transition_to_self` lets an `any` transition start its state again. The first transition that holds wins: Any State's, then the state's own, each in the order written.

Layers: the first is the base and moves the whole body. Each later layer plays over the layers before it, at its `weight`, on its `mask`: `upper_body`, `arms`, `left_arm`, `right_arm`, `head`, `legs` or `face` (the jaw, eyes and tongue, not the head), found by the model's bone names. So a character aims, waves or carries while its legs walk. Up to 4 layers, 64 states a layer and 16 clips a tree.

Masks of its own: for bones no built-in covers (a tail, ears, wings, a cape, a second pair of arms), the graph's `masks` names its own, as Unity's Avatar Mask does, and a layer's `mask` names one: {"masks": {"tail": {"bones": ["tail.1"]}}} with "mask": "tail" wags the tail over any walk. `bones` are the model's bone names, or standard names such as LeftHand; `children` (true unless set) takes every bone below each too, false only those named; `weight` (0 to 1, 1 unless set) scales the whole layer on it, its face shapes too, as the layer's own weight does. Up to 16 masks of 64 bones, named apart from the built-ins; needs game format 124.

Faces on layers: a later layer's `shapes` names the face shapes its clips set: `none`, or a list of regions (`face`, `mouth`, `lids`, `eyes`, `brows`, `cheeks`, `nose`) and shape names, such as ["lids"] or ["jawOpen", "cheekPuff"]. The layers below keep every other shape, so a blink layer on ["lids"] shuts the lids fully while the talk and a smile beneath keep the mouth and brows. Its `overrides` hold back the face's own movers while it plays, as VRM's override flags do: `mouth` (the talk, its resting smile and jaw), `lids` (its blinks) and `eyes` (the look's eye shapes), each `block` (nothing while the layer shows at all) or `blend` (less by the layer's weight). They hold only while one of the layer's clips shows. A shout that blocks the mouth keeps it; a sleep that blocks the lids keeps them shut. The base layer takes neither.

Small moves on top: a later layer with `"blending": "additive"` adds to the pose rather than taking its place. Each clip it plays adds its difference from its own first frame, times the layer's `weight` (a turn on the turn and a move on the move, and a size times the size), after every layer that takes the place, whatever their order, so a breath, a lean into a turn, a gun's recoil or a flinch plays over whatever the body does without stopping it, on a run, a climb or a seat alike. Make such a clip short and small: its first key is the pose it moves from, and it keys only the bones it moves (a breath's chest and shoulders, a recoil's arms and chest), in the model's recipe or with `set_keyframe_clip`. Its `mask` keeps it to some bones, and an empty state turns it off. The first layer can't be additive, a `motion_matching` state belongs on a layer that takes the place (an additive layer may lie over one) and the graph needs game format 88. A script's track adds the same way with `track.Additive = true` (`game.animate_additive`). An additive clip may not show on every character in a big crowd, so put what must always read in the base.

In play: the graph's state is game state, so it saves, rolls back and plays the same on every machine and in the browser. character.move and creatures stop picking clips for an object with a graph and set its parameters instead. A script's tracks (`LoadAnimation`) still play over it, and only the strongest clip of a blend raises its markers, so a mix of walk and run raises one footstep. After an edit the Studio notes a clip the model lacks, a parameter nothing sets, a transition that can never fire, a state nothing reaches, a threshold far from its clip's stride and a mask's bone the model lacks. Prove it in play: playtest with the `route` agent at a walk and a run, look at the `player` view as it starts, turns, jumps and lands, and run_game_sync_test.

Pose steps: after its clips every body is fitted by the world's `pose_stack`, in order: `ragdoll, seat, climb, warp, feet, aim, reach, look, hands, sign, springs` unless set. Leave a step out and nothing runs it, but `climb` comes with `seat` (`pose_off` takes it off a character); ragdoll comes first, then seat, climb, warp and feet, and springs last, the rest in any order. A state's `"pose_off": ["feet"]` switches steps off from its first frame while in it, so a roll, dive or vault keeps its clip's feet rather than meeting the ground; an object's `pose_off` setting does it always, as feet for a floating ghost.

Every art style: the graph is the same; its clips and timing make the style. Realistic: blend by speed and direction, crossfades of 0.15 to 0.25 s, a land clip and an upper body layer. Cartoon: snappy crossfades of 0.05 to 0.1 s, a squash in the land and a stretch in the jump. Low-poly and voxel: fewer clips, often a 1D tree of idle, walk and run. A creature's graph reads `speed` and `mood`, with `dead` and `attacked` from `any`. Use `turn_speed` and `turn_pace` for standing turns, and `landed` and `landing_speed` for a landing. Anything with a ragdoll goes to its fall from `any` on a bool `limp`, its `state ragdoll`'s time left limp, and plays a clip of falling there: physics lays its body down, so no state it enters then, `dead` included, plays one that lies down by itself (`death`, `die`, `dead`), or it turns over twice. With the ragdoll's `death_fall` `clip` its body stays standing, and a state entered from `any` on a bool `ragdoll.down` plays that clip once (`loop` false).

A worked example, animations/hero.graph.json, for a hero whose `aiming` value a script sets: the shape in use, not clips to copy.

```json animations/hero.graph.json
{
  "parameters": [
    { "name": "move_x", "type": "float" },
    { "name": "move_z", "type": "float" },
    { "name": "vertical_speed", "type": "float" },
    { "name": "grounded", "type": "bool", "default": true },
    { "name": "jumped", "type": "trigger" },
    { "name": "aiming", "type": "bool" }
  ],
  "layers": [
    {
      "name": "base",
      "default_state": "move",
      "states": [
        { "name": "move", "blend_tree": {
          "blend_type": "freeform_directional_2d", "parameter": "move_x", "parameter_y": "move_z",
          "children": [
            { "motion": "idle", "position": [0, 0] },
            { "motion": "walk", "position": [0, 1.4] },
            { "motion": "run", "position": [0, 5] },
            { "motion": "walk_back", "position": [0, -1.3] },
            { "motion": "strafe_left", "position": [-1.3, 0] },
            { "motion": "strafe_right", "position": [1.3, 0] }
          ] } },
        { "name": "jump", "motion": "jump", "loop": false },
        { "name": "fall", "motion": "fall" },
        { "name": "land", "motion": "land", "loop": false }
      ],
      "transitions": [
        { "from": "move", "to": "jump", "conditions": [ { "parameter": "jumped", "mode": "if" } ], "duration": 0.1 },
        { "from": "any", "to": "fall", "conditions": [
          { "parameter": "grounded", "mode": "if_not" },
          { "parameter": "vertical_speed", "mode": "less", "threshold": -1 } ] },
        { "from": "jump", "to": "land", "has_exit_time": true, "exit_time": 0.3,
          "conditions": [ { "parameter": "grounded", "mode": "if" } ], "duration": 0.05 },
        { "from": "fall", "to": "land", "conditions": [ { "parameter": "grounded", "mode": "if" } ], "duration": 0.05 },
        { "from": "land", "to": "move", "has_exit_time": true, "exit_time": 0.8 }
      ]
    },
    {
      "name": "aim",
      "default_state": "free",
      "mask": "upper_body",
      "states": [ { "name": "free" }, { "name": "aiming", "motion": "aim_rifle" } ],
      "transitions": [
        { "from": "free", "to": "aiming", "conditions": [ { "parameter": "aiming", "mode": "if" } ], "duration": 0.15 },
        { "from": "aiming", "to": "free", "conditions": [ { "parameter": "aiming", "mode": "if_not" } ], "duration": 0.25 }
      ]
    }
  ]
}
```
