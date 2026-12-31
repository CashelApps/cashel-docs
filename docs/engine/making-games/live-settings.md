---
title: "Live settings"
description: "A script can change an object's settings, its model or a whole material while the game plays, for power-ups, upgrades and waves that get harder."
part: "making-games"
slug: "making-games/live-settings"
order: 106
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Live settings

A script can change an object's settings, its model or a whole material while the game plays, for power-ups, upgrades and waves that get harder. This guide lists what can change, what can't and which call to use instead. Read it when something in your game should be different after the player earns it.

Live settings: a script can change nearly any setting of an object, or of a whole material, while the game plays. Use it for what a game does to its things: boots that double a walking speed, a sword that becomes a better model, enemies that turn faster each wave, a gate whose lamp reaches further once it opens, every rune in a temple lit at once. The change is part of the game: every player sees it, saves and rewinds keep it and a restart undoes it.

One object: `game.set_setting(object, key, value, whose)`. `whose` is `"object"` for a setting of the object's own, such as `particle_emitter` or `drag_area`, or the kind or the id of a behaviour it carries, such as `"character.move"`; leave it out for a behaviour's setting of that key, or else the object's own, and name one when two behaviours have it. Give it what the scene would hold: a number, true or false, a choice's word, a `Color3` or `"#ff8800"`, a `Vector3` or a list of numbers, or the id or the name of an asset, a material or another object. `nil` gives the setting back as the scene has it. `game.setting(object, key, whose)` reads it, the new value at once after a change; name `"object"` to read one that has its own call.

The familiar names change the same settings: a `Humanoid`'s `WalkSpeed`, `JumpHeight`, `JumpPower` and `MaxSlopeAngle`; a part's `Material`, `MaterialVariant`, `Shape` and `CastShadow`; `part.MeshId = "gold_sword"` or `part:ApplyMesh(other)` for another model; and `part:SetAttribute("weapon.damage", 30)` for any behaviour's setting, where `weapon` is its id or its kind on that object. `GetAttribute("weapon.damage")` reads it back.

Everything made of one material: `game:GetService("MaterialService"):GetMaterialVariant("Rune")`, called inside a handler, is the game's own material of that name or id. Setting its `Color`, `Transparency`, `Metalness`, `Roughness`, `EmissiveTint`, `EmissiveStrength` or `StudsPerTile`, or another number or colour of it with `SetAttribute("clearcoat", 1)`, changes every object that wears it. `game.set_material_setting("Rune", key, value)` does the same and takes `nil` to give one back. A material's pictures and type can't change: make a second material and give the objects that one with `MaterialVariant`.

A script can swap to any model the game holds, whether an object shows it yet or not, so make or import the model first. The object keeps its place, speed, size, rider and joints. One whose `collider` is a shape made from its model collides by the new model's, as long as some object of the game, such as one in ServerStorage, shows that model with the same `collider`; without one it collides as a box, and the playtest says so.

A vehicle's parts: change a wheel's `tyre_grip` or `brake_torque`, a wing's `wing_area` or a jet's `propeller_thrust` on that part, and its engine's settings on the vehicle: `game.set_setting(game.find("front_left"), "tyre_grip", 1.6)`. The vehicle drives by it from the next tick, and a part that is on no vehicle refuses it.

For a while: keep when the change ends in an attribute, never only in a local, so a save made half way still ends it, and give the setting back with `nil`, so a change to the scene's own value isn't lost. The script below does both.

When it says no: a setting that can't change stops the script on that line, keeps the old value and says why, or which call changes it instead. Before writing the script, look: `read_game` with `find` shows `in_play` beside each setting that doesn't simply change: `now and then` (the object's body or model is made again, so not every tick), `no`, or the call to use.

Limits: a tick takes 512 changes to objects' own settings and to materials, 64 of them ones marked `now and then`, and an object keeps up to 64 changed settings at once. Writing the value a setting already has costs nothing and a real change costs a little, so change one when the game changes, not every tick; for something that moves every frame use the calls made for it (`TweenService`, `game.set_light`, `game.set_colour`). A sun's, a camera's, a reflection probe's or the world object's own settings cost more in a big scene, so change those now and then too.

Copies and scenes: a `Clone` starts with its original's own changes, and the parts a template brings with it, such as its wheels, with the game's own values. A copy from `game.spawn` or `game.spawn_xyz` starts with the game's own values, and takes `game.set_setting` in the call that made it, before anyone sees it. After `game.load_scene` everything starts with the game's own values, so set what should last again in `on_scene_enter`.

Online, when each player's machine runs only that player's own things (`online_runs` set to `own` or `own_and_launched`, or a persistent world), scripts read a change to one of those at once and the change itself takes hold a few ticks later, half a second at most, on the same tick for everyone, so nothing jumps on that player's screen. Time what follows from it by what the game shows, not by the line that asked for it.

Prove it: print `game.setting(...)` before, during and after in playtest_game, look at a picture of a change people should see, then run run_game_sync_test.

### A power-up that ends

```luau
-- scripts/boots.luau, on a pair of boots: whoever touches them walks twice as fast for ten seconds, and everything made of "Rune" glows until then.
local Players = game:GetService("Players")
local MaterialService = game:GetService("MaterialService")
local boots = script.Parent

boots.Touched:Connect(function(other)
  if not Players:GetPlayerFromCharacter(other) or (other:GetAttribute("fast_until") or 0) > 0 then
    return
  end
  other:SetAttribute("fast_until", game.time() + 10)
  other.Humanoid.WalkSpeed *= 2
  MaterialService:GetMaterialVariant("Rune").EmissiveStrength = 12
end)

game:GetService("RunService").Heartbeat:Connect(function()
  local ended, still_fast = false, false
  for _, player in Players:GetPlayers() do
    local hero = player.Character
    local ends = hero and hero:GetAttribute("fast_until") or 0
    if ends > game.time() then
      still_fast = true
    elseif ends > 0 then
      ended = true
      hero:SetAttribute("fast_until", 0)
      game.set_setting(hero, "WalkSpeed", nil)
    end
  end
  if ended and not still_fast then
    game.set_material_setting("Rune", "emissive_intensity", nil)
  end
end)
```

### Settings with their own call

- `user_data`: `Part.SetAttribute`.
- `position`: `game.set_position` or `game.set_position_xyz` or `Part.Position`.
- `rotation`: `game.set_rotation` or `Part.Orientation` or `Part.CFrame`.
- `scale`, `size`: `game.set_size` or `Part.Size`.
- `velocity`: `game.set_velocity` or `game.set_velocity_xyz` or `Part.Velocity`.
- `starter_pack`, `starter_place`: `game.give_starter_gear`.
- `colour`: `game.set_colour` or `Part.Color`.
- `material`: `Part.Material` or `Part.MaterialVariant`.
- `material_tint`: `game.set_tint`.
- `material_colours`: `game.set_material_colour`.
- `decoration`: `Terrain.Decoration`.
- `grass_length`: `Terrain.GrassLength`.
- `cast_shadow`: `Part.CastShadow`.
- every setting of highlights: `game.set_highlight`.
- `glow_colour`, `glow_strength`: `game.set_glow`.
- `render_fidelity`: `game.set_fidelity` or `Part.RenderFidelity`.
- `light_colour`: `game.set_light`.
- `intensity`: `game.set_light` or `Part.Brightness`.
- `look_area_priority`, `look_area_weight`: `game.set_look_area`.
- `fov`: `game.set_camera_field_of_view` or `Camera.FieldOfView`.
- `camera_type`: `game.set_camera_type` or `Camera.CameraType`.
- `exposure`: `Lighting.ExposureCompensation`.
- `body`: `game.set_anchored` or `Part.Anchored`.
- `density`, `friction`, `restitution`: `game.set_physical_properties` or `Part.CustomPhysicalProperties`.
- `parent_bone`: `Part.Parent`.
- `joint_limits`: `game.set_joint_limits`.
- `joint_length`: `game.set_joint_length`.
- `joint_damping`, `joint_stiffness`: `game.set_joint_spring`.
- `joint_swing_1`, `joint_swing_2`: `game.set_joint_swing`.
- `joint_motor_target`: `game.set_joint_target`.
- `joint_motor_damping`, `joint_motor_force`, `joint_motor_model`, `joint_motor_speed`, `joint_motor_stiffness`: `game.set_joint_motor`.
- `click_reach`: `ClickDetector.MaxActivationDistance`.
- `water_colour`: `game.set_water` or `Part.WaterColor`.
- `water_transparency`: `game.set_water` or `Part.WaterTransparency`.
- `water_wave_size`: `game.set_water` or `Part.WaterWaveSize`.
- `water_wave_speed`: `game.set_water` or `Part.WaterWaveSpeed`.
- `sea_state`: `game.set_sea_state`.
- `water_physics`: `game.set_water_physics`.
- `gravity`: `game.set_gravity` or `Workspace.Gravity`.
- `gravity_surface`, `gravity_towards`: `game.set_gravity_towards`.
- every setting of cloud kinds, every setting of clouds, every setting of real sky, every setting of world air, the world's `ambient_occlusion_intensity`, the world's `ambient_occlusion_radius`, the world's `ambient_occlusion`, the world's `antialias` and 53 more: `game.set_lighting` or `game.tween_lighting`.
- `sun_angular_size`: `Sky.SunAngularSize`.
- `day_length`: `Lighting.DayLength`.
- `star_exposure`, `stars_all_round`: `Lighting.StarExposure` or `Lighting.StarsAllRound`.
- `environment_intensity`: `game.set_lighting` or `Lighting.EnvironmentIntensity`.
- `global_wind`: `game.set_wind` or `Workspace.GlobalWind`.
- `rain`: `game.set_lighting` or `Lighting.Rain`.
- `snow`: `game.set_lighting` or `Lighting.Snow`.
- `ground_wetness`: `game.set_lighting` or `Lighting.GroundWetness`.
- `contrast`: `ColorCorrectionEffect.Contrast`.
- `saturation`: `ColorCorrectionEffect.Saturation`.
- `tint_colour`: `ColorCorrectionEffect.TintColor`.
- `bloom_strength`: `BloomEffect.Intensity`.
- `bloom_radius`: `BloomEffect.Size`.
- `bloom_threshold`: `BloomEffect.Threshold`.
- the world's `screen_effect_uniforms`, `weather_shader_uniforms`: `Lighting.SetShaderParameter`.
- `spring_drag`, `spring_gravity`, `spring_stiffness`, `spring_wind`: `game.set_springs` or `game.set_spring_scale`.
- `volume`: `game.set_sound` or `Sound.Volume`.
- `playback_speed`: `game.set_sound` or `Sound.PlaybackSpeed`.
- `roll_off_min`: `Sound.RollOffMinDistance`.
- `roll_off_max`: `Sound.RollOffMaxDistance`.
- the world's `aperture`: `DepthOfFieldEffect.Enabled` or `DepthOfFieldEffect.InFocusRadius`.
- the world's `focus`: `DepthOfFieldEffect.FocusDistance`.
- `sound`: `game.set_sound` or `Sound.SoundId`.

### Settings that can't change in play

Everything else a 3D object takes can change.

- `camera`, `copy_of`, `copy_part`, `copy_removed`, `marker`, `only_while_building`, `player_seats`, `player_stays` and 4 more: it decides what the object is as the game opens.
- every setting of fire and flow, every setting of precipitation, every setting of region, every setting of sound groups, every setting of wind gusts and sway, every setting of wind turbulence, `copy_bend`, `copy_lean` and 9 more: the game builds this as it opens.
- every setting of ground look, `climate`, `colour_map`, `cover_look`, `cover_models`, `deep_ground`, `dig_layers`, `dig_leaves` and 21 more: the ground is made as the game opens; game.fill_block and game.dig_ball reshape it in play.
- every setting of ai detail, every setting of character drawing switches, every setting of cloud switches, every setting of draw and shadow switches, every setting of drawing speed switches, every setting of drawing switches, every setting of grass and water switches, every setting of light and detail switches and 44 more: it chooses how the engine does its work for the whole game.
- `day_animation`: the clips played by the hour are picked as the game opens.
- `look_area`: the place is marked out as the game opens; game.set_look_area shows and hides one with look_area_weight.
- `joint_anchor`, `joint_axis`, `joint_motor`, `joint_to_anchor`, `joint_to`, `joint`: the joint is made with it, so make another with game.join.
- every setting of trailers and towing: the hitch is made with it as the game opens.
- every setting of soft bodies: its soft body is made with it as the object starts.
- every setting of ignition and keys, every setting of vehicle controls, `cabin`, `differential`, `engine`, `flight_model`, `fuel_tank`, `gear_ratios` and 28 more: the vehicle is built with it, so swap in another vehicle that has the value you want.
- every setting of driver profiles, `driver_job_start`, `driver_job`: a driver's job is worked out as the game opens.
- every setting of ai model answers, every setting of ai models, every setting of driver defaults, every setting of gamepad aim, every setting of gamepad sticks, every setting of show box, the world's `reflexes`, `air_density` and 25 more: it is set once for the whole game, before it opens.
- every setting of bridges, every setting of grown road networks, every setting of junction plans, every setting of junctions, every setting of lane signals, every setting of network lots, every setting of network road surfaces, every setting of paths and trails and 14 more: the roads are laid as the game opens.
- every setting of building footprints, every setting of building styles, every setting of floor plans, every setting of recipe piece edits, every setting of skyline and ground: buildings are put up as the game opens.
- every setting of walking floors: the ways characters can walk are worked out as the game opens.
- every setting of living routines: what characters can use is listed as the game opens; an object's own offer_while or offer_unless opens and shuts it in play.
- `break_detail`, `break_inside`, `break_load`, `break_style`, `breakable`, `chip_size`: how it breaks is settled as the game opens.
- `flow_direction`, `flow_speed`, `keep_water_out`, `shore_wave_direction`, `shore_wave_foam`, `shore_wave_period`, `shore_wave_sets`, `shore_wave_shelter` and 9 more: water is made as the game opens.
- every setting of online play, every setting of voice chat, `local_players`, `split_screen`: it is agreed before players join.
- `day_clip`: the day is laid out by it as the game opens; game.set_lighting and game.tween_lighting change the sky and the light in play.
- every setting of cloth: its cloth is made with it as the object starts.
- every setting of block world: the blocks are laid out as the game opens; game.set_block changes them in play.
- `ground_shares`, `landscape_steps`: it is the Studio's own note about the game.
- every setting of characters: characters are made up as the game opens; game.apply_description dresses one in play.
- every setting of crowds: the crowd is planned as the game opens; game.crowd_fill says how many of its people are out and game.crowd_tell what they do.
- `environment`, `lens_dirt`, `lut`, `sky_ramp`, `sky`: the sky and the finished picture are made with it as the game opens.

A 2D game's objects take the same calls, and `read_game` shows `in_play` beside their settings too.
