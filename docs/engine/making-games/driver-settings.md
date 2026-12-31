---
title: "Driver settings"
description: "This guide lists AI driver settings by what they are for, with names you may know from other games and good starting values for each style."
part: "making-games"
slug: "making-games/driver-settings"
order: 128
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Driver settings

This guide lists AI driver settings by what they are for, with names you may know from other games and good starting values for each style. Read it when tuning how AI drivers behave.

Driver settings, grouped by what they do.

Style and pace: `driver_style`, `driver_profile`, `driver_speed`, `driver_speed_limit`, `driver_corner_grip`, `driver_acceleration`, `driver_braking`, `driver_chaos`, `driver_variety`, `driver_skill`, `driver_reaction`, `driver_shock`, `driver_boost`.
Gaps and stopping: `driver_gap`, `driver_standstill_gap`, `driver_stop_line_gap`, `driver_stopping`.
Junctions and courtesy: `driver_keep_clear`, `driver_politeness`, `driver_patience`, `driver_lights`, `driver_miss_green`, `driver_make_way`.
Seeing and signalling: `driver_look_ahead`, `driver_sweep_reach`, `driver_eye_height`, `driver_indicating`, `driver_flash`, `driver_flash_reach`, `driver_horn_reach`, `driver_calls_for_way`.
Passing and lanes: `driver_passing`, `driver_oncoming`, `driver_lane_change`, `driver_lanes`, `driver_pass_wait`, `driver_pass_room`, `driver_pass_berth`, `driver_pass_margin`, `driver_pass_slow`.
Going somewhere and parking: `driver_destination`, `driver_arrive`, `driver_roam`, `driver_roam_near`, `driver_roam_reach`, `driver_stay`, `driver_goal_reach`, `driver_rough`, `driver_tracks`.
Following a leader: `driver_follow`, `driver_follow_place`, `driver_follow_distance`, `driver_follow_gap`, `driver_follow_catch_up`, `driver_follow_give_up`, `driver_follow_lights`, `driver_follow_cars`.
Chasing and fleeing: `driver_chase`, `driver_target`, `driver_chase_tactic`, `driver_chase_effort`, `driver_chase_gap`, `driver_chase_give_up`, `driver_chase_chaos`, `driver_chase_ram_speed`, `driver_chase_box_gap`, `driver_chase_squeeze`, `driver_chase_leave_road`.
Temper and road rage: `driver_temper`, `driver_offence_horn`, `driver_offence_flash`, `driver_offence_cut_up`, `driver_offence_rude`, `driver_offence_fist`, `driver_rage_reply`, `driver_rage_sign`, `driver_rage_tailgate`, `driver_rage_tailgate_gap`, `driver_rage_tailgate_time`, `driver_rage_chase`, `driver_rage_chase_time`, `driver_rage_ram`, `driver_rage_ram_temper`, `driver_rage_stop_time`, `driver_rage_drive_off_temper`, `driver_rage_drive_off_time`, `driver_rage_give_up`.
Jobs: `driver_job`, `driver_job_start`.

If you know it as … use …
`speedFactor` (SUMO): `driver_speed` (share of the limit).
`speedDev` (SUMO): `driver_variety`.
`impatience` (SUMO): `driver_patience` (the other way up: 1 is most patient).
`lcStrategic` (SUMO): `driver_lane_change` `needed`.
`lcSpeedGain`, `lcKeepRight` (SUMO): `driver_lane_change` `free`.
`lcCooperative` (SUMO): `driver_politeness`.
`device.bluelight` (SUMO): `calls_for_way` on the caller's `car` state, or its `driver_calls_for_way`; `driver_make_way` on the others.
`SetVehicleSiren` (GTA V, FiveM): `siren` on its `car` state.
`jmDriveAfterRedTime`, `ignore_lights_percentage` (SUMO, CARLA): `driver_lights` `run`.
`distance_to_leading_vehicle` (CARLA): `driver_standstill_gap`.
`vehicle_percentage_speed_difference` (CARLA): `driver_speed` (30% slower is 0.7).
`auto_lane_change` (CARLA): `driver_lane_change`.
`ignore_vehicles_percentage`, `ignore_walkers_percentage` (CARLA): no setting: drivers always see cars and people.
`set_path`, `set_route` (CARLA): `driver_destination`, or a `driver_job`.
driving style flags (`SetDriveTaskDrivingStyle`) (GTA V, FiveM): `driver_style`, with `driver_lights` and `driver_passing` for single flags.
`SetDriverAggressiveness` (GTA V, FiveM): `driver_chaos`; `driver_temper` for taking offence.
`SetDriveTaskCruiseSpeed` (GTA V, FiveM): `driver_speed` and the lane's `speed_limit`.
`TaskVehicleDriveToCoord` (GTA V, FiveM): `driver_destination`.
`TaskVehicleDriveWander` (GTA V, FiveM): `driver_roam`.
`TaskVehicleChase`, `TaskVehicleEscort` (GTA V, FiveM): `driver_chase` `pursue`, `driver_follow`.
`TaskVehiclePark` (GTA V, FiveM): `driver_arrive` `park`.

Styles change these defaults; a car’s own settings come first.
`traffic`: every setting at its own default.
`calm`: driver_speed 0.9, driver_corner_grip 0.35, driver_acceleration 0.2, driver_reaction 1.1, driver_gap 2.5, driver_politeness 0.8, driver_patience 0.8, driver_temper 0.1.
`sporty`: driver_speed 1.15, driver_corner_grip 0.7, driver_acceleration 1.0, driver_braking 0.6, driver_reaction 0.6, driver_gap 1.0, driver_politeness 0.3, driver_patience 0.35, driver_passing careful, driver_oncoming overtake, driver_temper 0.45.
`racing`: driver_speed_limit ignore, driver_corner_grip 0.8, driver_acceleration 1.0, driver_braking 0.7, driver_reaction 0.4, driver_boost racing, driver_gap 0.6, driver_keep_clear 0.5, driver_politeness 0.2, driver_patience 0.2, driver_make_way 0.0, driver_passing racing, driver_oncoming overtake, driver_temper 0.55.
`reckless`: driver_speed_limit ignore, driver_corner_grip 0.95, driver_acceleration 1.0, driver_braking 0.7, driver_chaos 0.5, driver_reaction 0.4, driver_boost racing, driver_gap 0.5, driver_keep_clear 0.0, driver_politeness 0.0, driver_patience 0.0, driver_lights run, driver_make_way 0.0, driver_indicating 0.4, driver_passing aggressive, driver_oncoming overtake, driver_temper 0.9.
