---
title: "Buildings"
description: "This guide makes buildings, and kits of building parts, in model code, in any art style."
part: "making-games"
slug: "making-games/buildings"
order: 76
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Buildings

This guide makes buildings, and kits of building parts, in model code, in any art style. Read it before making houses, towers or any building.

Laying out buildings: use code to lay out a house, shop, barn, temple, tower or block of flats from a few dimensions. This is skill, not a building: choose each size, module and roof for the building and its game.

1. True sizes first. A storey is about 3 metres, a door 1 metre wide and 2.1 metres high, a sill 0.9 metres up, a step 0.18 metres high and a wall 0.2 to 0.4 metres thick. Players judge scale by doors, windows and steps. Keep their sizes true unless the game scales its whole world.

2. Façade modules, repeated. Make each module once (a window with its glass, frame and sill; a door; a balcony) and repeat it bay by bay and floor by floor as copies of one geometry, merged or realized at the end. Vary it from the seed so a street never repeats.

3. Openings, roofs and overlaps: cut real holes for light and the camera. Use `cutHoles` from `cashel/model` in three.js (up to 64 cutters a call). In Python apply a Boolean modifier and remove the cutter. Set glass and doors back in the opening. Stand frames, sills and trims a little proud of the wall, cutting trims back at adjoining blocks, and dress them from one trim sheet (guide `trim sheets`): `trimSheet` (`cashel.trim.sheet`) paints named strips in metres; `layTrim` (`cashel.trim.lay`) lays a part on one by name, repeating along only. On a curved wall (a round tower, a dome) or uneven ground, find the surface with `RayTree` casts from `cashel/model` (Python's `BVHTree`) and lay signs, ivy or a path on it with `shrinkwrap` in `'OUTSIDE_SURFACE'` mode, a small `offset` out (Python's `SHRINKWRAP` modifier). Make each roof a closed solid on the walls, its eaves overhanging.

4. Nothing lies on anything else, or faces flicker and seams show: set trims and frames a few centimetres proud or back, end a trim a little inside the wall it meets, and keep a door's or panel's face off the wall's. The same holds between the objects a scene places: a beam flush with its wall, a path at the ground's own height, two crates' tops at one height where they overlap. Each edit's answer names any such pair among the objects it changed, and the scene viewer those in its view, with which way and how far to move one so it stands proud; a mark, sign or patch meant to lie on a surface is a decal instead: a box with `decal` on, laying its material on what lies inside it. A part that fits into another, a door on its hinge pins or a beam on its pegs, fits by a mate (the `parts that fit` guide).

5. Insides and floor plans: Give buildings the player can enter a `floor_plan`. With many such buildings, try `stream_interiors` on the world: it can load faster and take less memory. Use up to 16,384 UTF-8 bytes of compact JSON. Share one `floors` entry for repeated levels, or split larger complexes into separate building objects. Give `floorPlan` or `cashel.rooms.plan` the footprint, storeys, openings and rooms with areas and joins. Try a `hall` at home, `open` in a pub or a `corridor` in offices. Save `plan.edit` or `cashel.rooms.edit` changes in `edits` with the seed. In Python, `made = cashel.rooms.building(programme, furnishing=brief)` builds shell, rooms and furniture. Inspect `made['plan']` and change named parts in `made['objects']` like `floor-0-shop`, `roof` and `0/shop/table-1`. For separate parts use `plan.build()` or `cashel.rooms.build`. A mesh collider lets walkers enter. `readFloorPlan` reads OSM Simple Indoor Tagging. In the furnishing brief, list `things` by room or `kind`. Give each a `size` and relations like `against`, `next_to`, `on` or `around`. `plan.furnish` or `cashel.rooms.furnish` checks clearance before `place(models)` with fronts at +z. Pass your own models in `objects` or use boxes to check the fit. Use `furnishArea` outdoors. In game use `floor_plan_furnishing` and assign models in `floor_plan_furniture`. Ask query_game for `furniture` and use edit_piece to move one named copy.

6. Kits, budgets and styles: in a game whose players build, each `build.piece` object that a `build.tool` snaps to its grid (`cell` metres across, `storey` metres floor to floor, slabs and walls `thickness` thick) is stretched so its body's box fills its place, centred there: the stretch is its place's size over the box its object's `collider` `box` and `collider_size` set, and a piece without one, as a model's object is by default, counts as 1 metre each way. So make each kind of piece its own model at exactly its place's size, centred on its origin, and give its object `collider` `box` with that size as `collider_size`: a wall `cell` wide, `storey` less `thickness` high and `thickness` thick; a floor or roof slab `cell` square and `thickness` thick; a doorway a wall with its hole cut. Square its ends, so neighbours meet without overlapping. A level's own modular kit works the same way: every piece a whole number of grid steps, its origin on the grid.

7. Budgets. A building's shell takes a few hundred to a few thousand triangles and its repeated modules most of the rest: a hero building near the camera up to a few tens of thousands, each of a street of background ones a few thousand. Far away, a dark panel just off the face does for a window.

8. Every style is first-class, from the same layout. Realistic buildings keep true sizes, real wall thickness, deep reveals and worn, weathered materials. Cartoon and toon buildings are drawn by a `toon` game material and the world's `outline`. Low-poly buildings are flat-shaded and keep real openings, frames, sills and trims. Pixel-art buildings are chunky masses wearing tiny pictures drawn with nearest filtering. Hand-drawn buildings wear painted pictures whose lines wobble as a pen's do.

Pushed, never plain: a cartoon, toon, toy or low-poly piece is the real thing pushed, never a plain blockout. Before the recipe, say in a few lines the three to six traits that make it itself (its outline, its proportions, the shape that tells it apart) and how the style pushes each; ask only when one is unclear. Make thin parts two to three times thicker and half as many, push out what juts out, mark edges with one straight chamfer, not a rounding, make the one thing that tells its story a quarter bigger, and keep the shape that names it, dropping the thin noise round it. Low poly is not empty: its detail is a few chunky things that read. Make it crooked on purpose: a long wall, trunk or body bends once near its middle, a roof sags with its ends lifted, small parts turn a degree or two, and the whole piece leans a little. No two in one street, wood or car park match. make_game_model's findings name what still reads plain and what to change.

References and findings: For finished buildings made with these tools, read `guide` `references` and the nearest one there: learn how it is built, never copy it. Then make the model and read make_game_model's findings: they name faces lying on one another, pieces clashing through each other and pieces floating off what holds them, each with its part; a floating piece's finding also names the nearest part that holds it and the move in metres along x, y and z (its `holder`) to touch it.

Layout recipe: A test of the calls for a building's layout, as a three.js recipe; every call works. Not a building to copy or start from.

```js
// The shape of a building recipe: massing first, then floors, façade modules
// repeated along each edge, openings cut as real holes, trims and a roof.
// Choose every size, module and roof for the building asked for; this is not
// a building to copy. Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';
import { cutHoles, pick } from 'cashel/model';

export const params = {
	floors: { value: 3, min: 1, max: 8, step: 1, label: 'Floors' },
	bays: { value: 4, min: 2, max: 10, step: 1, label: 'Bays across' },
	detail: { value: 2, min: 0, max: 2, step: 1, label: 'Detail' },
};

// The building's own numbers: true sizes first, whatever the style.
const plan = {
	floor: 3, // metres floor to floor
	bay: 2.6, // a façade module's width
	depth: 9, // the main block, front to back
	window: [1.1, 1.5], // width, height
	sill: 0.9, // above each floor
	door: [1.2, 2.3],
	reveal: 0.15, // glass and doors set back from the wall's face
	pitch: 0.6, // roof slope, radians
	eaves: 0.4, // roof overhang
};

const box = (w, h, d, x, y, z) => new THREE.BoxGeometry(w, h, d).translate(x, y, z);

// A band round a block's outline, standing a little proud of its walls.
function band(w, d, y, height, out) {
	return cutHoles(box(w + 2 * out, height, d + 2 * out, 0, y, 0), [box(w - 2 * out, height + 1, d - 2 * out, 0, y, 0)]);
}

// One module, made once and placed along an edge by its matrix.
function windowModule(detail) {
	const [w, h] = plan.window;
	const parts = { glass: [box(w, h, 0.02, 0, h / 2, -plan.reveal)], frames: [] };
	if (detail === 2) {
		// The frame's lip stands a little into the hole, so no face of it
		// lies on the hole's own sides, where both would flicker.
		parts.frames.push(cutHoles(box(w + 0.16, h + 0.16, 0.12, 0, h / 2, 0), [box(w - 0.06, h - 0.06, 1, 0, h / 2, 0)]));
		parts.frames.push(box(w + 0.3, 0.06, 0.18, 0, -0.03, 0.09)); // the sill, against the wall's face
	}
	return parts;
}

export default function build(p) {
	const W = p.bays * plan.bay, H = p.floors * plan.floor, D = plan.depth;
	// Massing: a main block and a lower wing meeting it face to face.
	const wing = { w: 2 * plan.bay, h: Math.max(1, p.floors - 1) * plan.floor, d: D * 0.6 };
	const out = { walls: [], glass: [], frames: [], trims: [], roof: [], door: [] };
	// Each opening on the front and back, floor by floor and bay by bay.
	const openings = [], placed = [];
	const doorBay = Math.floor(p.bays / 2);
	for (const face of [1, -1]) {
		for (let f = 0; f < p.floors; f++) {
			for (let b = 0; b < p.bays; b++) {
				const x = -W / 2 + plan.bay * (b + 0.5), z = (face * D) / 2;
				const turn = new THREE.Matrix4().makeRotationY(face > 0 ? 0 : Math.PI);
				if (face > 0 && f === 0 && b === doorBay) {
					const [dw, dh] = plan.door;
					openings.push(box(dw, dh + 0.1, 1, x, (dh - 0.1) / 2, z));
					out.door.push(box(dw, dh, 0.06, x, dh / 2, z - plan.reveal));
					continue;
				}
				// A seeded choice per bay: some upper windows are blind.
				if (f > 0 && pick([true, true, true, false]) === false) continue;
				const y = f * plan.floor + plan.sill;
				openings.push(box(plan.window[0], plan.window[1], 1, x, y + plan.window[1] / 2, z));
				placed.push(turn.clone().setPosition(x, y, z));
			}
		}
	}
	let main = box(W, H, D, 0, H / 2, 0);
	if (p.detail > 0) {
		for (let i = 0; i < openings.length; i += 64) main = cutHoles(main, openings.slice(i, i + 64));
	}
	out.walls.push(main, box(wing.w, wing.h, wing.d, W / 2 + wing.w / 2, wing.h / 2, -D / 2 + wing.d / 2));
	// Façade modules, repeated: glass set back in each hole, frames and sills proud.
	const module = windowModule(p.detail);
	for (const m of placed) {
		if (p.detail === 0) {
			// Far away a dark panel against the face does, standing proud of it.
			out.glass.push(box(plan.window[0], plan.window[1], 0.02, 0, plan.window[1] / 2, 0.01).applyMatrix4(m));
			continue;
		}
		for (const [part, list] of Object.entries(module)) list.forEach((g) => out[part].push(g.clone().applyMatrix4(m)));
	}
	if (p.detail === 0) out.door = out.door.map((g) => g.translate(0, 0, plan.reveal + 0.03));
	// Trims: a band at each floor line and a cornice under the eaves.
	if (p.detail === 2) {
		// A band stops where the wing meets the block: cut away there, a
		// little into the main block's wall so no face of it lies on another.
		const wingBox = box(wing.w + 0.1, wing.h, wing.d, W / 2 + wing.w / 2 - 0.05, wing.h / 2, -D / 2 + wing.d / 2);
		for (let f = 1; f < p.floors; f++) {
			const y = f * plan.floor - 0.1;
			out.trims.push(y < wing.h ? cutHoles(band(W, D, y, 0.18, 0.06), [wingBox]) : band(W, D, y, 0.18, 0.06));
		}
		out.trims.push(band(W, D, H - 0.2, 0.3, 0.1)); // its top below the walls' own
		// The wing's flat roof wears a parapet standing on its walls.
		out.trims.push(band(wing.w - 0.3, wing.d - 0.3, wing.h + 0.45, 0.9, 0.15).translate(W / 2 + wing.w / 2, 0, -D / 2 + wing.d / 2));
	}
	// The roof: a gable over the main block, its foot on the walls' top.
	const rise = (D / 2 + plan.eaves) * Math.tan(plan.pitch);
	const gable = new THREE.Shape([new THREE.Vector2(-D / 2 - plan.eaves, 0), new THREE.Vector2(D / 2 + plan.eaves, 0), new THREE.Vector2(0, rise)]);
	const roof = new THREE.ExtrudeGeometry(gable, { depth: W + 2 * plan.eaves, bevelEnabled: false });
	roof.rotateY(Math.PI / 2).translate(-W / 2 - plan.eaves, H, 0);
	out.roof.push(roof.toNonIndexed());

	const materials = {
		walls: new THREE.MeshStandardMaterial({ name: 'plaster', color: 0xd9c7a7, roughness: 0.9 }),
		glass: new THREE.MeshStandardMaterial({ name: 'glass', color: 0x1d2a33, roughness: 0.15, metalness: 0.3, transparent: true, opacity: 0.85 }),
		frames: new THREE.MeshStandardMaterial({ name: 'frame', color: 0xf1ede4, roughness: 0.6 }),
		trims: new THREE.MeshStandardMaterial({ name: 'stone', color: 0xb9ab95, roughness: 0.85 }),
		roof: new THREE.MeshStandardMaterial({ name: 'tiles', color: 0x7a3b2a, roughness: 0.8 }),
		door: new THREE.MeshStandardMaterial({ name: 'door', color: 0x3f2a1d, roughness: 0.7 }),
	};
	const building = new THREE.Group();
	building.name = 'building';
	for (const [part, list] of Object.entries(out)) {
		if (list.length === 0) continue;
		// Every piece in one part keeps the same attributes, so they merge.
		const pieces = list.map((g) => { const n = g.index ? g.toNonIndexed() : g; n.deleteAttribute('uv'); n.deleteAttribute('normal'); return n; });
		const merged = mergeGeometries(pieces);
		merged.computeVertexNormals();
		const mesh = new THREE.Mesh(merged, materials[part]);
		mesh.name = part;
		building.add(mesh);
	}
	return { scene: building };
}
```
