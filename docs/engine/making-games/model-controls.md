---
title: "Model controls"
description: "A made model comes with controls: what the builder can change about it afterwards, such as its colour, its height, a lid or which roof it has."
part: "making-games"
slug: "making-games/model-controls"
order: 88
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Model controls

A made model comes with controls: what the builder can change about it afterwards, such as its colour, its height, a lid or which roof it has. This guide says what to offer, which changes show at once and which make the model again, and what words to give each one. Read it before writing a model recipe.

Model controls: a recipe starts with a table of what a person can change about the finished model. With a good one, 'make it taller', 'take the lid off' and 'paint it blue' are each a moment's work on the model they already have, never a new model. Give every model recipe you write in the Studio a table. A model made outside the Studio needs no recipe or controls. When the person updates it in its original tool, bring in the new file. This is skill, not a list to fill in: decide what this person will want to change about this thing, and offer that.

1. What to offer: Before the recipe, think of what someone looking at this thing would ask for next: taller, fatter, older, another colour, no handle, a different roof. Each is a control. A prop has 6 to 12, a building or a vehicle often more, and a plain rock may only have its size and its colour. Leave out what nobody asks for, such as a bevel's width, and give every number a range whose two ends still make a good model.

2. Where it goes: In three.js, `export const params` holds an entry for each control. In Python, `p = cashel.controls(table)` near the top takes a dictionary with the same fields. `cashel.slider` still offers one number or switch where the script uses it, and joins the same list. A recipe has at most 64 controls.

3. Four kinds, told by the starting `value`: a number, with its `min` and `max` (for a count, whole ones, and in three.js a `step` of 1, with the value rounded where it's read); a switch, true or false; a colour, written '#rrggbb'; and a choice, one of the names in its `choices`. A choice can have up to 12 options.

4. Live or made: A control bound by name to something in the finished model is live: a colour to its `materials`, a switch or a choice's option to its `parts`, a number to a `shape`. The person sees a live change at once, and the recipe isn't run again. Any other control is made: the recipe reads it, as `p.height`, and a change makes the model again. Bind whatever the next rule lets you.

5. Which to use: A colour is always bound to materials. A piece that is only for show (a lid, a flag, a chimney) is a switch bound to parts, and alternatives (a flat, gable or hip roof) are a choice whose options name their parts. A piece a player walks on, bumps into or stands in is a made switch or choice, so what is solid follows what is seen. A soft proportion (a belly, a lean, a taper) is a number bound to a shape (a morph target in three.js or a shape key in Python). Allow at most 64 shapes per mesh part. A count, or a size that changes what is built (storeys, legs, a length), is a made number.

6. Build all of it: The recipe makes every bound piece and every alternative, each in its place and all visible, whatever the values are, and the Studio leaves out what isn't chosen. So never hide a bound part, build it inside an `if` or read a live control's value, which stops the run. Where a shape swells one part, give the bands, straps and trim on it the same shape by the same name, or they sink in. Use the names in the finished file. If a name matches nothing, the check fails and suggests similar names when it can.

7. Colour over a picture: A colour control's value covers its whole material, so whatever should keep its own colour (iron bands, glass, trim) wears another one. A surface from the `surfaces` guide on that material is drawn white for you and takes the colour. Draw a picture of your own for it in white and greys too, or the colour is laid on twice and comes out dark.

8. Words people say: `label` is what they read beside the control, and `group` the heading it sits under (Shape, Pieces, Look). `words` are other names for it: a lid is a cover, a tap is a spout. `more` and `less` are what they'd say for each way: fatter and slimmer, taller and shorter. An option has a `label` and `words` too. Give every control its label and words, in the language this person writes in: they are how a request finds the right control.

9. Styles: Every style has its own things to change. Realistic models offer wear, age and the paints such a thing really has. Cartoon and toon models offer squash, lean, big and small features and bright flat colours. Low-poly models offer how many sides a round part has, as a made count, and one colour a material. Pixel-art models offer blocky alternatives and colours from the game's palette. Hand-drawn models offer how much the outline wobbles and the wash of colour inside it.

10. Checks: `make_game_model` lists the controls and their values. Its pictures show up to 6 made controls. Look for both ends of a number, a switch off and on, or up to 8 options per choice. Check any missing options yourself. The shortest and tallest versions must both stand up, with no part floating or poking through. To change one object or all like it in a game, use `set_model_controls`. In a model project, call `make_game_model` again with the same `asset` and only the new `values`. When a person asks for a change no control has, edit the recipe and add the control, so the next one is quick.

Controls recipe: A test of the calls for a model's table of controls, as a three.js recipe; every call works. Not a model to copy or start from.

```js
// The shape of a table of controls: what a person may want to change about
// one small thing, a barrel on a stand, with each kind of control. Choose
// the controls for the model asked for; this is not a barrel to copy.
// Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';
import { randomBetween } from 'cashel/model';

export const params = {
	// Made: build(p) reads these, and a new value makes the model again.
	legs: { value: 4, min: 3, max: 6, step: 1, label: 'Legs', group: 'Shape',
		words: ['feet', 'posts'], more: ['more legs'], less: ['fewer legs'] },
	height: { value: 1, min: 0.6, max: 1.6, label: 'Barrel height', group: 'Shape',
		words: ['size', 'depth'], more: ['taller', 'deeper'], less: ['shorter', 'smaller'] },
	step: { value: true, label: 'Step', group: 'Pieces', words: ['foothold', 'block'] }, // a player stands on it
	// Live: each is bound by name to what the finished model holds, so a new
	// value shows at once. build(p) makes it all and never reads one.
	belly: { value: 0.4, min: 0, max: 1, shape: 'belly', label: 'Belly', group: 'Shape',
		words: ['bulge', 'curve'], more: ['fatter', 'rounder'], less: ['slimmer', 'straighter'] },
	lid: { value: true, parts: ['lid'], label: 'Lid', group: 'Pieces', words: ['cover', 'top'] },
	tap: { value: 'brass', label: 'Tap', group: 'Pieces', words: ['spout', 'plug'], choices: {
		brass: { parts: ['tap_brass', 'tap_handle'], label: 'Brass tap' },
		peg: { parts: ['tap_peg'], label: 'Wooden peg', words: ['cork', 'bung'] },
	} },
	paint: { value: '#3f6b57', materials: ['coat'], label: 'Paint', group: 'Look', words: ['colour', 'staves'] },
};

const STAND = 0.5; // the stand's top
const WALL = 0.03; // how thick the staves are

// The barrel's radius at t of its height, from 0 at its foot to 1 at its rim.
const radius = (t, belly) => 0.3 + 0.1 * belly * Math.sin(Math.PI * t);

// A shape turned round the middle, which the `belly` shape swells: the same
// points in the same order for both, so one can move into the other.
function swelling(profile) {
	const turned = (belly) => new THREE.LatheGeometry(profile(belly).map(([x, y]) => new THREE.Vector2(x, y)), 32);
	const straight = turned(0), full = turned(1);
	straight.morphAttributes.position = [full.attributes.position];
	straight.morphAttributes.normal = [full.attributes.normal];
	return straight;
}

export default function build(p) {
	const scene = new THREE.Group();
	const standard = (name, color, roughness, metalness = 0) => new THREE.MeshStandardMaterial({ name, color, roughness, metalness });
	const coat = standard('coat', params.paint.value, 0.7), wood = standard('wood', '#8a6a48', 0.85);
	const hoop = standard('hoop', '#4a4c50', 0.5, 1), brass = standard('brass', '#b08d3f', 0.35, 1);
	const add = (name, geometry, material) => {
		const part = new THREE.Mesh(geometry, material);
		part.name = name;
		scene.add(part);
		return part;
	};

	// The stand: a round top on as many legs as asked for, none quite straight.
	const stand = [new THREE.CylinderGeometry(0.4, 0.4, 0.06, 32).translate(0, STAND - 0.03, 0)];
	const legs = Math.round(p.legs);
	for (let i = 0; i < legs; i++) {
		const leg = new THREE.BoxGeometry(0.08, STAND - 0.06, 0.08).translate(0, (STAND - 0.06) / 2, 0);
		stand.push(leg.rotateY(randomBetween(-0.2, 0.2)).translate(0, 0, -0.32).rotateY(((i + 0.5) / legs) * 2 * Math.PI));
	}
	add('stand', mergeGeometries(stand), wood);
	if (p.step) add('step', new THREE.BoxGeometry(0.5, 0.22, 0.3).translate(0, 0.11, 0.62), wood);

	// The barrel: up its outside, over the rim and down its inside, so it is
	// a real vessel when the lid is off. Its hoops swell with it.
	const H = p.height, rings = Array.from({ length: 13 }, (_, i) => i / 12);
	const barrel = add('barrel', swelling((belly) => [
		[0, 0], ...rings.map((t) => [radius(t, belly), H * t]),
		...[...rings].reverse().map((t) => [radius(t, belly) - WALL, Math.max(H * t, 0.05)]), [0, 0.05],
	]), coat);
	const band = (t) => swelling((belly) => [[-0.01, -0.03], [0.012, -0.03], [0.012, 0.03], [-0.01, 0.03], [-0.01, -0.03]]
		.map(([x, y]) => [radius(t + y / H, belly) + x, H * t + y]));
	const hoops = add('hoops', mergeGeometries([0.12, 0.35, 0.65, 0.88].map(band)), hoop);
	for (const part of [barrel, hoops]) {
		part.position.y = STAND;
		part.geometry.morphAttributes.position[0].name = 'belly';
		part.updateMorphTargets(); // the file names the shape
	}

	// The show pieces, every one of them there and visible.
	const round = (r, length) => new THREE.CylinderGeometry(r, r, length, 16);
	const out = STAND + 0.2 * H; // where the tap stands out of the barrel
	add('lid', mergeGeometries([round(0.32, 0.04).translate(0, 0.02, 0), round(0.04, 0.08).translate(0, 0.08, 0)]), wood).position.y = STAND + H;
	add('tap_brass', mergeGeometries([
		round(0.025, 0.24).rotateX(Math.PI / 2).translate(0, 0, 0.4), round(0.02, 0.08).translate(0, -0.03, 0.51),
	]), brass).position.y = out;
	add('tap_handle', new THREE.BoxGeometry(0.1, 0.02, 0.02).translate(0, 0.035, 0.46), brass).position.y = out;
	add('tap_peg', new THREE.CylinderGeometry(0.03, 0.02, 0.2, 12).rotateX(Math.PI / 2).translate(0, 0, 0.38), wood).position.y = out;

	return { scene, cutaway: ['lid'] };
}
```
