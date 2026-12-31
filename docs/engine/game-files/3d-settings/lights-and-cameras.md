---
title: "Lights and cameras"
description: "Settings for lights, reflection probes, a look for one place, cameras, what hides in front of the player, and exposure."
part: "game-files"
slug: "game-files/3d-settings/lights-and-cameras"
order: 409
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lights and cameras

Settings for lights, reflection probes, a look for one place, cameras, what hides in front of the player, and exposure.

## Light

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `light` | Light | `choice none directional point spot rect_area hemisphere` | yes | Makes it a light, as in glTF and three.js: directional (like the sun) lights everything from one direction, point shines all round like a bulb, spot shines in a cone, rect_area glows from a rectangle like a window or a light panel, and hemisphere fills everything with soft light from a sky colour above and a ground colour below. Lights shine the way it faces (towards its -z); a hemisphere's sky is above it (its +y). |
| `light_colour` | Light colour | `colour` | `game.set_light` | The colour of its light; for a hemisphere light, the sky's colour. |
| `intensity` | Light brightness | `number 0.0 1000000.0` | `game.set_light`, `Part.Brightness` | In glTF's and three.js's units: lux for a directional light (midday sun is about 100,000, an overcast day about 10,000) or a hemisphere light (an overcast day's fill is about 10,000, a lit room about 300), candela for a point or spot (a household bulb is about 65, a car headlight about 20,000), and nits for a rect_area light (a bright window is about 5,000, a computer screen about 300). |
| `range` | Light range | `number 0.01 10000.0` | yes | How far a point, spot or rect_area light reaches, in metres. |
| `outer_cone_angle` | Spot width | `number 0.0 90.0` | yes | How wide a spot's beam is, in degrees from its centre to its edge (glTF's outerConeAngle, in degrees). |
| `inner_cone_angle` | Spot soft edge | `number 0.0 90.0` | yes | Where a spot's beam starts to fade, in degrees from its centre (glTF's innerConeAngle, in degrees). Smaller than the width gives a softer edge. |
| `width` | Light width | `number 0.01 1000.0` | yes | How wide a rect_area light's glowing rectangle is, in metres, along its x (three.js's width). It doesn't change the object's size. |
| `height` | Light height | `number 0.01 1000.0` | yes | How tall a rect_area light's glowing rectangle is, in metres, along its y (three.js's height). It doesn't change the object's size. |
| `ground_colour` | Ground colour | `colour` | yes | A hemisphere light's colour from below, the light the ground bounces up (three.js's groundColor). |
| `light_size` | Light size | `number 0.0 10.0` | yes | How big the light's glowing part is, which softens its shadows like a real light's: sharp where a caster meets the ground and wider the further the shadow falls from it, as a tree's shadow is crisp at the trunk and soft at the top. On a directional light, how wide the sun's disc looks in degrees across: the real sun is 0.53, a hazy or larger sun 1 to 3. On a point light, spotlight or rect_area light, how wide its bulb, lamp shade or panel is in metres: a bare bulb 0.05, a paper lantern 0.3. 0, the default, keeps one even, narrow softening at every distance, for crisp cartoon, low-poly and pixel-art shadows. Drawn on the full look, on computers and in WebGPU browsers (a lamp's on computers, where lamps cast shadows), never on Low or WebGL2; it costs a little more than the narrow softening. |
| `shadow_min_caster_texels` | Smallest shadow caster | `number 0.0 64.0` | yes | On a directional light: how small something can be and still cast a sun shadow, counted in dots of that shadow across. 1 unless set, which drops only what is too small to show in it; 0 keeps every caster (for gravel or small voxel pieces whose shadows join up); 4 or 16 drop bigger things, more of them far from the camera, and save time in busy scenes where small bits need no shadow. |

## Reflection probes

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `reflection_probe` | Reflection probe | `bool` | yes | Makes it a reflection probe, as in Unity and Godot: shiny surfaces inside its box reflect the world as seen from its position, instead of the sky. Its box is its size and turn in metres (its scale and rotation), like Unreal's box capture: a room's probe sits in the middle of the room and is scaled to its walls. Its picture is taken from that middle, so keep the point clear of objects (a probe inside a ball sees only the ball). Give it no shape, so it draws nothing. Moving things, characters and see-through surfaces aren't in its picture, and it is taken again by itself when the light or the still objects in it change. |
| `box_projection` | Bend to the box | `bool` | yes | On a reflection probe: bends reflections to meet the box's walls, so a room's floor reflects its walls where they are rather than as if far away (Unity's and Godot's box projection). On unless set; turn it off for an open space whose box is only where the probe applies. |
| `blend_distance` | Blend distance | `number 0.0 1000.0` | yes | How far past its edge, in metres, it fades out, as Unity's blend distance. On a reflection probe: how far outside its box its reflections fade into the next probe's or the sky's, 1 unless set and at most 100. On a look area: how far outside its shape its look fades in, 3 unless set; a cave mouth wants 5 to 10, a valley 50 or more, and 0 changes the picture all at once, which makes people queasy when the change is strong. |
| `interior` | Indoors | `bool` | yes | On a reflection probe: true for a closed room, so its picture shows no sky and the sky doesn't fill in where it fades out (Godot's interior). Off unless set. |

## Look areas

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `look_area` | Look area | `choice none box sphere hull hulls everywhere` | no | Gives one place a look of its own, as Unreal's post process volume and Unity's local volume do: a cave dark and cold, a swamp thick with green fog, a boss's room red. While the camera is inside, the look settings this object sets take over from the world's, the camera's and a script's, and fade in over blend_distance as the camera nears it, each player seeing the places they are in. Set on it any of the world's own, by the same names: its fog (fog_colour, fog_near, fog_far, fog_density and the rest), its haze (turbidity and the rest), exposure, the auto_exposure numbers, its grading (contrast, saturation, tint_colour, white_balance, lift, gamma, gain, a lut picture), bloom, ambient occlusion, vignette, lens and depth of field. Only those it sets change, and fog_density 0 with no fog_near or fog_far clears the fog. The shape: box or sphere, as big as the object's own shape or model, or 1 metre before scale when it has neither; hull, its model wrapped whole, so the inside of a cave or a building counts; hulls, its model followed closely with a few pieces; everywhere, the whole scene, to fade in with look_area_weight; none, the default, is no area. It works whether or not the object is visible, and moves with it. Only the picture changes, never what happens in the game. |
| `look_area_priority` | Look area priority | `number -1000.0 1000.0` | `game.set_look_area` | On a look area: which one wins where two overlap, as Unity's and Unreal's priority. The higher is laid over the lower, by how far inside each the camera is, so a small room's area takes 1 inside a building's 0. Of two alike, the one later in the scene's list wins. 0 unless set. |
| `look_area_weight` | Look area strength | `number 0.0 1.0` | `game.set_look_area` | On a look area: how much of its look shows in the middle of it, from 0 (none, the area is off) to 1 (all of it), as Unity's weight. 1 unless set. |
| `sees_look_areas` | Look areas change it | `bool` | yes | On a camera: whether look areas change what it sees. On unless set; turn it off for a map, a menu or a security camera that should keep the world's look wherever it stands. |

## Camera

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `camera` | Camera | `bool` | no | The game is seen from here, looking the way it faces (towards its -z). |
| `fov` | Field of view | `number 1.0 179.0` | `game.set_camera_field_of_view`, `Camera.FieldOfView` | How much the camera sees from top to bottom, in degrees. 60 is usual; lower zooms in. A player's own field of view setting widens or narrows it unless the world's `player_fov` is false. |
| `near` | Nearest drawn | `number 0.001 1000.0` | yes | The closest the camera draws anything, in metres. |
| `far` | Furthest drawn | `number 0.1 1000000.0` | yes | The furthest the camera draws anything, in metres. Fog on the sky is worked out as if the horizon were this far away. |
| `camera_type` | Camera type | `choice perspective orthographic` | `game.set_camera_type`, `Camera.CameraType` | How the camera sees, as glTF names it: perspective, the default, makes far things smaller, as eyes do; orthographic keeps everything the same size however far away, as isometric, strategy and 3D pixel-art games do, and sees ymag metres above and below the middle of the picture. With the art sheet's pixel size, an orthographic camera keeps pixel art from shimmering as it moves. |

## Player visibility

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `cutaway_inside` | Take roofs off inside | `bool` | yes | On the camera or the world: whether the roof, the floors above and the walls nearest the camera stop being drawn while the player is inside a building, a room or a cabin, and come back as they leave, so a camera looking from outside (third-person, top-down, angled) never loses the player indoors. Inside means something drawn is over the player's head. A building made of its own objects loses each object above the player's head; a single model loses the parts named in cutaway_parts and the parts between the camera and the player. Their shadows stay, so the room is lit the same. Only the screen of the player the camera shows changes; the game is the same. False unless set; the camera's own setting wins over the world's. |
| `fade_in_way` | Fade what is in the way | `bool` | yes | On the camera or the world: whether anything between the camera and the player, such as a tree, a pillar or a wall the camera can't pull in past, fades to in_way_opacity while it hides them and comes back once it doesn't, in every art style. Characters, the ground and floors never fade. Their shadows stay. Drawing only, for the screen of the player the camera shows. False unless set; the camera's own setting wins over the world's. |
| `in_way_opacity` | Faded opacity | `number 0.0 1.0` | yes | How much of a thing in the way still shows while fade_in_way fades it, from 0, gone, to 1, not faded. 0.25 unless set. |
| `fade_player_within` | Fade the player within | `number 0.0 5.0` | yes | On the camera or the world: the player's own model, and what they hold, fades out as the camera comes nearer to their head than this many metres, and is gone at half of it, so a camera pushed close by a wall does not fill the picture with the back of their head. 0 or unset never fades them. Drawing only: the game plays the same. |
| `cutaway_parts` | Cutaway part names | `text 512` | yes | The part names cutaway_inside takes off a model while the player is inside it, comma-separated, such as roof, attic, wall_front: a part named so, or starting with one of them and then _, -, ., a space or a digit, goes with everything it holds. Name a model's parts to match, as its cutaway names do. roof, ceiling, attic, upper_floor, cutaway unless set. |

## Orthographic view

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `ymag` | Orthographic height | `number 0.01 100000.0` | yes | How much an orthographic camera sees: metres from the middle of the picture to its top edge, as glTF's ymag, 5 unless set. The width follows the window's shape; lower zooms in. Does nothing for a perspective camera. |

## Exposure

| Key | Name | Kind | In play | Meaning |
|---|---|---|---|---|
| `exposure` | Exposure | `number -6.0 20.0` | `Lighting.ExposureCompensation` | How the camera takes in light (EV100): about 15 for bright sun, 12 for overcast, 7 indoors. Used when automatic exposure is off. |
| `auto_exposure` | Automatic exposure | `bool` | yes | Whether the camera adjusts to the light, as eyes do. |
| `auto_exposure_min` | Darkest automatic exposure | `number -6.0 20.0` | yes | The darkest place automatic exposure fully adjusts to, in EV100 (-6 to 20): about 7 indoors, 2 by candlelight. Anywhere darker stays dark. On the world or a camera. |
| `auto_exposure_max` | Brightest automatic exposure | `number -6.0 20.0` | yes | The brightest place automatic exposure fully adjusts to, in EV100 (-6 to 20): about 15 in sun. Anywhere brighter stays bright. On the world or a camera. |
| `auto_exposure_speed` | Automatic exposure speed | `number 0.1 20.0` | yes | How fast automatic exposure adjusts, in stops a second, from 0.1 to 20 (3 normally). Into darker places it takes three times as long, as eyes do. On the world or a camera. |
| `auto_exposure_dark_follow` | Night stays dark | `number 0.0 1.0` | yes | How much of a dark place's darkness automatic exposure leaves in the picture, from 0 (none: every place comes out equally bright) to 1 (all of it below a lit room's brightness). Under a full moon 0.25 gives a night that is dark but readable and 0.5 one nearly black, for horror. On the world or a camera. |
| `auto_exposure_keep_white` | White stays white | `bool` | yes | Whether automatic exposure, in daylight, is held so that snow, cloud tops and white walls stay white, where it would otherwise darken them to grey. Off unless set. On the world or a camera. |
| `metering_mode` | Metering | `choice centre_weighted average spot` | yes | Which part of the picture automatic exposure measures: all of it with the middle counting most, all of it evenly, or only the middle. On the world or a camera. |
