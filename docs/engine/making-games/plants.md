---
title: "Plants"
description: "This guide makes trees and plants in model code, in any art style."
part: "making-games"
slug: "making-games/plants"
order: 75
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Plants

This guide makes trees and plants in model code, in any art style. Read it before making a forest, a garden or any plant.

Growing plants: make a tree, bush, palm, fern, grass or reed the way it grows, from a few numbers and a seed, never as shapes placed by hand. A lawn, meadow, crop field or reed bed across a game's terrain is its ground cover, not models: read `guide` `ground cover` for it. This is skill, not a plant: choose every number for the plant asked for and its game, and never carry one plant's numbers to another.

1. Grow it with the engine's grower: `growBranches` from `cashel/model` in three.js, `cashel.branches.grow` in Python, which grow the very same shape from the same settings and seed. It grows roots, antlers, coral, cracks, lightning and rivers too.

2. The kind as levels, one per order of branching, the trunk first: how many children each carries, where along its parent, how far they lean, how long they grow against it, how they bend, their pull toward the light (`upturn`; below zero droops, as a willow's does) and a seeded `gnarl` in degrees (2 to 6 straight, 10 to 30 gnarled). A level with a `crown` fills that outline instead, within its `around` metres of the limbs for lumps. Grow each kind's own habit: an oak's crown stands clear of the ground on heavy limbs that run out near level, then climb (`heavy` 0.6 to 0.8, `outward` 0.3 to 0.5), never a dome on the ground like a bush. Grown twigs take `uneven` (0.5 to 0.8) and `light` (0.6 to 0.9). Grass and reeds have no wood: clumps of blade cards. Its life shapes it: `age` (under 1 with `slender` 1 a sapling, 2 old), `site` (`wind`, `shade`, `crowd`, `damage`), and roots that `hug` the `land`'s heights. A person's sketch goes in as a level's `paths`. Take its seed from the run's seeded numbers (`random` from `cashel/model`, or Python's `random`, seeded for you), never the clock. Its `tips` list every twig's end, for fruit, flowers or nests.

3. Wood: its `wood` part makes closed tubes that never twist and join smoothly, `sides` round the thickest and fewer on thinner, with `flare` and `lobes` (about 6 `sides` a lobe, or spikes) for a buttressed foot and `bumps` for knotty bark. Dress it in the `bark` surface: `relief` says how it breaks up (furrowed, ridged, plated, smooth or stringy), with `plateSize`, `lenticels` and `peel`. Its `along` attribute runs from the foot to the farthest tip, for a colour ramp. Stand roots on a model's own rock with `RayTree` casts (Python's `BVHTree`); lay moss on bark with `shrinkwrap` in `'OUTSIDE_SURFACE'` mode (Python's `SHRINKWRAP`).

4. Leaves: draw the plant's own with `makeLeaves` from `cashel/model` (Python's `cashel.branches.leaves`), never one blob for every plant: one leaf's `width`, `tip`, `lobes`, `fingers`, `teeth` or `leaflets` and its `colour`, then `nodes`, `turn` and `sides` for a whole shoot on each card, in the game's style. It gives the `material` (cut out, lit through, normals kept) and `cards` to spread into the grower's `leaves` part. A tree wears shoots, a card or two a tip; a plant seen close wears single leaves laid along its twigs by `spacing`, `whorl` and `turn`. `soft` bends the cards' normals out, so a crown lights as one mass, or as lumps with `clusters` (try 24). Shadows follow the picture, so a crown's shade is dappled. `material.userData.edgeFade` (`edge_fade` in Python or a game material; try 8°) fades edge-on cards out. A leaf material of your own needs the same: a two-sided cut-out, never see-through blending (`alphaTest`; in Python `blend_method` `'CLIP'`); light through it by `KHR_materials_diffuse_transmission` (`material.userData.diffuseTransmission`; in Python a Translucent BSDF mixed into the Principled BSDF; a game material's `diffuse_transmission`); and kept normals (`userData.keepNormals`, `keep_normals`).

5. Wind and sway: The engine bends a plant from its model's foot over its height (`wind_root` and `wind_height`, in model metres, only for one bending from higher up). Its object's `wind_sway` is metres of bend at the top for each metre a second of wind, from 0 to 0.1; a world's breeze is 2 m/s unless its `global_wind` is set, so 0.05 moves a tree's top about 0.1 m. `wind_flutter`, metres from 0 to 1, adds a small ripple. A grown plant's limbs, boughs and leaves also move by themselves in it, each in its own time, by the grower's `swing`: 1 unless set, less for a stiff kind, up to 2 for a loose one, 0 to lean as one piece. It needs no bones and costs little, so a forest can have it; a plant made any other way only bends. `sway` makes bones instead (`strength` about 6 degrees) and a looping clip named sway for the object's `animation`. Set `wind_spring` (0 to 1) to the grass's `cover_look` `spring`: gusts then bend trees late and swinging past, as the field. Where a third-person camera can be pushed into bushes, ferns or reeds, set the plant's `clear_camera`, up to 1: its parts near the lens lean out of its way, never on trunks.

6. Colour, budgets and styles: Darken and cool each clump's middle and the creases between clumps or blobs by the larger of `inside` and `between`, as corner colours multiplied into the base colour (`vertexColors` in three.js; in Python the leaves' `shade`, or a Color Attribute node), and vary each card's hue a little.

7. Budgets and detail. A plant near the camera takes a few thousand to about twenty thousand triangles; each tree of a forest a few hundred to a few thousand. `mostTriangles` (`most_triangles` in Python) holds it to its budget by leaving out some leaves and twigs, and its `notes` say what changed. Give a three.js recipe a `detail` control; a Python script sets its detail at the top and makes a far version as a model of its own `from` the near one, with `recipe_edits` setting that line.

8. Every style is first-class, from the same growth. Realistic plants keep true sizes and branching, many cards, and leaf and bark pictures with real colour and wear. Cartoon and toon crowns are closed blobs (leaves of kind `blobs`) drawn by a `toon` game material and the world's `outline`, which rings only solid, one-sided pieces, never cards. Low-poly plants take `facets` on the wood and the blobs, with few sides. Pixel-art plants come from its `draw` part, a flat picture of the same skeleton as fields, or small, chunky shapes wearing tiny pictures, drawn with nearest filtering. Hand-drawn plants wear painted cards with their lines in the picture, or ink the drawing's fields.

Pushed, never plain: a cartoon, toon, toy or low-poly piece is the real thing pushed, never a plain blockout. Before the recipe, say in a few lines the three to six traits that make it itself (its outline, its proportions, the shape that tells it apart) and how the style pushes each; ask only when one is unclear. Make thin parts two to three times thicker and half as many, push out what juts out, mark edges with one straight chamfer, not a rounding, make the one thing that tells its story a quarter bigger, and keep the shape that names it, dropping the thin noise round it. Low poly is not empty: its detail is a few chunky things that read. Make it crooked on purpose: a long wall, trunk or body bends once near its middle, a roof sags with its ends lifted, small parts turn a degree or two, and the whole piece leans a little. No two in one street, wood or car park match. make_game_model's findings name what still reads plain and what to change.

References and example code: For finished, detailed plants made with these tools, read `guide` `references` and the nearest one there: learn how it is built, never copy it. Then make the model and read make_game_model's findings: they name pieces that float, cards facing one way, faces lying on one another and solids clashing, each with its part.

Growth recipe: A test of the calls for a plant's growth, as a three.js recipe; every call works. Not a plant to copy or start from.

```js
// The shape of a growth recipe: a plant's kind as levels for the engine's
// grower, its seed from the run's, its wood, its own leaves and detail.
// Choose every number for the plant asked for; this is not a plant to copy.
// Metres, Y up, standing on y = 0.
import * as THREE from 'three';
import { growBranches, makeLeaves, random, surface } from 'cashel/model';

export const params = {
	height: { value: 4, min: 1, max: 12, label: 'Height (m)' },
	detail: { value: 2, min: 0, max: 2, step: 1, label: 'Detail' },
};

// The kind of plant as levels, the trunk first, sized to `h` metres: the
// grower reads only these. Above the trunk, lengths are shares of the
// parent's; `upturn` is the pull toward the light (below 0 droops).
function kind(h, d) {
	return {
		seed: Math.floor(random() * 1e9), // the run's seed, never the clock
		radius: 0.03 * h,
		tip: 0.0025 * h,
		pipe: 2.5,
		levels: [
			{ length: 0.4 * h, angle: 3, steps: [3, 4, 6][d], gnarl: 6 }, // the trunk
			{ count: 5, from: 0.5, angle: 40, length: 0.75, vary: 0.2, steps: [2, 3, 4][d], upturn: 30, gnarl: 10 },
			{ count: 4, from: 0.3, angle: 50, length: 0.55, vary: 0.25, steps: [1, 2, 3][d], upturn: 15, gnarl: 14 },
			// the twigs: `uneven` varies their spacing, lengths and angles and lets
			// some buds die; `light` grows them long in the open, short in the shade
			{ count: 4, from: 0.4, angle: 45, length: 0.45, steps: 2, gnarl: 18, uneven: 0.6, light: 0.7 },
		],
	};
}

// The plant's own leaf, and how leaves sit along a shoot: the engine draws a
// shoot on each card from these, in the game's art style, and says what its
// cards need to wear it (`cards`).
function foliage() {
	return makeLeaves({
		color: 0x4f7a2c, width: 0.5, tip: 0.6, teeth: 14, toothDepth: 0.2, // one leaf: its outline
		nodes: 7, turn: 180, sides: 2, length: 0.34, // the shoot: leaves on two sides in turn, two side shoots
	}, 'leaf');
}

export default function build(p) {
	const d = p.detail, h = p.height, leaf = foliage();
	const grown = growBranches(kind(h, d), {
		// Tubes that join smoothly, a buttressed foot, fewer sides when far.
		wood: { sides: [5, 7, 10][d], flare: 0.5, lobes: 4, bumps: 0.05 },
		// Cards at the tips, each turned its own way: fewer, bigger ones far,
		// gathered into clumps that each light as a lump of their own.
		leaves: { count: [1, 2, 3][d], size: (0.5 - 0.07 * d) * h / 4, soft: 0.4, clusters: 8, ...leaf.cards },
		mostTriangles: [4000, 9000, 18000][d],
	});
	const wood = grown.wood, leaves = grown.leaves;
	// Corner colours darken and cool the leaves toward their clump's middle,
	// where less light reaches, and in the creases between clumps: `inside`
	// is 0 on a clump's outside, 1 at its middle; `between` 0 where a clump
	// faces out of the crown, 1 where it faces its neighbours.
	const deep = leaves.attributes.inside, crease = leaves.attributes.between, shade = [];
	for (let i = 0; i < deep.count; i++) {
		const t = Math.max(deep.getX(i), crease.getX(i));
		shade.push(1 - 0.5 * t, 1 - 0.4 * t, 1 - 0.2 * t);
	}
	leaves.setAttribute('color', new THREE.Float32BufferAttribute(shade, 3));

	leaf.material.vertexColors = true;
	// Bark by how this kind's breaks up, its plates smaller on a thin trunk.
	const bark = surface('bark', { color: 0x6b5140, relief: 'ridged', plateSize: 0.008 * h, name: 'bark' });
	const plant = new THREE.Group();
	plant.name = 'plant';
	const woodMesh = new THREE.Mesh(wood, bark), leafMesh = new THREE.Mesh(leaves, leaf.material);
	woodMesh.name = 'wood';
	leafMesh.name = 'leaves';
	plant.add(woodMesh, leafMesh);
	plant.userData.facts = { joints: grown.joints.positions.length / 3, tips: grown.tips.length, notes: grown.notes };
	return { scene: plant };
}
```
