---
title: "Vehicle interiors"
description: "This guide makes the inside of a vehicle: its cabin, seats, dashboard and controls."
part: "making-games"
slug: "making-games/vehicle-interiors"
order: 82
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Vehicle interiors

This guide makes the inside of a vehicle: its cabin, seats, dashboard and controls. Read it when players can see inside a vehicle.

Making vehicle interiors: lay out a car, truck, boat or aircraft cabin around its seated riders. This is skill, not a cabin: choose the sizes, parts and materials for the vehicle and its game.

1. Sizes, names and cabin parts: measure from each seat's hip point. In a car it is about 0.25 to 0.3 metres above the floor, lower in a sports car and higher in a truck. Eyes sit about 0.65 metres above it and the headliner about 0.95. The steering wheel's centre is 0.5 to 0.6 metres away, ahead and up, with pedals 0.8 to 0.95 metres away. Leave space for knees under the dashboard. Keep them in every style.

2. Parts named as a game finds them. The check and the game find parts by their names' words: `seat_driver`, `seat_passenger`, `seat_rear` (any name with `seat` or `saddle`: keep a seat's cushion, back and headrest in one part, and a bench seats a rider under each headrest), `steering` (or `handlebars`, `yoke`, `tiller`), `throttle_pedal`, `brake_pedal`, `clutch_pedal`, `gear`, `handbrake`, `footrest` (or `footpeg`, `pillion_peg`, `footwell`, `footboard`, `stirrup`: one each side, or one across both), `door_left`, `door_right`, and `dashboard` holding `cluster`. Give each control and door a part of its own, its origin in the middle of its box, from which a game finds where it turns (a door's hinge at its front edge, a gear stick's foot, a handbrake's front end), and the wheel's part leaning with its column.

3. The cabin's blocks. A cabin is blocks laid out round its riders, each place a hand or foot works in that rider's reach: padded seats with bolsters and headrests, backs leaning about 20 to 25°; a rim as thick as a hand's grip facing the driver, with stalks; pedals hung under the dashboard and a footrest; a console with the gear stick ahead of the resting hand and the handbrake by the hip; a dashboard clear of the knees holding the cluster, seen through the top of the wheel, vents, a screen, heating dials and switches; door cards with a pull and armrest; pillars, headliner, visors, mirror, carpet and belts. `cabin` from `cashel/model` in three.js, or `cashel.cabin` in Python, does it from the cabin's inside sizes: `plan` lays the blocks out and says what is out of reach, `build` makes each an object of its name in the game's style, `edit` changes one.

4. Dashboard, materials and styles: a digital dashboard or sat-nav showing the speed, revs and fuel is a game screen: put `vehicle.dashboard` on the car, write a screen reading `root.dashboard.speed` (see `world screens`), and show it on a `plane` the car holds over the display, wearing a game material whose `screen` names it, with `emissive` and `emissive_nits` so it shines. A mirror that shows the road behind is a `plane` over its glass, as the `camera views` guide says.

5. Materials. Leather has a fine grain, fabric is matt with a weave, brushed trim is metal with grooves one way, carpet is matt with pile: give each its roughness and a drawn normal picture of it, and fabric a `sheen`. Dials' ticks and needles glow with an emissive material, glass is see-through with `transmission` so the cabin shows, and only the paint outside wears a clear coat.

6. Every style is first-class, from the same sizes. Realistic cabins keep stitched panels, grained leather and glowing dials. Cartoon or toon cabins swell the bolsters, rim and knobs and round every edge, in flat, bright colours with a `toon` game material and the world's `outline`. Low-poly cabins are a few flat-shaded facets. Pixel-art cabins wear tiny pictures drawn with nearest filtering, the dials and stitches in them. Hand-drawn cabins wear painted pictures whose lines wobble as a pen's do.

7. Checks, pieces and riders: make the whole car first, the body round its cabin, and check it whole. For a model with a seat, make_game_model adds `inside` views, `driver-eye`, `door-left` and `door-right` (that door hidden) and `windscreen`, the last three with a seated stand-in adult; `cabin` in its `facts`, with each seat's hip point, the driver's eyes, headroom and reach, the `footrests` each rider's feet rest on, as in the game, and `blocks`, a block-built cabin's touch points reached; and warnings saying what to move how far: `empty_cabin`, `seat_floats`, `seat_sinks`, `out_of_reach` and `rider_does_not_fit`. Fix them until none is left and the views look right.

8. Pieces, and distance. Then make each piece a model of its own from the car's recipe: make_game_model with the piece's own `asset` and `from` the car's, its `piece` in `values` in three.js or `recipe_edits` setting its `PIECE` line in Python: the body, the cabin, each control (one pedal serves all three) and each door; and the cabin's far stand-in at `detail` or `DETAIL` 0, a few hundred triangles in one material. In the game the car holds an object with `lod` on whose children are the cabin's levels, each with its `distance`: the full cabin from 0, the stand-in from about 12 metres and an empty child from about 60 metres, so far cars draw no cabin.

9. Riders in the game. Put the body and cabin at the car's origin, each `seat` object at its hip point from `cabin`, turned by its yaw, and each control and door, an object with no body and its `vehicle_control` as the `getting in` guide says, at its part's middle in the car, turned as it was there, a footrest's `control_grip` its `cabin` `at` less that middle in the part's own axes, which the game mirrors for the left foot: read_game_model's `facts` give each part's `min` and `max` in the file's frame, front +z, whose x, y, z is -x, y, -z in the game's frame, the one the `cabin` facts are in. A block-built control's `object` in `cabin` gives its settings whole, its origin where it turns. Each edit's notes say by how much a seat's rider, the player's character or else a seated adult, would put their head through the roof or knees into the dashboard. Then take the `getting in` guide's screenshots, sat and through the driver's eyes.

For a finished cabin made with these tools, read `guide` `references` and the nearest one there: learn how it is built, never copy it.

A vehicle made from a picture has nothing inside: once the `models from pictures` guide's "Finishing it as code" has made its windows a `glass` part and its doors parts of their own, build its cabin in the same recipe, sized from the body's bounds.

Cabin recipe: A test of the calls for a car's cabin, as a three.js recipe; every call works. Not a cabin to copy or start from.

```js
// The shape of a car's cabin recipe, not a cabin to copy. The body is the
// recipe's own; the inside is laid out by `cabin`, which turns the cabin's
// sizes into named blocks (seats, dashboard, wheel, pedals, console, door
// cards and the rest) round its seated riders, each place a hand or foot
// works a named touch point in reach. Metres, Y up, front +Z, driver on the
// left (+X). Every style keeps the blocks; its numbers change them.
import * as THREE from 'three';
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';
import { Field, cabin, texture } from 'cashel/model';

export const params = {
	detail: { value: 1, min: 0, max: 1, step: 1, label: 'Cabin: 1 full, 0 far stand-in' },
	piece: { value: 0, min: 0, max: 7, step: 1, label: '0 car, 1 cabin, 2-7 a control or door, its own model' },
};
const PIECES = ['car', 'cabin', 'steering', 'brake_pedal', 'gear', 'handbrake', 'door_left', 'door_right'];
// The controls a game moves, each its own game object, and the door cards,
// which swing with their doors.
const MOVES = ['steering', 'throttle_pedal', 'brake_pedal', 'clutch_pedal', 'gear', 'handbrake'];
const CARDS = { door_left: 'door_card_left', door_right: 'door_card_right' };

export default function build(p) {
	// The cabin's inside, measured from the body: between the doors' inner
	// skins at hip height, from the firewall at the feet to the back wall,
	// from the floor to the roof's lining; the floor over the car's origin on
	// the ground and the firewall ahead of it. Change a size and every block
	// follows.
	const W = 1.46, L = 2.3, H = 1.16, FLOOR = 0.19, FIREWALL = 0.8;
	const plan = cabin.plan({
		shell: { width: W, length: L, height: H, floor: FLOOR, firewall: FIREWALL },
		rows: [2, 3], doors: 2, drive: 'left', gearbox: 'manual', handbrake: 'lever',
		// The style: how round, how many steps a rounded edge takes, how
		// padded, and how much is modelled.
		look: { round: 0.4, segments: 2, swell: 0.4, detail: p.detail },
		// cabin.kinds() lists every kind's numbers.
		blocks: { seat_driver: { bolster: 0.7 }, seat_passenger: { bolster: 0.7 }, cluster: { ticks: 19, needle: 0.16 }, screen: { bars: 14, level: 0.64 } },
	});

	// Leather grain, fabric weave, brushed grooves, carpet pile.
	const S = 256, u = Field.u(S, S), v = Field.v(S, S), grain = Field.cells(u.mul(48), v.mul(48), { period: 48 });
	const fbm = (a, b) => Field.fbm(u.mul(a), v.mul(b), { period: [a, b] });
	const bump = (f, k) => ({ normalMap: texture(f.normalMap(k), S, S, { srgb: false }), normalScale: new THREE.Vector2(1, -1) });
	const std = (color, roughness, o) => new THREE.MeshStandardMaterial({ color, roughness, ...o });
	const soft = std(0x3d4048, 0.79), gloss = std(0x0e1218, 0.21), trim = std(0xb8bcc4, 0.33, { metalness: 1, ...bump(fbm(2, 512), 0.8) });
	const leather = std(0x5a1a12, 0.46, bump(grain.second.sub(grain.distance), 1));
	const paint = std(0x385f7d, 0.31, { metalness: 0.46 }), glass = std(0xaabbc4, 0.04, { transparent: true, opacity: 0.22 });
	// Each slot a block wears takes a material; a slot not named wears the
	// one it falls back on, then `default`. Far, the cabin is one material.
	const WEARS = p.detail ? {
		seats: std(0x75716c, 0.94, bump(u.mul(400).sin().add(v.mul(400).sin()), 0.3)), seat_trim: leather, wheel: leather, door_trim: leather,
		carpet: std(0x2a2b2e, 0.95, bump(fbm(128, 128), 3)), pedals: trim, controls: soft, headliner: std(0xa59f95, 0.95), trim, metal: trim,
		cluster: gloss, screen: gloss, glow: std(0xff8c3c, 0.32, { emissive: 0xffb35f, emissiveIntensity: 2.8 }), default: soft,
	} : { default: soft };

	const piece = PIECES[p.piece];
	const made = p.piece > 5 ? cabin.build(plan, { materials: WEARS, only: CARDS[piece] }) // a door alone takes its card
		: p.piece > 1 ? cabin.build(plan, { materials: WEARS, only: piece, alone: true }) // at the origin, not leaning, as its game object turns it
		: cabin.build(plan, { materials: WEARS, skip: p.piece ? [...MOVES, ...Object.values(CARDS)] : [] }); // the whole cabin, or the cabin that stays still
	const scene = new THREE.Group();
	scene.name = 'car';
	if (p.piece < 6) scene.add(made.root ?? made.blocks[piece]);

	// The body round it, from the same sizes: where the plan stood the door
	// cards, the dashboard's top and the headliner is where the doors, the
	// windscreen's foot and the roof go.
	const B = Object.fromEntries(plan.blocks.map((b) => [b.name, b]));
	const at = (name, end, k) => B[name].origin[k] + B[name][end][k];
	const HALF = W / 2, BACK = FIREWALL - L, ROOF = FLOOR + H, BELT = at('door_card_left', 'hi', 1);
	const DOOR = [at('door_card_left', 'hi', 2), at('door_card_left', 'lo', 2)]; // the opening, front to back
	const COWL = [FIREWALL + 0.3, at('dashboard', 'hi', 1)], HEADER = at('headliner', 'hi', 2), HINGE = COWL[0] - 0.12;
	const parts = {};
	const put = (name, mat, g) => ((parts[name] ??= new Map()).get(mat) ?? parts[name].set(mat, []).get(mat)).push(g);
	// A box from corner a to corner b, a piece of the part `name`.
	const box = (name, mat, a, b) => put(name, mat, new THREE.BoxGeometry(...[0, 1, 2].map((k) => Math.abs(b[k] - a[k])))
		.translate(...[0, 1, 2].map((k) => (a[k] + b[k]) / 2)));
	// A sheet at x from a to b, each [y, z], `across` wide and `thick` through.
	const pane = (name, mat, x, a, b, across, thick) => put(name, mat, new THREE.BoxGeometry(across, Math.hypot(b[0] - a[0], b[1] - a[1]), thick)
		.rotateX(Math.atan2(b[1] - a[1], b[0] - a[0])).translate(x, (a[0] + b[0]) / 2, (a[1] + b[1]) / 2));

	// Two boxes of one part never share an edge or a face: each sits a hair
	// (2-3 mm) inside the one it stands on or against.
	if (!p.piece) {
		box('shell', paint, [-HALF - 0.06, FLOOR - 0.06, COWL[0] + 0.04], [HALF + 0.06, FLOOR - 0.02, BACK - 0.04]);
		box('shell', paint, [-HALF - 0.058, FLOOR - 0.02, COWL[0] + 0.04], [HALF + 0.058, COWL[1] - 0.02, COWL[0]]);
		box('shell', paint, [-HALF - 0.058, FLOOR - 0.02, BACK], [HALF + 0.058, BELT, BACK - 0.04]);
		box('shell', paint, [-HALF - 0.04, ROOF, HEADER + 0.02], [HALF + 0.04, ROOF + 0.04, BACK - 0.04]);
		pane('glass', glass, 0, [COWL[1], COWL[0]], [ROOF + 0.02, HEADER], W + 0.04, 0.006);
		pane('glass', glass, 0, [BELT, BACK - 0.02], [ROOF + 0.02, BACK + 0.25], W + 0.04, 0.006);
		for (const s of [-1, 1]) {
			// e: set in from its neighbours' faces
			const side = (z0, z1, y0, y1, e = 0) => box('shell', paint, [s * (HALF + e), y0, z0], [s * (HALF + 0.06 - e), y1, z1]);
			side(COWL[0], HINGE + 0.01, FLOOR - 0.02, COWL[1] - 0.02); // ahead of the door
			side(HINGE + 0.01, DOOR[1] - 0.01, FLOOR - 0.02, FLOOR + 0.018, 0.003); // the sill under it
			side(DOOR[1] - 0.01, BACK, FLOOR - 0.02, BELT); // behind it
			side(DOOR[1] - 0.01, DOOR[1] - 0.07, BELT, ROOF, 0.003); // the B-pillar's outside
			box('glass', glass, [s * (HALF + 0.03) - 0.003, BELT, DOOR[1] - 0.07], [s * (HALF + 0.03) + 0.003, ROOF, BACK + 0.2]);
			pane('shell', paint, s * (HALF + 0.02), [COWL[1], COWL[0]], [ROOF + 0.02, HEADER], 0.072, 0.09); // the A-pillar
			pane('shell', paint, s * (HALF + 0.02), [BELT, BACK], [ROOF + 0.02, BACK + 0.25], 0.072, 0.09); // the C-pillar
		}
	}
	// A front door: a skin to the belt line from the hinge, so the
	// dashboard's end shows when it opens, a framed window, and its card
	// behind the dashboard's face, where the plan stood it.
	for (const [s, name] of [[1, 'door_left'], [-1, 'door_right']]) {
		if (p.piece && piece !== name) continue;
		const x = (k) => s * (HALF + k), g = x(0.03);
		box(name, paint, [x(0.005), FLOOR + 0.02, HINGE], [x(0.055), BELT, DOOR[1]]);
		box(name, paint, [x(0.008), BELT - 0.003, HINGE - 0.003], [x(0.052), COWL[1] - 0.02, DOOR[0] - 0.015]); // its top ahead of the window
		box(name, glass, [g - 0.003, BELT, DOOR[0] - 0.03], [g + 0.003, ROOF - 0.035, DOOR[1] + 0.03]);
		// Frame bars of unlike thickness, so no two faces lie on each other.
		for (const [z0, z1, y0, t] of [[DOOR[0], DOOR[0] - 0.03, BELT, 0.036], [DOOR[1] + 0.03, DOOR[1], BELT, 0.04], [DOOR[0] - 0.03, DOOR[1] + 0.03, ROOF - 0.035, 0.044]]) {
			box(name, paint, [g - t / 2, y0, z0], [g + t / 2, ROOF - 0.005, z1]);
		}
	}

	// Each body part one object, a group of faces for each material. A
	// door's origin is at its box's middle, where the game finds its hinge
	// from (its front edge), its card and the card's touch points riding on
	// it; alone, it is at 0. The cabin's blocks keep the origins the plan
	// gave them: for a part a game moves, the point it turns about.
	for (const [name, byMaterial] of Object.entries(parts)) {
		const materials = [...byMaterial.keys()];
		const geometry = mergeGeometries(materials.map((m) => mergeGeometries(byMaterial.get(m))), true);
		const part = new THREE.Mesh(geometry, materials);
		part.name = name;
		if (CARDS[name]) {
			geometry.computeBoundingBox();
			const middle = geometry.boundingBox.getCenter(new THREE.Vector3());
			geometry.translate(-middle.x, -middle.y, -middle.z);
			const card = made.blocks[CARDS[name]];
			card.position.sub(middle);
			part.add(card);
			if (!p.piece) part.position.copy(middle);
		}
		scene.add(part);
	}
	return { scene };
}
```
