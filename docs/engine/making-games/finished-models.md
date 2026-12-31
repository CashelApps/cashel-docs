---
title: "Finished models"
description: "Characters, creatures and vehicles all keep the same names, sizes and fixing points, so a walk, a coat or a tow bar made for one fits another."
part: "making-games"
slug: "making-games/finished-models"
order: 184
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Finished models

Characters, creatures and vehicles all keep the same names, sizes and fixing points, so a walk, a coat or a tow bar made for one fits another. This guide lists them and explains what the check on a finished model says. Read it before making a person, an animal or a car, or when a model gets a warning.

Finished models: the names, sizes, points and clips every character, creature and vehicle keeps, so a clip, a coat, a hat, a hand or a tow bar made for one fits another. They are the same in three.js and Python, and in every style. make_game_model checks a model against them, and so do an import and import_game_library_model.

Nothing here refuses a model. A warning names each piece that is wrong or missing and how to put it right. What a simple model does without comes apart from the warnings, as next steps: a blocky person in no clothes and a plain car with nothing inside are complete, and keep the places more is added to later. Never hold one back for its next steps.

1. Any of them. Sizes are real metres, not centimetres: a grown person about 1.7 m tall, a car about 4.5 m long, a cartoon's own size. It stands on the ground with its top up: Y up in three.js, Z up in Python. It faces +Z in three.js and -Y in Python, its left side at +X in both. A point is an empty, named and turned the way a thing hung on it faces, with nothing drawn on it: `new THREE.Group()` in three.js, `bpy.data.objects.new('hat', None)` in Python, under the bone or part it moves with.

2. A person. Every body has `hips`, `spine`, `head` and, left and right, `leftUpperArm`, `leftLowerArm`, `leftHand`, `leftUpperLeg`, `leftLowerLeg` and `leftFoot`. Better ones add `chest`, `neck`, `leftShoulder`, `leftToes`, `jaw`, `leftEye` and fingers. These are VRM's names; Mixamo's (`mixamorig:LeftUpLeg`), Blender's (`thigh.L`, `upper_arm.L`), Rigify's (`DEF-thigh.L`) and Unreal's (`thigh_l`, `calf_l`) are found too, so never rename a rig that has them. A robot or a blocky person made of parts names its parts the same way. Rest it standing in an A pose, its arms straight and held out and down, its legs straight; its clips do the posing. Its clips are `idle`, `walk`, `run`, `jump` and `fall`, each a line with the move maker (the `player characters` guide). What it holds and wears hangs on the points `rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight` and `hat`, which the engine fills in from the bones: mark one yourself only to move it, such as a hat above horns. An animal with no hands has `mouth` instead of grips.

3. An animal or a creature is chains of bones, each from the body outwards. `root` holds them all; then `spine` bones, `neck`, `head` and `jaw`; `tail` bones; and three bones a leg from its shoulder or pelvis down: `thigh.L`, `shin.L` and `foot.L` for a back leg, `front_thigh.L`, `front_shin.L` and `front_foot.L` for a front one, `.R` on the right (`thigh_L` and `thigh_R` in three.js, whose tracks keep dots for themselves). Write these for one you make; an animal rigged elsewhere keeps its own common spelling, `paw` and `hoof` among them. Never name front legs as arms, or it walks on its back ones alone. More legs, wings or fins are more chains of the same kind: `middle_thigh.L`, `wing.L`, `fin.L`. Its clips are `idle`, `walk` and `run`, with an `attack` for one that bites.

4. A vehicle. Its body and each wheel are separate models or separate parts, never one mesh, and each wheel's axle runs left to right through its origin. Name the wheels for their places (`wheel_front_left`). `door_left`, `door_right`, `bonnet`, `boot` and each control (`steering`, `gear`, `brake_pedal`) are parts of their own, turning about their origins: put the origin on the hinge, or in the middle of the part's box, from which a game works out the hinge, and never outside the part. Its seats are parts or points named `seat_driver` and `seat_passenger`. A wheel on its hub, or a door on its pins, fits by a mate (the `parts that fit` guide).

Places to add to later. Even the simplest vehicle marks a point where each thing it hasn't yet would go: `seat_driver` and `seat_passenger` at the riders' hips behind the glass, `hub_front_left` for a wheel it comes without, `suspension_front_left` at each wheel, `exhaust` facing out of the pipe (`exhaust_left` and `exhaust_right` for two), `roof_mount`, `tow_mount`, `bonnet_mount` and `boot_mount`. Leave out what it has no use for: a boat has no tow bar, an electric car no exhaust.

5. Reading the check. Worth putting right: `missing_bones`, `misnamed_bones`, `not_upright`, `rest_pose`, `misnamed_clips`, `misnamed_points`, `off_its_axle`, `off_its_hinge`, `unpaired_part` and `wrong_scale`. Each lists every piece and its fix, so mend them in one make. Leave one that is meant, such as a statue that sits or an alien on three legs, and say so in one line. `bones_matched_by_shape` is a guess for a rig whose names say nothing (`Bone.014`): see that it is right, then rename the bones as it says. Next steps, for when the game wants more: `missing_clips`, `missing_points`, `could_be_added`, and `empty_cabin` on a body with no seat yet. Offer the person one that suits their game; don't add them all unasked.
