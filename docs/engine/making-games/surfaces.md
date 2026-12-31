---
title: "Surfaces"
description: "This guide gives models their surface looks, such as wood, stone, metal and fur, in any art style."
part: "making-games"
slug: "making-games/surfaces"
order: 84
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Surfaces

This guide gives models their surface looks, such as wood, stone, metal and fur, in any art style. Read it when a model's material needs to look right.

Surface looks: draw each material on the model's shape in the game's art style on either route. Parts take wood, planks, bark, stone, brick, metal, painted metal, leather, cloth, skin, fur, feathers or scales. Ground takes grass, earth (bare dirt), sand, gravel, mud, asphalt or concrete. Use stone or brick for paving. Realistic brick, stone, planks and jointed concrete show raised relief at their joints. Set the world's `relief_depth` to 0.5 for shallower relief or 0 for none. Light soaks into realistic skin by itself (guide `physical materials`). This is skill, not a look: choose colours and amounts for the part and keep a consistent look across its game.

1. Name each part for its material. A plain material has one colour and no picture, glow or transparency. Its name, then the part's, can select a default surface. Try `oak_lid`, `deck_boards`, `trunk`, `brickwork`, `iron_band`, `painted_hatch`, `wool_cloak`, `plumage` or `grass_verge`. An unnamed three.js material goes by its variable (`const fur = ...`). Both languages do the same. A plain material as metallic as metal that no name speaks for wears metal. Metal is as polished as you set it. Group names never count. The surface adds grain, wear and dirt to your colour. White, or Python's default grey, takes the surface's colour. Unmatched parts stay plain. In realistic games the check warns about large flat-colour parts.

2. Choosing a surface by hand: To override a name or set the look, use `surface(kind, options)` from `cashel/model` in three.js or `cashel.surfaces.material(kind, ...)` in Python. Both return a material. In Python you can also tag one with `mat['surface'] = 'stone'` or tag the object with `obj['surface']`. Both take the same settings by name: `color` (or `colour`), `accent` (mortar, rust, the metal under paint, a coat's markings), `wear` (worn edges; past 0.35 fur mats, feathers fray, scales chip and skin scuffs), `dirt` (in hollows; turned up, also underneath and near the ground), `age` (also greys fur and feathers and wrinkles skin), `markings`, `variation` (how pieces differ), `bumps`, `scale` (the features' size), `roughness`, `rivets` (metres apart along metal edges), `grain` and `seed`; the weather's `streaks`, `moss`, `cover` and `coverColour`, `soot`, `bleach` and `wet`; `palette` and `contrast`; and each kind's make: wood's `rings`, `wild`, `knots`, `figure` and `sapwood`; planks' `boardWidth`, `widthSpread`, `layout` and `nails`; stone's `cut`, brick's `bond` and `brickSize`, and `joints` and `recess` between pieces; `finish` for metal, leather, concrete or skin (`hide` creases and mottles a creature's; a person's stays `smooth`); `corrosion`; painted metal's `paint`, `primer` and `primerColour`; `stitching`; cloth's `weave`; `pattern` and `patternSize`; `length` and `clumping` for fur, feathers or grass; scales' `shape`; the grounds' `cracks`, `ripples` and `pebbles`. The drawn styles take `bands`, `ink`, `outline`, `inkColour`, `stroke`, `slant`, `hatching`, `paper`, `tones`, `pixels`, `dither`, `facet` and `jitter`. Settings left out keep their starting values, the same in every game. Python spells them in snake case (`board_width`), a name a kind doesn't take is refused saying what is taken, and `cashel.surfaces.kind_of(name)` says which surface a name chooses.

3. The game's look: Match `wear`, `dirt`, `age`, `accent`, `variation`, `roughness`, `scale` and weather to the world's upkeep, work and battles. A wreck might be wet, streaked and rusty. Set the look once in a three.js `surfaces` export or Python's `cashel.surfaces.settings(...)`. Give each kind a block (a Python dict), such as `stone` with its `cut`. Even for a named surface, its own value wins, then its kind's, then the game's. Vary details such as a new lock on an old chest. make_game_model warns if every surface uses its starting values.

4. Shape detail and art styles: Grain follows corners, planks, beams and straps unless `grain` gives a direction. Fur, feathers and scales follow a skinned body's bones. Outer edges wear and catch light. Hollows and creases gather dirt and shade. Other parts darken what they cover. Model bevels, gaps, rims, folds and overlaps to give a surface edges and hollows. Make each board a separate piece for its own colour and grain. Parts of one material share a picture. For details too fine for the game's triangles, such as plank gaps, nail heads and bark, model them densely and bake pictures onto a simpler copy. Pass that copy's triangles to `bakeDetail` from `cashel/model` in three.js or use `bpy.ops.object.bake` in Python. See `bakeDetail` in the model API. For cracks and chips cut into the shape, and wear a surface shader can read on any model, a loaded one too, use the `wear` step (guide `wear and cracks`).

5. Style. Without its own `style`, a model inherits the game's art sheet. The sheet's `shape` chooses the style. A `pixel_size` of two or more selects pixel art. Otherwise the style words apply. If the sheet names none, or says `own`, and all lit game materials are toon, the model uses toon. The result names the chosen style and its source. Set `style` on the look to override the game, or on one surface to override the look. In three.js the look can depend on the recipe's controls. The styles are `realistic`, `toon`, `low_poly`, `pixel` and `hand_drawn`. Realistic surfaces show grain, pores, scratches and stains at true size, with bumps and shine. Toon and cartoon use flat bands, cool shadows, inked creases and bright worn edges. Low-poly uses one colour per face so the facets show. Pixel uses a few tones, dithering and nearest filtering, with worn edges in the lightest tone. Hand-drawn uses strokes along the grain, inked lines and visible paper.

6. Plain parts and picture budgets: A material with its own pictures, corner colours, glow or see-through is never drawn over, so glass, screens and painted pictures keep theirs. To keep one part plain, set `material.userData.surface = false` in three.js or `mat['surface'] = False` in Python, and the flat-colour warning leaves it be; for no defaults at all, write `export const surfaces = false` in three.js or `cashel.surfaces.settings(defaults=False)` in Python.

7. Budgets. A model holds at most 32 pictures. Each surface takes three (colour, bumps and shine) when realistic, and one in a drawn style. Parts wearing the same surface with the same settings share its pictures whatever their materials. Long thin trims share a sheet: guide `trim sheets`. Surfaces chosen by hand come first and stop the run, naming the limit, if they don't fit; defaults take the room left, and the rest stay plain with a note. Pixels are shared by area, so a big part gets a sharper picture than a button. A material made with make_game_material whose recipe returns a surface's material gets repeating pictures instead, at the surface's real size.

Read the make's note on each surface and its style, and look at its pictures close up: grain the way each piece runs, worn metal edges, and nothing like plastic unless the game asks for it. `finish` takes `brushed`, `polished`, `hammered`, `cast`, `galvanised`, `pebbled`, `smooth`, `cracked`, `suede`, `exposed` or `hide`; `corrosion` takes `rust`, `verdigris`, `tarnish` or `pitting` (`age` sets how much); painted metal's `paint` takes `chipped`, `peeling` or `flaking`. These are words, not amounts. `pebbles` is only for soil, mud, sand or grass, not asphalt. In Python, colour is a linear RGB tuple, not a hex string.

Surfaces recipe: A test of the calls for a model's surfaces, as a three.js recipe; every call works. Not a model to copy or start from.

```js
// The shape of surface looks: the game's world read once into its look,
// parts named for what they are made of wearing that surface by default,
// a surface chosen by hand, one with its own story, one kept plain, and the
// model's style set once. Choose every colour, amount and style for the model
// asked for and its game; this is not a model to copy.
// Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { surface } from 'cashel/model';

export const params = {
	toon: { value: false, label: 'Toon style' },
};

// The game's look, read once from the game's description, which every
// surface takes unless it chooses its own: the style (realistic, toon,
// low_poly, pixel or hand_drawn), what its world has done to its things (how
// worn, dirty and old they are, how much their pieces differ, and here rain
// streaks) and a kind's own, here knots in its wood. Every model of the game
// gives the same look, so they belong together; another game's description
// gives other numbers.
export const surfaces = (p) => ({
	style: p.toon ? 'toon' : 'realistic',
	wear: 0.6,
	dirt: 0.5,
	age: 0.4,
	variation: 0.6,
	streaks: 0.2,
	wood: { knots: 0.4 },
});

// A plain material of one colour: a part named for what it is made of
// keeps this colour and wears its surface over it, in the game's look.
const plain = (color) => new THREE.MeshStandardMaterial({ color });

export default function build() {
	const scene = new THREE.Group();
	scene.name = 'post';
	const part = (name, geometry, material, x, y, z) => {
		const mesh = new THREE.Mesh(geometry, material);
		mesh.name = name;
		mesh.position.set(x, y, z);
		scene.add(mesh);
		return mesh;
	};

	// Shape gives the surface its edges to wear and hollows to fill: an
	// eight-sided footing, a post standing in it and an arm through it near
	// its top. The oak is chosen by hand; the stone and leather wear theirs
	// by their names. Each takes the game's look. Parts sharing a material
	// share one picture.
	const oak = surface('wood', { color: 0x6b4a2c });
	part('stone_footing', new THREE.CylinderGeometry(0.42, 0.5, 0.3, 8), plain(0x8c877c), 0, 0.15, 0);
	part('oak_post', new THREE.BoxGeometry(0.18, 1.8, 0.18), oak, 0, 1.1, 0);
	part('oak_arm', new THREE.BoxGeometry(0.9, 0.14, 0.14), oak, 0.27, 1.9, 0);
	part('leather_strap', new THREE.BoxGeometry(0.06, 0.5, 0.02), plain(0x5a3420), 0.6, 1.62, 0);

	// The look with one thing's own story: an iron plate nailed on later,
	// younger than the post, riveted along its edges.
	part('plate', new THREE.BoxGeometry(0.16, 0.3, 0.02),
		surface('metal', { color: 0x4f4c48, age: 0.1, rivets: 0.06 }), 0, 0.9, 0.095);

	// Kept plain on purpose: a small painted mark stays one colour.
	const mark = plain(0xd8c8a0);
	mark.userData.surface = false;
	part('oak_mark', new THREE.BoxGeometry(0.1, 0.1, 0.01), mark, 0, 1.4, 0.092);

	return { scene };
}
```
