---
title: "Vehicle models"
description: "This guide models cars, vans, trucks, bikes, boats, aircraft, robots, weapons and other machines in model code, the way a vehicle modeller does: smooth surfaces over a simple cage, with crisp, rounded edges."
part: "making-games"
slug: "making-games/vehicle-models"
order: 81
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Vehicle models

This guide models cars, vans, trucks, bikes, boats, aircraft, robots, weapons and other machines in model code, the way a vehicle modeller does: smooth surfaces over a simple cage, with crisp, rounded edges. Read it before making any hard-surface model.

Modelling vehicles and hard surfaces: make a car, van, truck, bike, boat, aircraft, robot, weapon or machine as a vehicle modeller does, smooth surfaces over a simple cage with crisp, rounded edges, never a loft of hand-typed sections, flat faces and boxes placed one by one. This is skill, not a vehicle: choose every size, line and part for the one asked for and its game, and never carry one model's numbers to another.

1. Cage, surfaces and shading: True sizes and a cage. Start from this model's own sizes and the lines that tell it from every other vehicle, as a low cage of quads along its big lines, one half mirrored: in Python its middle points lie exactly on x = 0, where a Mirror modifier welds the seam.

2. Smooth surfaces, crisp edges. Smooth the cage two or three levels and crease what stays crisp (a shut line, a window's edge, an arch's lip): Python's `SUBSURF` reads an edge attribute `crease_edge`, 1 for sharp. In three.js make the cage one indexed geometry, each quad two triangles in a row (`a, b, c` then `a, c, d`), and call `subdivide` from `cashel/model` with `levels`, the same subdivider, its `creases` naming edges by two vertex numbers (`[a, b]` sharp, `[a, b, 0.35]` softer) and `creaseAngle` creasing every sharper edge. Bevel what is left hard.

3. Shading. Keep hard angles sharp under smooth shading: in Python a last Bevel's `harden_normals` or a Weighted Normal modifier, after Subdivision, Boolean and Solidify, which drop those normals; in three.js `mergeVertices`, then `toCreasedNormals`.

4. Openings, parts and materials: Cut openings, never paint them. Wheel arches, windows, lamp housings, vents and the grille's openings are real cuts: in Python a Boolean modifier's `'DIFFERENCE'` with a closed cutter, applied then deleted, as a cutter left in the scene is exported; in three.js `cutHoles` from `cashel/model`. Both take closed solids only. A smoothed body lies inside its cage, so set openings, glass and trim where its surface is, never by the cage's numbers: cast at it with a `RayTree` from `cashel/model`, made once, as the example's `deepest` does, or Python's `BVHTree.FromObject`. Lay badges, panel lines and decals on the skin with `shrinkwrap` in `'OUTSIDE_SURFACE'` mode (Python's `SHRINKWRAP`), a few millimetres `offset` out. Set each tyre inside its cut arch, under a lip, never under a ring stuck on a flat side. A body brought in whole with its windows painted on, such as one made from a picture, is taken apart instead: `selectFaces` picks the panes by their shade and `splitFaces` makes them a `glass` part (the `models from pictures` guide).

5. Parts with depth. Body, glass, trim, bumpers, lamps, grille, mirrors and wheels are separate named parts, each with its own material: glass a little back in its opening, a lamp a housing, reflector and lens, a grille slats or a mesh with depth, a wheel a rim with spokes and a hub in a tyre with rounded shoulders and tread. Parts that meet touch or stand a little into each other; a part that fits a partner (a wheel on its hub's studs) fits by a mate, never by guessed numbers, as the `parts that fit` guide says.

6. Draw the surfaces. Realistic paint, rubber, glass, chrome, plastic and lenses want colour, normal and roughness textures drawn in code (tread on the tyre, grain on plastic trim, grime low on the body), with smooth paint, as noise in it looks hammered: in three.js with `Field` and `texture` from `cashel/model`, in Python with shader node textures (noise, Voronoi, wave) and a Bump node, baked to pictures at export. Give every part UVs. Glossy car paint wears a clear coat for its sharp highlight: three.js `MeshPhysicalMaterial`'s `clearcoat` 1 and `clearcoatRoughness` about 0.03, Python's `Coat Weight` and `Coat Roughness`, a game material's `clearcoat` and `clearcoat_roughness`. Leave it off rubber, matte plastic and unlacquered styles. For pearl paint on a `standard` game material, set `iridescence` to 0.55 and `iridescence_thickness_range` to [150, 405] under the clear coat. Turn the car under a lamp to check that the colour shifts while the white highlight stays sharp. Use a `clearcoat_map` to leave the trim bare. Brushed or turned metal (rims, aluminium trim) takes a grain: `anisotropy` 0.6 to 0.9 at roughness 0.2 to 0.4 (Python's Anisotropic), turned across the brushing as the `physical materials` guide says.

7. Budgets, styles and game use: Budgets and close-ups. A hero vehicle near the camera takes tens of thousands of triangles, one in a car park a few thousand: spend them where the eye goes, few on flat panels, and keep the whole model under make_game_model's 100,000-triangle limit. Give make_game_model `close_ups` of one wheel, the lamps and the grille, each a named part or group of its own so its picture frames it alone, and look at each picture before keeping the model.

8. Every style is first-class, from the same build. Realistic vehicles keep every step above. Cartoon and toon vehicles are drawn by a `toon` game material and the world's `outline`. Low-poly vehicles are clean flat-shaded facets on purpose, with no subdivision or smoothing, and keep their lamps, grille and trim. Pixel-art vehicles are chunky blocks wearing tiny pictures drawn with nearest filtering. Hand-drawn vehicles wear painted pictures whose lines wobble as a pen's do.

Pushed, never plain: a cartoon, toon, toy or low-poly piece is the real thing pushed, never a plain blockout. Before the recipe, say in a few lines the three to six traits that make it itself (its outline, its proportions, the shape that tells it apart) and how the style pushes each; ask only when one is unclear. Make thin parts two to three times thicker and half as many, push out what juts out, mark edges with one straight chamfer, not a rounding, make the one thing that tells its story a quarter bigger, and keep the shape that names it, dropping the thin noise round it. Low poly is not empty: its detail is a few chunky things that read. Make it crooked on purpose: a long wall, trunk or body bends once near its middle, a roof sags with its ends lifted, small parts turn a degree or two, and the whole piece leans a little. No two in one street, wood or car park match. make_game_model's findings name what still reads plain and what to change.

9. Made to be driven. A game spins one wheel model on each physics wheel: make it with its axle through its origin, left to right, and the body with none. Make the whole car first, its tyres its lowest parts on one ground and its cabin as the `vehicle interiors` guide says. Give each lamp's lens a part of its own named for it (`headlamp_left`, `brake_light`), split off as doors are, for the game to mark with `vehicle_lamp`, and an empty facing out of each exhaust pipe's end (`exhaust_left`), where the boost's flames sit. Mark where more can be added later (the `finished models` guide). Name the exact model and generation. Add it with the `set_asset` edit exactly as make_game_model returns it.

For a finished hard-surface model made with these tools, read `guide` `references` and the nearest one there: learn how it is built, never copy it.

Hard-surface recipe: A test of the calls for a hard-surface body, as a three.js recipe; every call works. Not a vehicle to copy or start from.

```js
// A test of the hard-surface calls: a low cage of quads for one half at
// real size, mirrored and subdivided with creased edges; arches, windows,
// lamps and a grille cut as real openings; glass, lamps with depth, trim
// and wheels with tread as parts of their own. Not a vehicle to copy or
// start from.
// Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js';
import { mergeGeometries, mergeVertices, toCreasedNormals } from 'three/addons/utils/BufferGeometryUtils.js';
import { Field, RayTree, cutHoles, randomBetween, subdivide, texture } from 'cashel/model';

export const params = {
	detail: { value: 2, min: 0, max: 2, step: 1, label: 'Detail' },
};

// The vehicle's own numbers: true sizes first, whatever the style.
const plan = { wheel: 0.31, tyre: 0.2, track: 1.5, axles: [-1.3, 1.3], arch: 0.05 };
// The cage: one half's cross-sections, rear to front, each [z, points], the
// points [x, y] from the floor's middle round the side to the roof's middle.
const cage = [
	[-2.1, [[0, 0.4], [0.7, 0.4], [0.78, 0.55], [0.8, 0.84], [0.56, 0.92], [0, 0.94]]],
	[-1.75, [[0, 0.24], [0.82, 0.24], [0.88, 0.42], [0.89, 0.9], [0.62, 1.2], [0, 1.24]]],
	[-0.5, [[0, 0.2], [0.84, 0.2], [0.9, 0.4], [0.9, 0.94], [0.66, 1.34], [0, 1.38]]],
	[0.45, [[0, 0.2], [0.84, 0.2], [0.9, 0.4], [0.9, 0.92], [0.66, 1.3], [0, 1.34]]],
	[1.35, [[0, 0.22], [0.83, 0.22], [0.89, 0.4], [0.88, 0.8], [0.7, 0.86], [0, 0.88]]],
	[2.12, [[0, 0.3], [0.72, 0.3], [0.78, 0.44], [0.76, 0.66], [0.6, 0.7], [0, 0.71]]],
];

// The body: each half section mirrored into a ring, rings joined by
// quads, ends closed, then subdivided.
function body(levels) {
	const half = cage[0][1].length, n = 2 * (half - 1);
	// Ring point i: the half's point i, then back down the mirrored side.
	const at = (i) => (i < half ? i : n - i);
	const position = [], uv = [], index = [], creases = [];
	cage.forEach(([z, points], k) => {
		for (let i = 0; i < n; i++) {
			const [x, y] = points[at(i)];
			position.push(i < half ? x : -x, y, z);
			uv.push(i / n, k / (cage.length - 1));
		}
	});
	const v = (k, i) => k * n + ((i + n) % n);
	const quad = (a, b, c, d) => index.push(a, b, c, a, c, d);
	for (let k = 0; k + 1 < cage.length; k++) {
		// Mirrored quads start a corner round so their triangles mirror.
		for (let i = 0; i < n; i++) {
			const q = [v(k, i), v(k, i + 1), v(k + 1, i + 1), v(k + 1, i)];
			quad(...(i < half - 1 ? q : [...q.slice(1), q[0]]));
		}
		// Character lines: the floor's edge and the glasshouse's foot sharp,
		// the roof's edge is semi-sharp and softens at the next level.
		for (const i of [1, 3, n - 3, n - 1]) creases.push([v(k, i), v(k + 1, i), 1]);
		for (const i of [4, n - 4]) creases.push([v(k, i), v(k + 1, i), 0.38]);
	}
	// Across the roof at the rear window's top and the windscreen's ends.
	for (const k of [1, 3, 4]) for (let i = 3; i <= n - 4; i++) creases.push([v(k, i), v(k, i + 1), 0.42]);
	// An end: a triangle at the floor's middle and the roof's, quads across
	// between, turned to face outward.
	for (const [k, out] of [[0, -1], [cage.length - 1, 1]]) {
		const ring = Array.from({ length: n }, (_, i) => v(k, out * i));
		index.push(ring[n - 1], ring[0], ring[1], ring[half - 2], ring[half - 1], ring[half]);
		for (let i = 1; i + 1 < half - 1; i++) quad(ring[i], ring[i + 1], ring[n - i - 1], ring[n - i]);
		for (let i = 0; i < n; i++) creases.push([ring[i], ring[(i + 1) % n], 0.35]);
	}
	const g = new THREE.BufferGeometry().setAttribute('position', new THREE.Float32BufferAttribute(position, 3));
	g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
	return subdivide(g.setIndex(index), { levels, creases });
}

// A part's own space: placed at `at`, turned by `turn`.
const frame = (at, turn) => new THREE.Matrix4().makeRotationFromEuler(new THREE.Euler(...turn)).setPosition(...at);
const placed = (geometry, at, turn = [0, 0, 0]) => geometry.applyMatrix4(frame(at, turn));
// A part moved x out along its frame's x, and y up it.
const on = (f, geometry, x, y = 0) => geometry.translate(x, y, 0).applyMatrix4(f);
// How far in along a part's -x the smoothed body's surface lies under its
// h × w, at the deepest corner: it lies inside its cage. `body` is a
// RayTree of the smoothed body, built once and cast at for every part.
function deepest(body, f, h, w) {
	let most = -Infinity;
	for (const [y, z] of [[-h, -w], [-h, w], [h, -w], [h, w], [0, 0]]) {
		const from = new THREE.Vector3(1, y / 2, z / 2).applyMatrix4(f);
		const hit = body.cast(from, new THREE.Vector3(-1, 0, 0).transformDirection(f), { side: 'front' });
		if (!hit) throw new Error('A part reaches past the body.');
		most = Math.max(most, hit.distance - 1);
	}
	return most;
}

// A tyre: a closed profile turned round its axle, with rounded shoulders
// and a bulging sidewall; its tread is drawn.
function tyre(segments) {
	const r = plan.wheel, w = plan.tyre / 2, rim = r * 0.62;
	const profile = [[rim, -w * 0.8], [r * 0.82, -w], [r - 0.03, -w * 0.96], [r, -w * 0.7], [r, w * 0.7], [r - 0.03, w * 0.96], [r * 0.82, w], [rim, w * 0.8], [rim, -w * 0.8]];
	return new THREE.LatheGeometry(profile.map(([x, y]) => new THREE.Vector2(x, y)), segments).rotateZ(Math.PI / 2);
}

// A rim: a dished disc whose barrel stands a little into the tyre's bead,
// and spokes from the hub standing into the dish.
function rim(segments) {
	const r = plan.wheel * 0.64, w = plan.tyre / 2;
	const dish = [[0.001, 0.02], [r * 0.3, 0.03], [r * 0.95, -w * 0.3], [r, -w * 0.8], [r, w * 0.8], [r * 0.9, w * 0.6], [r * 0.3, -0.02], [0.001, -0.02], [0.001, 0.02]];
	const g = new THREE.LatheGeometry(dish.map(([x, y]) => new THREE.Vector2(x, y)), segments).rotateZ(Math.PI / 2);
	const spoke = (s) => new RoundedBoxGeometry(0.04, r * 0.9, 0.05, 1, 0.01).translate(0.035, r * 0.5, 0).rotateX((s * 2 * Math.PI) / 5);
	return [g, ...[0, 1, 2, 3, 4].map(spoke)];
}

export default function build(p) {
	const [levels, around] = [[1, 16], [2, 32], [3, 48]][p.detail];
	const out = { body: [], glass: [], lamps: [], grille: [], bumper: [] }, wheels = {};
	// Openings: wheel arches, windows at the glasshouse's lean, lamps and
	// the grille, each x pointing out.
	const shape = body(levels), smooth = new RayTree(shape), cuts = [];
	for (const z of plan.axles) {
		for (const side of [-1, 1]) cuts.push(placed(new THREE.CylinderGeometry(plan.wheel + plan.arch, plan.wheel + plan.arch, 0.6, around), [side * 0.9, plan.wheel, z], [0, 0, Math.PI / 2]));
	}
	const lean = Math.atan2(0.9 - 0.66, 1.34 - 0.94), rake = Math.atan2(0.44, 0.9), front = [0, -Math.PI / 2, 0];
	const windows = [[[0.84, 1.14, -0.5], [0, 0, lean], 0.22, 1.4], [[-0.84, 1.14, -0.5], [0, Math.PI, lean], 0.22, 1.4], [[0, 1.11, 0.9], [rake, 0, Math.PI / 2], 1.0, 0.56]];
	// Glass a little under the skin, in front of its opening's floor.
	for (const [at, turn, h, w] of windows) {
		const f = frame(at, turn), d = deepest(smooth, f, h + 0.04, w + 0.06);
		cuts.push(on(f, new THREE.BoxGeometry(0.2, h + 0.04, w + 0.06), 0.05 - d));
		out.glass.push(on(f, new RoundedBoxGeometry(0.004, h, w, 1, 0.002), -0.02 - d));
	}
	// A lamp: a housing, a reflector at its back and a lens in front.
	for (const side of [-1, 1]) {
		const f = frame([side * 0.46, 0.58, 2.12], front), d = deepest(smooth, f, 0.12, 0.32);
		cuts.push(on(f, new THREE.BoxGeometry(0.24, 0.12, 0.32), -d));
		out.lamps.push(on(f, new THREE.SphereGeometry(0.05, around / 2, around / 4), -0.07 - d));
		out.lamps.push(on(f, new RoundedBoxGeometry(0.02, 0.09, 0.28, 1, 0.006), -0.02 - d));
	}
	// The grille's slats stand on the back of its opening; a bumper stands a
	// little into the nose at its ends, as real trim is fixed.
	const grille = frame([0, 0.5, 2.12], front), d = deepest(smooth, grille, 0.14, 0.5);
	cuts.push(on(grille, new THREE.BoxGeometry(0.16, 0.14, 0.5), -d));
	for (let s = -1; s < 2; s++) out.grille.push(on(grille, new RoundedBoxGeometry(0.06, 0.015, 0.46, 1, 0.004), -0.045 - d, s * 0.04));
	const nose = frame([0, 0.35, 2.12], front);
	out.bumper.push(on(nose, new RoundedBoxGeometry(0.14, 0.14, 1.2, p.detail + 1, 0.05), 0.04 - deepest(smooth, nose, 0, 1.2)));
	smooth.dispose();
	out.body.push(cutHoles(shape, cuts, { creaseAngle: 40 }));
	// Wheels, each drawn round its middle in a named group placed on its
	// axle, to spin there. A stub axle reaches the body.
	for (const z of plan.axles) {
		for (const side of [-1, 1]) {
			// The right wheel: the left turned round, faces still outward.
			const metal = rim(around).map((g) => (side < 0 ? g.rotateY(Math.PI) : g));
			metal.push(new THREE.CylinderGeometry(0.04, 0.04, 0.24, 8).rotateZ(Math.PI / 2).translate(side * -0.13, 0, 0));
			wheels[`wheel ${z > 0 ? 'front' : 'back'} ${side > 0 ? 'left' : 'right'}`] = { at: [(side * plan.track) / 2, plan.wheel, z], tyre: [tyre(around)], rim: metal };
		}
	}

	// Drawn surfaces: tread lines on rubber; paint stays smooth.
	const S = 256, u = Field.u(S, S), v = Field.v(S, S);
	const tread = u.mul(64).fract().smoothstep(0.4, 0.5).mul(0.6).add(Field.fbm(u.mul(16), v.mul(16), { period: [16, 16] }).mul(0.2));
	const paint = new THREE.Color().setHSL(randomBetween(0, 1), 0.65, 0.35);
	const materials = {
		body: new THREE.MeshStandardMaterial({ name: 'paint', color: paint, metalness: 0.4, roughness: 0.3 }),
		glass: new THREE.MeshStandardMaterial({ name: 'glass', color: 0x10161c, roughness: 0.05, metalness: 0.2, transparent: true, opacity: 0.6 }),
		lamps: new THREE.MeshStandardMaterial({ name: 'lamp', color: 0xf4f1e8, roughness: 0.1, emissive: 0xfff2d6, emissiveIntensity: 0.4 }),
		grille: new THREE.MeshStandardMaterial({ name: 'trim', color: 0x151515, roughness: 0.6 }),
		tyre: new THREE.MeshStandardMaterial({ name: 'rubber', color: 0x1a1a1a, roughness: 0.9, normalMap: texture(tread.normalMap(2), S, S, { srgb: false }), normalScale: new THREE.Vector2(1, -1) }),
		rim: new THREE.MeshStandardMaterial({ name: 'alloy', color: 0xb8bcc2, metalness: 0.9, roughness: 0.3 }),
	};
	materials.bumper = materials.grille;
	// One named mesh from a part's pieces: corners merged, normals smooth
	// across curves and crisp past the angle.
	const part = (name, list, material) => {
		const pieces = list.map((g) => { const s = g.index ? g.toNonIndexed() : g.clone(); s.deleteAttribute('normal'); if (!s.attributes.uv) s.setAttribute('uv', new THREE.Float32BufferAttribute(new Float32Array(s.attributes.position.count * 2), 2)); return s; });
		const mesh = new THREE.Mesh(toCreasedNormals(mergeVertices(mergeGeometries(pieces)), Math.PI / 5), material);
		mesh.name = name;
		return mesh;
	};
	const vehicle = new THREE.Group();
	vehicle.name = 'vehicle';
	for (const [name, list] of Object.entries(out)) vehicle.add(part(name, list, materials[name]));
	for (const [name, wheel] of Object.entries(wheels)) {
		const group = new THREE.Group();
		group.name = name;
		group.position.set(...wheel.at);
		group.add(part(`${name} tyre`, wheel.tyre, materials.tyre), part(`${name} rim`, wheel.rim, materials.rim));
		vehicle.add(group);
	}
	return { scene: vehicle };
}
```
