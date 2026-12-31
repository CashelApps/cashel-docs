---
title: "Every \"pick one\" list and its door"
description: "Many settings in a game file pick one word from a list, such as a look or a rule."
part: "game-files"
slug: "game-files/make-your-own"
order: 496
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Every "pick one" list and its door

Many settings in a game file pick one word from a list, such as a look or a rule. For each list, this page says what a game can do when none of the words fit: make its own through a recipe, a shader or a script, or why it needs none. Use it to find the way past a list's built-in choices.

Each list in the game file says what a game can do when none of its words is what it wants: it needs no door (and why), the game makes its own (through what), or it has no door yet.

273 lists: 182 settings and 91 types. 83 make their own, 154 need none and 36 have no door yet.

## Settings

| Setting | Words | Answer | Door, reason |
|---|---|---|---|
| `ai_decision_api` | chat_completions system_one | needs none | an engine switch |
| `ai_detail` | off auto low medium high ultra | needs none | a level |
| `ai_models` | any device off | needs none | an engine switch |
| `aim_assist` | off slowdown slowdown_and_pull | not yet | |
| `aim_pose_arms` | held always never | needs none | who or when |
| `anchor` | top_left top top_right left centre right bottom_left bottom bottom_right | needs none | a place or a layout slot |
| `bay_entry` | reverse forwards | needs none | a side or a direction |
| `body` | none static kinematic dynamic part | needs none | a role tag |
| `body_word_detail` | auto off low medium high | needs none | a level |
| `boost_refill` | time drifting slipstream none | its own | `none`: the game's own rules fill the meter through the car state's boost field |
| `break_style` | shards splinters chunks crumble bend chip | not yet | |
| `breakable` | none glass ice wood stone brick concrete plaster metal earth sand snow | not yet | |
| `cabin` | closed open | needs none | a role tag |
| `camera_type` | perspective orthographic | needs none | a standard's own set |
| `camera_view_redraw` | every_frame every_other on_change | needs none | an engine switch |
| `change` | remove close move restyle | needs none | a kind of file or value |
| `climb_hold` | ledge ladder step handle wall none | not yet | |
| `clip_blend` | inertia dead_blend cross_fade | its own | `AdjustWeight`: the game's own script plays the clips' tracks and fades them its own way |
| `cloth_pin` | top left corners | needs none | a place or a layout slot |
| `cloud_detail` | full reduced | needs none | a level |
| `cloud_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `cluster_copies` | capped every | needs none | an engine switch |
| `clutch` | automatic manual | needs none | who or when |
| `collider` | shape box sphere capsule cylinder cone hull hulls mesh none | its own | `mesh`: the model's own triangles are its shape, or `hull` and `hulls` wrap them |
| `crowd` | none streets area route stand stop point | needs none | a role tag |
| `crowd_on_noise` | none look gather flee | its own | `game.crowd_tell`: the game's own script tells a crowd what to do, by any word of the game's own, where, how far round and for how long it says |
| `crowd_turns` | (2D games only) | needs none | a side or a direction |
| `differential` | open limited_slip locked | not yet | |
| `driver` | none traffic | its own | `none`: leaves the car to the game, whose own code drives it with game.drive |
| `driver_arrive` | kerb bay drive_on park | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_boost` | never getaway racing | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_calls_for_way` | never chasing | its own | `never`: the car calls for way only while the game's own rules or scripts have its siren, beacon lamps or car state's calls_for_way field on |
| `driver_chase` | none pursue flee | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_chase_tactic` | tail box_in ram alongside | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_flash` | warn warn_and_let_go never | its own | `never`: the car flashes nothing itself, and the game's own rules flash its main beam through its lamps state's flash field |
| `driver_follow_lights` | stop keep | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_follow_place` | behind beside left right back | needs none | a place or a layout slot |
| `driver_lane_change` | never needed free | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_lights` | stop run | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_oncoming` | stay in_chase slow_vehicles overtake | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_passing` | none slow_vehicles careful racing aggressive | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_speed_limit` | obey ignore | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_stopping` | normal minimal never | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driver_style` | traffic calm sporty racing reckless | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `driving_effects` | auto off low medium high | needs none | a level |
| `driving_effects_look` | auto realistic cartoon | its own | `driving_effect_kinds`: draws a kind of driving effect with one of the game's own particle emitter recipes |
| `driving_goal` | grip drift | not yet | |
| `echo` | off automatic small_room hall cave outdoors | its own | `game.show_sound`: the game's own show sends a sound group through blocks of its own, a room, a filter or an echo |
| `enemy_routes` | own shared | needs none | an engine switch |
| `engine` | petrol diesel electric | not yet | |
| `engine_turbo` | none turbo supercharger | not yet | |
| `far_picture` | automatic always never | needs none | a level |
| `far_picture_views` | above all_round | needs none | a kind of file or value |
| `fill_corner` | any only never | needs none | a place or a layout slot |
| `fill_edge_on` | around all front back sides | needs none | a place or a layout slot |
| `fill_height_by` | chance middle | needs none | a place or a layout slot |
| `fill_level` | lowest front middle | needs none | a place or a layout slot |
| `fill_line` | street lot | needs none | a place or a layout slot |
| `fill_on` | any main side lane not_main not_lane | needs none | a place or a layout slot |
| `fill_side` | middle left right either | needs none | a place or a layout slot |
| `fill_yard_at` | any back front side | needs none | a place or a layout slot |
| `fill_yard_facing` | any street | needs none | a place or a layout slot |
| `flight_assist` | steady rate none | not yet | |
| `flight_model` | real arcade | not yet | |
| `float_start` | water placed | needs none | who or when |
| `floor_plan_outside` | plan own | its own | `own`: the object's own model is the building's outside |
| `frame_counter` | off corner report | needs none | a level |
| `gearbox` | automatic manual | needs none | who or when |
| `ground_cliffs` | biplanar triplanar single | needs none | an engine switch |
| `held_fingers` | wrap clips | its own | `clips`: the model's own clips pose the fingers |
| `highlight_depth_mode` | always_on_top occluded | needs none | a standard's own set |
| `hit_boxes` | each bones simple | its own | `hit_part`: with each, the game places its own hit shapes on a body and judges it from them (`hit_zones` `from: parts`) |
| `interchange_layout` | diamond partial_cloverleaf cloverleaf trumpet stack roundabout | its own | `road_leaves`: the game lays its own slip roads with road_leaves and road_joins |
| `interchange_over` | road motorway | needs none | a side or a direction |
| `job_arrive` | kerb bay drive_on park | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `job_place` | behind beside left right back none | needs none | a place or a layout slot |
| `job_repeat` | once loop | needs none | who or when |
| `job_step` | go wait roam chase flee leave_road stunt pick_up drop_off follow | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `job_stunt` | donuts burnout handbrake_turn j_turn jump drift | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `job_style` | traffic calm sporty racing reckless | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `job_tactic` | tail box_in ram alongside | its own | `game.drive`: the game's own code takes the car's throttle, steering and brakes and drives its own way, over the AI driver |
| `job_until` | time told | needs none | who or when |
| `joint` | none fixed hinge ball slider rope spring | its own | `ApplyImpulse`: the game's own script pushes the bodies each tick, a joint or motor of its own |
| `joint_motor` | none servo motor | its own | `ApplyImpulse`: the game's own script pushes the bodies each tick, a joint or motor of its own |
| `joint_motor_model` | force acceleration | needs none | a unit or an axis |
| `junction_control` | auto none give_way stop all_way_stop signals | not yet | |
| `junction_crossings` | auto none all | needs none | a place or a layout slot |
| `junction_kind` | plain roundabout mini_roundabout turbo_roundabout turning_place | not yet | |
| `junction_plan` | auto protected permitted | not yet | |
| `lane_control` | priority give_way stop | not yet | |
| `lens_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `light` | none directional point spot rect_area hemisphere | not yet | |
| `look_area` | none box sphere hull hulls everywhere | its own | `hull`: the place is the shape of the game's own model, whatever that is |
| `looks` | full head_only off | needs none | a level |
| `metering_mode` | centre_weighted average spot | needs none | a standard's own set |
| `movement_feel` | snappy balanced weighty | its own | `acceleration`: each walker's own acceleration, braking and turning numbers win over the feel, and its own script moves it its own way |
| `natural_grid` | area shared | needs none | an engine switch |
| `natural_look` | flat particles | its own | `fire_emitter`: draws an area's flames, smoke and embers with the game's own particle emitter recipes, beside `smoke_emitter` and `ember_emitter` |
| `network_layout` | grid radial organic none | not yet | |
| `off_hand_hold` | auto under over fist clip | its own | `clip` uses the game's own supporting hand pose named in off_hand_clip |
| `online_preset` | off action duel world | needs none | an engine switch |
| `online_priority` | low normal high vital | needs none | a level |
| `online_runs` | everything own own_and_launched | needs none | an engine switch |
| `particle_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `piece_edit` | move remove swap values shape paint | needs none | a kind of file or value |
| `piece_fit` | even fill repeat | its own | `building_parts`: a building's own entry names a piece modelled for one opening, in place of its style's fitted one |
| `piece_level` | stand_in real | needs none | a level |
| `play_on` | never start touch loop wind natural thunder | needs none | who or when |
| `point_bridge` | beam girder arch truss cable_stayed suspension trestle rope none | its own | `road_parts`: draws any part the road builds (a deck, pier, arch, parapet or strip) as the game's own object |
| `point_carry` | limits ground bridge tunnel | needs none | a role tag |
| `point_control` | priority give_way stop | not yet | |
| `point_height` | ground set | needs none | a kind of file or value |
| `puddle_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `puddles` | noise hollows | its own | `weather_shader`: draws wet ground, puddles and what settles its own way, with the game's own shader |
| `quality` | auto low medium high ultra | needs none | a level |
| `rain_ring_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `render_fidelity` | automatic precise performance | needs none | a level |
| `rig_reach` | body limbs off | needs none | a level |
| `rig_reach_method` | fabrik ccd sdls | needs none | an engine switch |
| `road` | none lane signal crossing road point section junction network bay fill change interchange | needs none | a role tag |
| `road_bridge` | beam girder arch truss cable_stayed suspension trestle rope none | its own | `road_parts`: draws any part the road builds (a deck, pier, arch, parapet or strip) as the game's own object |
| `road_bridge_arch` | under over | its own | `road_parts`: draws any part the road builds (a deck, pier, arch, parapet or strip) as the game's own object |
| `road_bridge_parapet` | wall railing rope none | its own | `road_parts`: draws any part the road builds (a deck, pier, arch, parapet or strip) as the game's own object |
| `road_from_control` | priority give_way stop | not yet | |
| `road_slip_side` | kerb far | needs none | a side or a direction |
| `road_style` | realistic low_poly cartoon pixel | its own | `road_parts`: draws any part the road builds (a deck, pier, arch, parapet or strip) as the game's own object |
| `road_to_control` | priority give_way stop | not yet | |
| `road_track` | circuit sprint | needs none | a role tag |
| `roof_orientation` | along across | needs none | a side or a direction |
| `roof_shape` | flat skillion gabled half_hipped hipped pyramidal gambrel mansard dome onion round saltbox | its own | `piece_swap`: puts the game's own template in a building's place, roof and storeys too |
| `rotor_spin` | anticlockwise clockwise | needs none | a side or a direction |
| `seat` | none driver passenger | needs none | a role tag |
| `seat_fire` | no inside lean_out | not yet | |
| `settled_edges` | soft hard steps custom | its own | `custom`: cuts the edges with the game's own edge shader, which the world names in edge_shader |
| `settled_look` | flat layer | its own | `weather_shader`: draws wet ground, puddles and what settles its own way, with the game's own shader |
| `shape` | none box sphere capsule plane cylinder cone | its own | `model`: the object shows the game's own model instead, made as code with make_game_model or brought as a file |
| `sky_ramp_by` | brightness height | needs none | a unit or an axis |
| `soft` | none rope cloth jelly balloon | its own | `game.make_soft`: the game's own script makes a soft thing of any shape, giving its own points and the links between them |
| `split_screen` | auto side_by_side stacked off | needs none | a place or a layout slot |
| `stand` | side centre none | not yet | |
| `starter_place` | auto hand other_hand stowed | needs none | a place or a layout slot |
| `stick_dead_zone_shape` | axis round | needs none | a unit or an axis |
| `stream_priority` | always high normal low far | needs none | a level |
| `streaming` | engine racing open_world flying top_down arena rooms | needs none | an engine switch |
| `streaming_order` | view ahead around | needs none | an engine switch |
| `style_ground` | windows shops plain | its own | `piece_swap`: puts the game's own template in a building's place, roof and storeys too |
| `style_roof` | flat skillion gabled half_hipped hipped pyramidal gambrel mansard dome onion round saltbox | its own | `piece_swap`: puts the game's own template in a building's place, roof and storeys too |
| `surface` | asphalt concrete steel cobbles rock wood gravel dirt grass sand mud snow ice | not yet | |
| `talk_body` | full head_only off | needs none | a level |
| `talk_hand` | right left both | needs none | a side or a direction |
| `teaching_effort` | quick normal long | needs none | a level |
| `terrain_shadows` | full long near none | needs none | a level |
| `tone_mapping` | agx aces_filmic neutral reinhard cineon linear none custom | its own | `custom`: the game's own colour curve shader, named in tone_mapping_shader, turns light into screen colours instead, as three.js's CustomToneMapping |
| `tow` | none ball fifth_wheel bar rope | its own | `joint`: a joint of the game's own choosing couples it instead |
| `traffic_side` | right left | needs none | a side or a direction |
| `upscaler` | automatic engine smooth whole_pixels metalfx | needs none | an engine switch |
| `upscaler_work` | automatic full fast | needs none | a level |
| `use_as` | door drawer lid touch none | its own | `use_hinge`, `use_axis` and `use_opens`: it turns or slides any way the game says; or `touch`, and its script moves it on the event `used` |
| `vehicle` | none car wheel boat propeller rudder dive_plane foil aircraft wing rotor jet skirt | needs none | a role tag |
| `vehicle_boost` | none nitrous thrust | not yet | |
| `vehicle_contact` | sweep ray | needs none | an engine switch |
| `vehicle_control` | none steering throttle brake clutch gear handbrake door wiper footrest | needs none | a role tag |
| `vehicle_effect` | none boost tyre_smoke exhaust skim | needs none | who or when |
| `vehicle_engine` | running off | needs none | who or when |
| `vehicle_lamp` | none dipped main_beam side brake reverse indicator_left indicator_right fog_front fog_rear beacon | needs none | a role tag |
| `vehicle_part` | engine ignition fuel_tank steering panel | needs none | a role tag |
| `vehicle_reset` | none event put_back | its own | `event`: the game's own rules answer `vehicle_crashed` their own way |
| `vehicle_sounds` | all engine off | its own | `off`: the game's own scripts sound the car |
| `vehicle_start` | ground placed | needs none | who or when |
| `vehicle_tyres` | realistic simple | not yet | |
| `voice_chat` | off everyone team nearby rooms | its own | `rooms`: the game's own rule, each player's voice.room set by its scripts |
| `walk_floor` | none ground grass rough trail path pavement road crossing by_material | not yet | |
| `water` | none ocean lake river pool | not yet | |
| `water_look` | auto realistic toon low_poly pixel hand_drawn voxel | its own | `water_shader`: colours the water's surface with a shader of the game's own |
| `water_physics` | simple realistic bouncy custom | its own | `custom`: the game's own thickness, bounce, wave reach, push and splash size |
| `water_reflections` | sky screen | needs none | an engine switch |
| `water_splash_look` | auto realistic cartoon | its own | `water_splash_kinds`: draws a kind of splash, ring or wake with one of the game's own particle emitter recipes |
| `water_splashes` | auto off low medium high | needs none | a level |
| `wheel_differential` | open limited_slip locked | not yet | |
| `wind_source` | none directional radial vortex thermal | not yet | |
| `window_mode` | borderless windowed | needs none | an engine switch |
| `wing_control` | none pitch roll yaw flap pitch_roll pitch_yaw | needs none | a role tag |

## Types

| Type | Answer | Door, reason |
|---|---|---|
| `ActionEquals` | needs none | a kind of file or value |
| `Again` | needs none | who or when |
| `AiDemandForce` | needs none | a level |
| `AiDetail` | needs none | a level |
| `AiErrandStep` | its own | `game.order`: the game's own script orders the character through steps of its own, one order at a time, the next as it hears `order_done` |
| `AiFightNode` | not yet | |
| `AiObeys` | needs none | who or when |
| `AiObeysWord` | needs none | who or when |
| `AiOrderBreak` | needs none | who or when |
| `AiPick` | not yet | |
| `AiReports` | needs none | a level |
| `AiRide` | not yet | |
| `AiSenseRule` | not yet | |
| `AiStance` | its own | `gives_way`'s `state`: a yes-or-no value the game's own script or story sets says when the character owns up |
| `AiTeam` | needs none | a place or a layout slot |
| `Angle` | needs none | a standard's own set |
| `ArtShape` | its own | `own`: no part takes a style from the sheet, and each draws as the game's own settings say (the page on the `own` shape lists them) |
| `AssetKind` | needs none | a kind of file or value |
| `AssetSource` | needs none | a kind of file or value |
| `Axis` | needs none | a unit or an axis |
| `BodyWord` | its own | `AnimationTrack`: a sign or reaction of the game's own is its own clip, played by its script |
| `Climbable` | needs none | an engine switch |
| `CollisionMode` | not yet | |
| `ComputePictureFormat` | needs none | a standard's own set |
| `ComputeRun` | needs none | who or when |
| `ComputeValue` | needs none | a kind of file or value |
| `CreatureDoing` | not yet | |
| `CreatureNature` | needs none | a role tag |
| `CreatureNode` | its own | `game.order`: the game's own script decides by checks of its own and orders the creature to go and look, hunt whom it picks, run, stay or go back to its kind's trees |
| `CreaturePick` | its own | `game.order`: the game's own script decides by checks of its own and orders the creature to go and look, hunt whom it picks, run, stay or go back to its kind's trees |
| `CreatureSet` | needs none | who or when |
| `DialMatch` | needs none | a kind of file or value |
| `DrinkAt` | needs none | a place or a layout slot |
| `EffectValue` | needs none | a kind of file or value |
| `EmissionDirection` | needs none | a side or a direction |
| `EmitterShape` | its own | `mesh`: the recipe's own triangles |
| `Ending` | needs none | a kind of file or value |
| `Expectation` | its own | `state`: a check reads any shared-state value, which the game's own script sets for whatever it wants checked |
| `FeedOn` | needs none | who or when |
| `FilmCamera` | its own | `path`: the game's own camera path |
| `FleeFrom` | needs none | who or when |
| `FlipbookLayout` | needs none | a place or a layout slot |
| `FlipbookMode` | needs none | who or when |
| `Framing` | needs none | a standard's own set |
| `GhostLook` | its own | `shader`: names one of the game's own shaders to draw the ghost its own way |
| `HappeningDoer` | needs none | who or when |
| `HeadFor` | needs none | a place or a layout slot |
| `HideRepeats` | its own | `shader`: one of the game's own shaders lays its pictures its own way |
| `HoldFacing` | needs none | who or when |
| `HuntWhom` | needs none | who or when |
| `Language` | needs none | a kind of file or value |
| `LeaderboardBetter` | needs none | a side or a direction |
| `LeaderboardFormat` | its own | `suffix`: appends the game's own unit label to formatted scores |
| `LeaderboardReplayPolicy` | needs none | a level |
| `LeaderboardReset` | needs none | who or when |
| `LeaderboardSource` | its own | `script_submit`: the game's own script computes any score and submits it through `game.keep("leaderboard_submit:<id>", ...)` |
| `LeaderboardTrigger` | its own | `on_script_submit`: the game's own script decides when a run ends and submits it through `game.keep("leaderboard_submit:<id>", ...)` |
| `LicenceStatus` | needs none | a kind of file or value |
| `LookAt` | needs none | a place or a layout slot |
| `LoreFact` | needs none | a kind of file or value |
| `MagFilter` | needs none | a standard's own set |
| `MaterialType` | not yet | |
| `MinFilter` | needs none | a standard's own set |
| `MissionEnd` | its own | `on_start`: the ending step's effects write any ending of the game's own |
| `MissionFail` | its own | `state`: any shared-state value the game's own rules set |
| `MissionGoal` | its own | `state`: any shared-state value the game's own rules set |
| `ModelRotation` | needs none | a unit or an axis |
| `ModelSpin` | needs none | a unit or an axis |
| `Needs` | needs none | who or when |
| `NetworkAgent` | not yet | |
| `Orientation` | needs none | a side or a direction |
| `Origin` | needs none | who or when |
| `OutlineWidthMode` | needs none | a unit or an axis |
| `ParamValue` | needs none | a kind of file or value |
| `Parent` | needs none | a kind of file or value |
| `PictureUse` | needs none | a role tag |
| `RegionColour` | its own | `layers`: a game paints its own picture over the region, or replaces the region's picture, when neither multiplying nor setting the average is the look it wants |
| `ScreenLanguage` | needs none | a kind of file or value |
| `SearchRound` | needs none | a place or a layout slot |
| `ShaderLanguage` | needs none | a kind of file or value |
| `ShapeInOut` | needs none | a side or a direction |
| `ShapeStyle` | needs none | a place or a layout slot |
| `Side` | needs none | a side or a direction |
| `SituationOver` | needs none | who or when |
| `SoundPick` | its own | `when`: each sound of a set kept for a dial the game's own script sets in shared state, so the script picks which plays |
| `StateEquals` | needs none | a kind of file or value |
| `TextureMode` | needs none | a standard's own set |
| `TextureWrap` | needs none | a standard's own set |
| `TweakKind` | needs none | a kind of file or value |
| `UniformValue` | needs none | a kind of file or value |
| `ViewRedraw` | needs none | an engine switch |

## 2D games' own doors

Where a 2D game's list has a door of its own; every other 2D setting takes its row above.

| Setting | Answer | Door, reason |
|---|---|---|
| `shape` | its own | `sprite`: the game's own picture draws in the shape's place |

## Behaviours

Every "pick one" setting of the behaviour library: its own, `replace_script`: the game's own Luau script does the job its own way.
