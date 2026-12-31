---
title: "High-to-low baking"
description: "A detailed model can be too heavy to draw many times in a game."
part: "making-games"
slug: "making-games/high-to-low-baking"
order: 78
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# High-to-low baking

A detailed model can be too heavy to draw many times in a game. This guide shows the Blender-style way to make a light copy of it, unwrap its UVs and bake the detail into its textures. Read it when a model needs to look rich but run fast.

Use a high-to-low bake for a hero prop, carved rock, statue or skinned character. Use the `surfaces` guide for quick shape-aware procedural materials. Use trim sheets for a modular building kit that repeats the same boards, edges or masonry.

1. Make the detailed source at the game’s scale. Use subdivision, displacement, Multires, geometry nodes or `cashel.smooth` for the detail. Keep the low cage at the same origin.
2. Retopologise to keep the silhouette and moving joints. Apply a Decimate modifier for a static mesh, try `bpy.ops.object.quadriflow_remesh` for quads, or build a clean cage and Shrinkwrap it onto the source. Transfer weights to a skinned cage and check that each vertex follows the intended bones. Bake a skinned model in its bind pose, then play its clips to check the bake as it bends.
3. Apply the cage’s scale in Object Mode and run `report = cashel.auto_uv(cage, margin=0.004)`. Keep `stack=False` for baking and check `report["overlaps"]` and `report["worst_stretch"]`. For your own cuts, mark seams and run `bpy.ops.uv.unwrap(method="MINIMUM_STRETCH")` in Edit Mode. Leave room between islands for bake padding.
4. Set `scene.render.engine = "CYCLES"`. Select the source and cage, make the cage active, and give each of its materials an active Image Texture for each pass. Call `bpy.ops.object.bake(use_selected_to_active=True, type="NORMAL", ...)` and repeat for `AO`, `DIFFUSE` with `pass_filter={"COLOR"}`, or `ROUGHNESS`. Use a Non-Color image for normal, AO and roughness. Start with a low-resolution test and set `cage_extrusion`, `max_ray_distance` or `cage_object` to cover the source’s detail.
5. Connect the normal image through a Normal Map node. Connect the colour and roughness images to Base Color and Roughness. Use AO as a separate occlusion map where available or combine it into the colour intentionally. See `surfaces` for pairing baked maps with UV1 procedural detail. Remove the sculpt or export only the selected cage and its rig. Inspect the bake, then the model under game lights, including its joints in motion.

Read `references python/baked-stone-marker` for a static prop and `references python/baked-golem` for a skinned creature. If the bake reports a missing UV, unwrap the target. For a black or nearly flat result on a detailed source, check the selected objects and the ray distance at low resolution. When a static cage is near the triangle limit, reduce the cage before increasing the texture size.
