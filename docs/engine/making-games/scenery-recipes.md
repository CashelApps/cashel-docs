---
title: "Scenery recipes"
description: "Rocks, trees, houses, fences and ruins look real when no two are the same."
part: "making-games"
slug: "making-games/scenery-recipes"
order: 87
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Scenery recipes

Rocks, trees, houses, fences and ruins look real when no two are the same. This guide makes many different ones from one small recipe: a list of steps with choices in it, and a few seeds, with every player's machine building the shapes so the game stays small. Read it before making anything the game places many times.

Scenery recipes: one short recipe and a few seeds give rocks, trees, houses, fences or ruins that are clearly one kind of thing, each its own shape. A wood or a street of different ones is a small download. This is skill, not a thing to place: choose the steps, the choices and the materials for what is asked for and its game.

1. When to use one: for what a game places many times and that should differ each time: rocks, trees and bushes, a street's houses, fences, crates, ruins, lamp posts, coral, crystals. Make an ordinary model for a hero prop, a character, a vehicle, or anything with bones, clips, rooms or a picture painted to fit it. Grass and pebbles by the thousand are a terrain's ground cover, and what changes in play is built by a script.

2. How to write it: a three.js model returns `scenery(recipe, materials)` from `cashel/model` as its whole scene; a Python script calls `cashel.scenery(recipe, materials)` once and exports nothing. The recipe holds `steps`, each an `op` with a `name` that later steps can use, in metres and degrees, Y up in three.js and Z up in Python, standing on the ground. Each step's `material` is a name from the materials given, sixteen at most, which every version wears. Surfaces repeat at their real size over whatever a seed builds, so give each part one (guide `surfaces`): in three.js a plain material named for what it is made of wears its surface, in Python give `cashel.surfaces.material`. Every setting of every step is in the model API's `scenery` section, and a wrong one is refused by name.

3. Steps that make shapes: `box`, whose `at` is the middle of its foot; `hull`, the skin round scattered points, for a stone or a crystal (`boxy`, `uneven`, and `base` for a flat foot); `extrude`, an outline or a many-sided figure raised up, with holes; `lathe`, a profile turned round, for barrels, columns and pots; `sweep`, a pipe, rope or moulding along a path; `bays`, a building's outside from its width, depth and `floors`, with windows, a door, a cornice and a flat, gable, hip or shed roof (an L or a T is one `bays` a wing); and `grow`, for trees, bushes and coral, with the settings of the `plants` guide's grower.

4. Steps that change and repeat them: `bevel` cuts edges, `displace` wears a surface, `deform` bends, twists and tapers, `move` places, and `uv` lays the picture. Each works on the shape before it, or the one `of` names. `copies` sets a shape out in a line, a `grid`, a `ring`, a `scatter` over the ground, or `on` another shape's surface where it isn't too `steepest`, as moss sits on top of a rock. Give copies `turn_vary`, `scale_vary`, `jitter` and `skip` so no two sit alike, and mark a shape that only copies use as a `part`.

5. Choices: any setting may be a choice instead of a value: `range` for a number between two (with `whole` for a count), `pick` for one of a list, such as a roof's kind or a material, and `chance` for a yes or no, which `when` uses to leave a step out. What several steps must agree on goes in `choose` once, and each takes it with `use`, `times` and `plus`: then a chimney stands on the roof of a house of any height. Vary first what shows from far off: height against width, storeys or limbs, the roof's kind, what is missing. Too narrow a range makes twins; too wide a one makes things that don't belong together.

6. Versions: `keep` is how many different ones the game has, from 1 to 32 and 6 unless you say. The Studio picks that many that look clearly different, each checked as any model is. Its answer numbers them from 0 and shows them side by side. Look at that picture: widen the choices if they read as one thing, narrow them if one looks wrong. `seeds` names them by hand instead.

7. What is solid: people, balls, cars and shots meet the steps up to the one `solid` names, in plain form, without bevels or wear. So put what holds its shape first (walls, a trunk, the stone) and the dressing after it (moss, ivy, pebbles, ledges). Without `solid` every step counts, and a solid shape has at most 4,000 triangles.

8. In a game: place it like any model. Each object draws one of the versions, the same one for every player, and `model_variant` on an object picks another by its number. Copies that a terrain's scenery rules or a street's lots place, and those a script clones, vary the same way. A copy a script takes from a street (`game.take_building`) picks again as it is made an object: one that must look the same is made real with switch_buildings, or the object the script clones names a `model_variant`. Ground cover, screens, particles and `breakable` objects draw version 0. Painting can't cover one, as every version wears the same materials: change them in the recipe. On the world, `scenery_recipes` off has a published game carry every version finished, a bigger download with nothing to build, and `rough_far_scenery` draws far copies as a plain solid shape, so a big world opens sooner and its far trees lose their leaves. Choose the first from the two sizes and the building time the make answer gives, and the second by opening the game both ways and looking at a far view.

9. Budgets and styles: a few versions placed often cost far less than many. Keep a version to a few hundred triangles for a pebble or a post, a few thousand for a tree or a house. Every style is first-class from the same steps. Realistic scenery takes real sizes, small bevels, `displace` and worn surfaces. Cartoon and toon scenery has fewer, fatter shapes, a round `smooth`, bright plain colours and the world's `outline`. Low-poly scenery sets `smooth` to false and keeps `count` and `sides` low, each face its own shade. Pixel-art scenery is chunky blocks in small pictures drawn with nearest filtering. Hand-drawn scenery wears surfaces painted in strokes.

Pushed, never plain: a cartoon, toon, toy or low-poly piece is the real thing pushed, never a plain blockout. Before the recipe, say in a few lines the three to six traits that make it itself (its outline, its proportions, the shape that tells it apart) and how the style pushes each; ask only when one is unclear. Make thin parts two to three times thicker and half as many, push out what juts out, mark edges with one straight chamfer, not a rounding, make the one thing that tells its story a quarter bigger, and keep the shape that names it, dropping the thin noise round it. Low poly is not empty: its detail is a few chunky things that read. Make it crooked on purpose: a long wall, trunk or body bends once near its middle, a roof sags with its ends lifted, small parts turn a degree or two, and the whole piece leans a little. No two in one street, wood or car park match. make_game_model's findings name what still reads plain and what to change.

Then make the model and read what the Studio says of its versions. A town's houses made this way are one model for a whole street, and a wood of two or three kinds is one recipe a kind.

Scenery recipe: A test of the calls for a scenery recipe's steps and choices, as a three.js recipe; every call works. Not a piece of scenery to copy or start from.

```js
// The shape of a scenery recipe: one short list of steps with choices in
// it, which every copy a game places builds its own version of. A cairn
// beside a path: a rough stone, slabs lying round its foot, on most of
// them a leaning post, and tufts that grow only where its top lies near
// level. Choose the steps, what each seed may choose and the materials for
// the thing asked for and its game; this is not a cairn to copy.
// Metres and degrees, Y up, standing on y = 0.
import { scenery, surface } from 'cashel/model';

const recipe = {
	// Choices several steps share, so a wider stone gets a wider ring of
	// slabs and a taller one a longer post.
	choose: {
		wide: { range: [0.9, 1.7] },
		tall: { range: [0.7, 1.6] },
	},
	steps: [
		// What a player walks into comes first: the stone and its post.
		{ op: 'hull', name: 'stone', count: 18, size: [{ use: 'wide' }, { use: 'tall' }, { use: 'wide', times: 0.8 }], boxy: 0.3, uneven: 0.35, base: 0.25, material: 'stone' },
		{ op: 'box', name: 'post', when: { chance: 0.7 }, size: [0.12, { use: 'tall', times: 1.2, plus: 0.5 }, 0.12], turn: [{ range: [-9, 9] }, { range: [0, 360] }, 0], at: [{ use: 'wide', times: 0.1 }, 0, 0], bevel: 0.015, material: 'timber' },
		// Then what is only looked at: the stone's edges cut and its faces
		// worn, slabs round its foot, and tufts standing on it.
		{ op: 'bevel', of: 'stone', width: 0.05 },
		{ op: 'displace', of: 'stone', amount: 0.05, size: 0.45, kind: { pick: ['noise', 'ridges'] }, detail: 12, smooth: 40 },
		{ op: 'hull', name: 'slab', part: true, count: 10, size: [0.5, 0.16, 0.36], boxy: 0.6, material: 'stone' },
		{ op: 'copies', name: 'slabs', of: 'slab', count: { range: [4, 8], whole: true }, ring: { use: 'wide', times: 0.62 }, turn_vary: 25, scale_vary: 0.35 },
		{ op: 'hull', name: 'tuft', part: true, count: 8, size: [0.12, 0.08, 0.12], material: 'moss' },
		{ op: 'copies', name: 'tufts', of: 'tuft', on: 'stone', count: { range: [6, 18], whole: true }, steepest: 45, apart: 0.06, scale_vary: 0.5 },
	],
	// Players, balls and cars touch everything up to this step.
	solid: 'post',
	// How many different ones a game places.
	keep: 6,
};

// One set of materials, by the names the steps use, that every version
// wears; surfaces repeat at their real size over whatever a seed builds.
export default () => scenery(recipe, {
	stone: surface('stone', { color: 0x8b877c, wear: 0.5, dirt: 0.4 }),
	timber: surface('wood', { color: 0x6f5a42, age: 0.7 }),
	moss: surface('grass', { color: 0x5c6b32 }),
});
```
