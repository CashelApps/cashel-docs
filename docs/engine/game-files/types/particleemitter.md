---
title: "ParticleEmitter"
description: "A particle emitter recipe with Roblox ParticleEmitter names in snake_case, in metres and seconds."
part: "game-files"
slug: "game-files/types/particleemitter"
order: 319
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ParticleEmitter

A particle emitter recipe with Roblox ParticleEmitter names in snake_case, in metres and seconds. Objects use it through their particle_emitter setting.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `acceleration` | 3 × number | no | A steady push in metres a second squared; [0, -9.8, 0] falls. |
| `air_drag` | number | no | Quadratic drag coefficient, in inverse metres, for flight relative to the wind. Brownian wander is added separately. Needs game format 107. |
| `air_drag_size` | true or false | no | Multiply air_drag by the square of the particle's width at birth. Needs game format 107. |
| `brightness` | number | no | A multiplier on its light; above 1 glows. |
| `brownian_force` | number | no | Peak-to-peak random acceleration on each axis, in metres a second squared. Needs game format 107. |
| `brownian_step` | number | no | Effect seconds between independent Brownian acceleration kicks. Defaults to 1/60. Needs game format 107. |
| `burst_count` | whole number from 0 | no | Particles born together at start_delay, alongside the steady rate. Set rate to 0 for a burst alone. Needs game format 101. |
| `burst_interval` | any or number | no | Seconds between bursts, or 0 for one burst. Repeats stop at start_delay plus duration when duration is set. Needs game format 101. |
| `collision_bounce` | number | no | How much speed a bounce keeps. |
| `collision_friction` | number | no | How much a slide slows them. |
| `collision_mode` | text | no | What particles do when they meet the world. One of disabled, rigid, hide_on_contact. |
| `colour` | text matching `^#[0-9a-f]{8}$` or list of list | no | A colour "#rrggbbaa", or points [time, "#rrggbbaa"] over each life. |
| `drag` | number | no | How many times a second drag halves each particle's speed over the wind: its launch speed, and what acceleration adds too with drag_slows_acceleration, smoothly or in drag_step's steps. |
| `drag_slows_acceleration` | true or false | no | Whether drag slows what acceleration adds too, so a falling particle reaches a top speed, as Blender's damping does. Needs game format 55. |
| `drag_step` | number | no | Seconds between the moments drag slows particles, as Blender's damping slows them once a frame (1/fps), at least 0.001; 0 slows smoothly. Needs game format 55. |
| `duration` | number | no | Seconds it starts particles for, then stops; 0 for ever (Blender's frame_end). Needs game format 51. |
| `emission_direction` | text | no | The face of its object it launches from; top is +y. One of top, bottom, left, right, front, back. |
| `enabled` | true or false | no | Whether it starts particles. |
| `flipbook_blend_frames` | true or false | no | Whether frames fade into each other. |
| `flipbook_framerate` | number or 2 × number | no | Frames a second: a number, or [least, most] for each particle to pick from. |
| `flipbook_layout` | text | no | How the texture is cut into frames. One of none, grid2x2, grid4x4, grid8x8, custom. |
| `flipbook_mode` | text | no | How the frames play. One of loop, one_shot, ping_pong, random. |
| `flipbook_size_x` | whole number from 1 | no | Frames across, from 1 to 64, for custom. |
| `flipbook_size_y` | whole number from 1 | no | Frames down, from 1 to 64, for custom. |
| `flipbook_start_random` | true or false | no | Whether each starts on a random frame. |
| `gradient_map` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A toon ramp picture for stepped light: a strip whose red, read left to right, steps the sun's light. Used on cards without the six-way light pair. |
| `launch_velocity` | 3 × number | no | Metres a second every particle is also launched at, along the emitter's own axes, turned with its object (Blender's object_align_factor). Needs game format 56. |
| `lifetime` | number or 2 × number | no | Seconds each lives: a number, or [least, most] for each particle to pick from. |
| `light_emission` | number | no | 0 blends normally, 1 adds light. |
| `light_influence` | number | no | 0 unlit, 1 lit by the scene. |
| `lightmap_negative` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | Six-way light for smoke (Unity's): red, green and blue are the smoke lit from the left, the bottom and the front. Set it with lightmap_positive to light cards. A lone map is unread. |
| `lightmap_positive` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | Six-way light for smoke (Unity's): red, green and blue are the smoke lit from the right, the top and the back. Set it with lightmap_negative to light cards. A lone map is unread. |
| `locked_to_part` | true or false | no | Whether particles move with their object. |
| `model` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A model asset drawn for each particle. Meshes use the model's own materials. Recipes with their own trails or world collision draw cards instead. |
| `model_instances` | list of object | no | Named nodes of the model to choose from once per birth. Leave out to draw the whole model. |
| `model_pick_random` | true or false | no | Choose a random member of model_instances at birth. Otherwise particles cycle through the list in order. |
| `model_rotation` | text | no | How a model particle starts turned, using Blender's axis names. One of none, nor, nor_tan, vel, glob_x, glob_y, glob_z, ob_x, ob_y, ob_z. |
| `model_rotation_random` | number | no | The share of a random orientation mixed into a model particle's starting turn. |
| `model_spin` | text | no | The axis about which rot_speed turns a model particle. One of none, velocity, horizontal, vertical, global_x, global_y, global_z, rand. |
| `motion_vector_map` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | How each flipbook frame's pixels move to the next, red across and green down, 0.5 for none and 0 or 1 a tenth of a frame. Used on cards with flipbook_blend_frames and a flipbook that plays more than one frame rather than picking a still. |
| `name` | text | no | The name people see. |
| `normal_map` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A picture of surface bumps (green up, as glTF): each pixel is lit by the sun from the way its bump faces. Used on cards without the six-way light pair. |
| `orientation` | text | no | How its picture faces. One of facing_camera, facing_camera_world_up, velocity_parallel, velocity_perpendicular. |
| `rate` | number | no | Particles a second. |
| `rot_speed` | number or 2 × number | no | Degrees a second it turns: a number, or [least, most] for each particle to pick from. |
| `rotation` | number or 2 × number | no | Starting turn in degrees: a number, or [least, most] for each particle to pick from. |
| `shape` | text | no | The shape particles start in, sized by the object's scale; mesh is shape_mesh's own triangles, launching along their normals as Blender's emitter meshes do (needs game format 56). One of box, sphere, cylinder, disc, mesh. |
| `shape_in_out` | text | no | Which way they leave a round shape. One of outward, inward, in_and_out. |
| `shape_mesh` | object | no | The mesh of shape mesh, in metres in the emitter's own axes before its object's scale: particles start on its triangles (shape_style surface, Blender's FACE), inside it under one (volume, Blender's VOLUME, the default style) or at its corners (vertices), and leave along the normal there at speed, the normal stretched with the object as Blender's is. At most 4096 vertices and 1024 triangles. A Blender-style model recipe writes its emitter mesh's here. Needs game format 56. |
| `shape_partial` | number | no | How much of the shape is used. |
| `shape_style` | text | no | Inside the shape, on its surface, or at a mesh shape's corners (vertices, needs game format 56). One of volume, surface, vertices. |
| `size` | number or list of list of number | no | Size in metres over each particle's life: a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `speed` | number or 2 × number | no | Metres a second each is launched at: a number, or [least, most] for each particle to pick from. |
| `spread_angle` | number or 2 × number | no | Degrees from straight, [x, z] or one number for both, 0 to 180. |
| `squash` | number or list of list of number | no | Stretch; above 0 is taller and thinner over each particle's life: a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `start_delay` | number | no | Seconds before it starts particles (Blender's frame_start). Needs game format 51. |
| `tangent_phase` | number | no | Degrees around the normal of the sampled surface from its tangent basis, when launch_tangents does not supply a direction. Needs game format 107. |
| `tangent_speed` | number | no | Metres a second added in the tangent plane of the sampled surface at launch. Needs game format 107. |
| `texture` | text matching `^[A-Za-z0-9_-]{1,64}$` | no | A picture asset; a soft dot when left out. |
| `time_scale` | number | no | How fast its time runs; 0 frozen. |
| `trail_lifetime` | number | no | Seconds of its own path each particle draws behind it as a trail; 0 for none. |
| `trail_segments` | whole number from 1 | no | Straight pieces each particle trail is cut into, from 1 to 32. |
| `trail_transparency` | number or list of list of number | no | A particle trail's see-through on top of the particle's along it, from the particle (0) to its tail (1): a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `trail_width_scale` | number or list of list of number | no | A particle trail's width as a share of the particle's along it, from the particle (0) to its tail (1): a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `transparency` | number or list of list of number | no | See-through; 0 solid, 1 clear over each particle's life: a number, or up to 20 points [time, value, envelope?] with times from 0 to 1. |
| `turbulence_noise_scale` | number | no | How wide the swirls are, metres. |
| `turbulence_noise_speed` | 3 × number | no | How fast the swirls drift, metres a second. |
| `turbulence_noise_strength` | number | no | How hard swirling noise pushes, metres a second. |
| `velocity_inheritance` | number | no | How much of its object's movement each takes. |
| `velocity_random` | number | no | Metres a second each also gets in a random way of its own, picked as Blender's factor_random picks it (a point in a cube in the object's axes, made unit length). Needs game format 51. |
| `velocity_random_axes` | 3 × 3 × number | no | The box velocity_random's way is picked in: where its x, y and z go in the emitter's own axes, each as long as the box is stretched that way, before the way is made unit length; [[1,0,0],[0,1,0],[0,0,1]] is a plain cube. A Blender-style model recipe writes a stretched object's here. Needs game format 51. |
| `wind_affects_drag` | true or false | no | Whether drag pulls towards the world's global_wind. |
| `z_offset` | number | no | Metres drawn towards the camera. |
