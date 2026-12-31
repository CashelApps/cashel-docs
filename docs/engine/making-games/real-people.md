---
title: "Real people"
description: "This guide makes a realistic person from who they are: their age, build, face, skin, hair and clothes, with proper hands and a face that can blink, talk and smile."
part: "making-games"
slug: "making-games/real-people"
order: 89
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Real people

This guide makes a realistic person from who they are: their age, build, face, skin, hair and clothes, with proper hands and a face that can blink, talk and smile. Read it before making any realistic man or woman, because a face or hand modelled from nothing tends to look like clay.

Real people: a realistic man or woman starts from the people maker, never from a face, hands or body you model yourself. `makePerson(settings, options)` from `cashel/model` in three.js, or `cashel.people.add(settings, name)` in Python, gives a dressed person with a true face, eyes, hands with every finger and nail, painted skin, clothes, shoes, and hair, brows, lashes and beard as strands, all on one skeleton with the standard bones. This is skill, not a cast: decide who this person is and set them so, and never carry one person's numbers to another.

1. Who they are: Before the first number, decide their age, their build, where their family comes from, what work and weather did to them and what they put on this morning, then set it. `gender` is 'woman', 'man' or 0 to 1 between; `age` is 10 to 90 years (folds and grey hair follow it); `height` in metres; `weight` and `muscle` go from -1 to 1, 0 the average; `proportions` 1 is a sculptor's ideal figure; `african`, `asian` and `european` are parts of any whole. `skin` is 0 (palest) to 1 (deepest) or a colour, with `freckles`, `blush` and `wrinkles` from 0 to 1, and `eyes` and `lips` are colours. A colour is '#rrggbb' or a plain name such as 'auburn', 'hazel' or 'navy'. Python takes the names as written here, three.js as `hair_length` or `hairLength`. A wrong name or number stops the run and names the setting.

2. A face of their own: The average face is nobody's. Give every person whose face is seen their own `seed` and at least six of these small shapes, some up and some down, from -1 to 1 with 0 the average. Head: `face_fat`, `face_oval`, `face_round`, `face_long`, `face_square`, `face_pear`, `face_heart`, `face_diamond`, `head_depth`, `head_width`, `head_height`, `forehead_forward`, `forehead_height`, `forehead_round`, `temples`, `brow_ridge`, `brow_angle`, `brow_height`, `double_chin`, `neck_width`, `neck_depth`. Eyes: `eye_bags`, `eye_fold_tilt`, `epicanthus`, `eye_fold_full`, `eye_fold_height`, `eye_open_inner`, `eye_open`, `eye_open_outer`, `eye_inner_width`, `eye_outer_width`, `eye_spacing`, `eye_height`, `eye_size`, `eye_inner_corner`, `eye_outer_corner`. Nose: `nose_height`, `nose_forward`, `nose_length`, `nose_width`, `nose_depth`, `nostril_width`, `nostril_flare`, `nostril_angle`, `nose_tip_width`, `nose_tip`, `nose_base`, `nose_bridge_width`, `nose_middle_width`, `nose_low_width`, `nose_curve`, `nose_bridge`, `nose_hump`, `nose_fullness`, `nose_septum`. Mouth: `mouth_width`, `mouth_forward`, `mouth_height`, `mouth_corners`, `upper_lip`, `upper_lip_full`, `upper_lip_width`, `lower_lip`, `lower_lip_full`, `lower_lip_width`, `cupids_bow`, `philtrum`, `smile_lines`, `dimples`. Ears: `ear_size`, `ear_length`, `ear_lobe`, `ear_out`, `ear_turn`, `ear_flap`, `ear_point`, `ear_round`. Jaw and cheeks: `jaw_drop`, `jaw_bones`, `underbite`, `chin_cleft`, `chin_forward`, `chin_width`, `chin_height`, `chin_point`, `cheek_full`, `cheekbones`, `cheek_hollow`, `cheek_height`. Body: `finger_length`, `finger_thickness`, `hand_size`, `foot_size`, `forearm_muscle`, `upper_arm_muscle`, `shoulder_muscle`, `thigh_muscle`, `calf_muscle`, `torso_width`, `torso_depth`, `torso_taper`, `waist_width`, `hip_width`. `uneven` (0 to 1) makes the two sides of the face differ, as every real one does a little, and `vary` (0 to 1) is how far the seed goes from the average.

3. Hair and beard: `hair_length` is metres on top, 0 bald and under 0.008 shaved close; `hair_sides` (0 shaved to 1) the sides beside the top; `hair_curl` 0 straight, 0.3 wavy, 0.6 curly, 1 tightly coiled; `hair_volume`, `fringe`, `hair_tied` (gathered at the back) and `hair_thin` (the hairline gone back) are 0 to 1; `hair_part` is -1 to 1 across the head. `hair_colour` is a colour and `hair_grey` how much has turned. `brows` and `lashes` go from 0 to 2, and `beard` from 0 through 0.3, stubble, to 1.

4. Clothes: `top_colour`, `bottoms_colour`, `shoes_colour` and `soles_colour`; `top_weave` and `bottoms_weave` take a cloth's weave ('plain', 'twill', 'canvas', 'knit' or 'velvet'), `top_pattern` and `bottoms_pattern` 'stripes', 'checks' or 'spots', with `top_pattern_colour`, `top_pattern_size` in metres and `top_thread`, how thick the threads are (and the same for `bottoms_`); `sleeves` end at 1 the elbow, 2 the wrist; `legs` at 1 the knee, 2 the ankle; `loose` and `boots` are 0 to 1. They're plain clothes to start from: model what makes this person theirs (a coat, an apron, a hat, a satchel, armour), skin it to the same skeleton or hang it from a bone, and cut it a little out from the shirt.

5. Faces, moves and hands: `expressions` true gives the face the standard shapes for blinking, talking and feeling, which the `character details` guide plays (the eyes look about without them); leave it out for a person never seen close. `game.speak` gives them words and moves the mouth. Three.js answers with `object` to add, `skeleton`, `height` and `strands`; Python with `rig`, `parts`, `height` and `strands`. The bones are `hips`, `spine`, `chest`, `neck`, `head` and, on either side, `leftUpperArm`, `leftLowerArm`, `leftHand`, `leftUpperLeg`, `leftLowerLeg` and `leftFoot`. Give the skeleton its moves with `makeMove` or `cashel.moves.add`, and something to hold with `makeHold` or `cashel.moves.hold`.

6. One base, many people: `sliders` names shapes of your own the finished person can still be turned towards, each with what it changes of the build and the small shapes, at most 16, with at most one that makes them younger and one older: a heavy one, an older one, a wide nose, a long jaw. A character description on this base, never the base itself in the game, then sets them in its `shapes`, with its `scales` and `colours`, and is a different person with no new model, clothes and hair still fitting (`guide` `customisable characters`). Each slider costs file and time, so a person who is only ever themselves needs none.

7. Detail and cost: `detail` is 'crowd' for many at once, 'game' for a game's own characters or 'close' for a face that fills the screen, and `picture` how wide the skin's picture is, up to 2048. A 'game' person takes about half a minute to make, 90,000 triangles, about 200,000 more in the hair close by, and a 15 MB file, 23 MB with `expressions` and 32 MB with a full beard too, close to the most a small computer opens; a 'crowd' one a few seconds, 26,000 triangles, 28,000 more in the hair, and 5 MB. Try faces at `picture` 512, in under half the time, and make the finished person at 2048. Give each person the player gets to know a model of their own, and fill a crowd from one base (6).

8. Styles: Use the maker for a realistic person and for a style whose people keep human proportions: `skin_detail` turns the pores and lines down to one smooth colour for a drawn look, under a `toon` game material. A cartoon, toon, low-poly, pixel or hand-drawn figure with a big head or simple hands, and any creature, robot or toy, has proportions no person has: build it from parts or clay instead, and never pass a real person off as one.

9. Checks: Give make_game_model the `close_ups` `head` and `leftHand` and look at both before keeping the person: do the eyes look ahead, does the hair sit on the head, would you know them again beside the last one you made? Put two people of the game side by side. If they could pass for twins, change the shapes, not only the colours.

Person recipe: A test of the calls for a person made from settings, as a three.js recipe; every call works. Not a person to copy or start from.

```js
// The shape of a real person: who they are decided first, then set in
// numbers, a face of their own from the small shapes, plain clothes from
// the maker and one thing modelled that makes them theirs, weighted to
// the same skeleton. Decide who your own person is; this is not somebody
// to copy.
// Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { autoWeights, makeMove, makePerson, seed, surface } from 'cashel/model';

export const params = {
	near: { value: true, label: 'Made for close views' },
};

// A net mender of sixty-odd: wiry, weathered, hair cut short by a friend,
// a jumper older than the boat.
const who = {
	gender: 'man', age: 63, height: 1.74, weight: -0.3, muscle: 0.2,
	skin: 0.24, freckles: 0.3, blush: 0.7, eyes: 'blue',
	hair_length: 0.045, hair_sides: 0.3, hair_curl: 0.25, hair_thin: 0.45, hair_grey: 0.8, beard: 0.45,
	top_colour: 'navy', top_weave: 'knit', top_thread: 3, sleeves: 1.9,
	bottoms_colour: 'charcoal', bottoms_weave: 'canvas', shoes_colour: 'dark brown', boots: 0.4,
};
// His face: a long jaw and a broken nose, deep-set eyes, ears that stand out.
const face = {
	face_long: 0.4, jaw_drop: 0.35, nose_hump: 0.5, nose_length: 0.35, brow_ridge: 0.4,
	eye_size: -0.3, eye_bags: 0.5, ear_out: 0.5, lower_lip_full: -0.4, cheek_hollow: 0.4, uneven: 0.7,
};

export default function build(p) {
	const made = makePerson({
		...who, ...face, seed: seed(),
		expressions: p.near, detail: p.near ? 'game' : 'crowd', picture: p.near ? 1024 : 512,
	}, { name: 'Mender' });
	const scene = new THREE.Group();
	scene.add(made.object);

	// His own thing: a scarf wound round the neck, a tube set just out from
	// the skin and weighted to the skeleton, so it turns with him.
	const neck = new THREE.Vector3().setFromMatrixPosition(made.skeleton.getBoneByName('neck').matrixWorld);
	const wind = Array.from({ length: 24 }, (_, i) => {
		const turn = (i / 24) * Math.PI * 2;
		return new THREE.Vector3(neck.x + 0.082 * Math.sin(turn), neck.y + 0.012 - 0.022 * Math.cos(turn), neck.z + 0.008 + 0.088 * Math.cos(turn));
	});
	const wool = surface('cloth', { colour: '#8a3b2c', weave: 'knit' });
	const scarf = new THREE.SkinnedMesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(wind, true), 48, 0.024, 10, true), wool);
	scarf.name = 'Scarf';
	scene.add(scarf);
	autoWeights(scarf, made.skeleton);
	scarf.bind(made.skeleton);

	return { scene, animations: [makeMove(made.skeleton, 'idle'), makeMove(made.skeleton, 'walk')] };
}
```
