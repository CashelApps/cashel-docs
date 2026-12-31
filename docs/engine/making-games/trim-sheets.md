---
title: "Trim sheets"
description: "Long thin parts such as door frames, sills, cornices, skirting boards and a car's rubber seals look best sharing one picture of named strips, a trim sheet."
part: "making-games"
slug: "making-games/trim-sheets"
order: 86
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Trim sheets

Long thin parts such as door frames, sills, cornices, skirting boards and a car's rubber seals look best sharing one picture of named strips, a trim sheet. This guide shows how to plan one for a whole kit, lay each part on its strip at its real size and give every model the one material. Read it before making a kit of buildings, rooms, furniture or machines.

Trim sheets: one picture in named horizontal strips, each the surface of one long thin profile (a cornice, a door frame, a sill, a skirting board, a handrail, a pipe, a rubber seal, a chrome strip), so every long part of a kit wears one material at one size of detail. This is skill, not a sheet: choose the strips, their real sizes and their picture for the kit asked for and its game, and never carry one game's sheet to another.

1. When to plan one first: Plan the sheet before the first part whenever many parts share long, thin, repeating surfaces: a modular kit of walls, floors and doorways; a street of buildings with frames, sills, cornices, bands and kerbs; interiors with skirting, dado rails, door casings and coving; furniture with rails, legs, edging and panels; machinery and vehicle trims with seals, rubber, piping, vents and panel seams; modular props such as fences, shelving, pipes, scaffolding and crates. One sheet a kit, never a material a part: the kit draws as one material, shows one size of detail on every part, and one new picture restyles all of it. A hero prop seen close from all round is a bake instead (guide `high-to-low baking`), a broad wall, floor or ground a tiling surface (guides `surfaces` and `deep surfaces`), and a town made from footprints takes a sheet through its style's trim materials (guide `building footprints`).

2. Strips at real size: List the kit's profiles first, then give each strip the metres its profile measures round: a box frame's is twice its face and twice its depth, a moulding's the length of its outline, a pipe's its girth. `trimSheet` in three.js (`cashel.trim.sheet` in Python) gives each strip rows by those metres, so every strip shows as many texels a metre and the whole kit keeps one texel density. Two sizes of one profile share a strip with across `real`, which lays it at its real size from its top, or take a strip each. Lay each part's geometry at its real size: in three.js scale the geometry, never the mesh, as the laying reads the geometry's own metres.

3. Rows, padding and repeats: Every strip runs the picture's whole width and repeats along it, never across, and near or far off no strip takes its neighbour's colour. The layout snaps each strip and its padding to whole blocks of rows (`snap`: four for a filtered picture, sixteen for a sheet mostly seen far off) and repeats each strip's edge rows above and below it (`gutter`, two by default). Paint each strip to meet itself at its left and right: noise, joints and grain a whole number of times along the sheet's `length`. Never make a sheet's picture as a surface that tiles both ways, and never break its repeats with hex or random tiling: both wrap a strip's top into its bottom and mix strips.

4. One material for the kit: Every part wearing the sheet takes the one material that keeps it (`material.userData.trim = sheet` in three.js, `material['trim'] = sheet` in Python), so the file keeps the strips and the game reads them. For a kit of separate models, make the sheet's material once in the game (make_game_material, or make_material_from_picture with its `strips` for a photo's or a painted one), then give each placed object's `material_slots` its model's own trim material's number and that game material (`0: stone_trim`), so the whole kit draws with one material and one set of pictures. Lay each model on the very sheet the game material keeps (the same strips, metres and picture size; in three.js a `TrimSheet`, which `TrimSheet.from` reads back from the material's `trim`): its parts point at that sheet's rows, and another sheet's rows hold other strips. An edit's answer names trim materials that each only one model wears, which should share a sheet. A plain built-in shape wears a strip too, its length along it, by the `trim_strip` of a box, plane, ball, capsule, cylinder or cone: `kerb` for a strip of the sheet its own material keeps, or `street/kerb` for one of the game material `street`, over its own material, which it shows again once the setting is taken off. For a game that already has many thin shapes, find_game_optimisations' `optimise` lists those that could share a sheet, and apply_game_optimisation paints it and dresses them.

5. Painting the strips: Draw from the sheet's fields, never from pixel places: `sheet.fields()` (`cashel.trim.fields`) gives metres along and across, each row's strip and its share across. Keep the same grain on every strip at its real size, joints a whole number of times along, worn or darker edges by the share across and each strip its own shade. Make the normal, roughness and other maps from the same numbers, so every map lines up with the colour strip for strip. Paint a strip that several materials share in light greys, its detail in shade only, so each game material's colour multiplies it and one sheet dresses a red-brick street and a white-plaster one. Give each distinct profile a strip; parts of one profile share it.

6. Laying parts: Lay each part on its strip by name: `layTrim(geometry, sheet, 'frame')` in three.js, `cashel.trim.lay(part, material, 'frame')` in Python. It lays the part's length along the strip (its longest side, or `along`), unfolds its profile across it with the strip's top towards `up`, lays its ends flat and carries a moulding on from `start`. An upright part, a jamb or a post, gives `up` the way its face looks out. Never set a part's texture coordinates by hand: make_game_model's findings name a part reaching past its strip and parts whose texels differ in size, with how to fix each.

7. Styles and budgets: Every style is first-class from the same layout. Realistic sheets paint worn stone, painted wood, rubber and brushed metal, with roughness and normals from their own joints and grain. Cartoon and toon sheets paint flat bands of bright colour with a darker edge on each strip, drawn by a `toon` game material and the world's `outline`. Low-poly kits lay with `flat`, so each facet shows one colour of its strip. Pixel-art sheets take a `gutter` and a `snap` of one, a `length` that makes whole texels and nearest filtering. Hand-drawn sheets ink each strip's edges with lines that wobble as a pen's do. One sheet of about a thousand texels a side serves a whole street kit; give far, plain parts a smaller sheet rather than one bigger one for all.

8. References and checks: For a finished kit, read `references materials/architectural-trim-sheet`, a street's sheet, and `references python/facade-bay-kit`, a piece laid on its very strips: learn how they are built, never copy them. Make the sheet's material with make_game_material and look at its picture: each strip flat with its name and borders, three copies side by side to show its repeat, and a bevelled bar laid on each strip at its real size. Then make the kit's models and read their findings.

Kit recipe: A test of the calls for a trim kit's strips and parts, as a three.js recipe; every call works. Not a trim kit to copy or start from.

```js
// The shape of a trim kit: one picture in named strips, each strip as
// wide as the profile laid on it is round, painted at its real size, and
// every long thin part of a doorway laid on its strip, so the whole kit
// wears one material at one texel size. Choose the strips, sizes and
// parts for the kit asked for; this is not a doorway to copy.
// Metres, Y up, standing on y = 0, front facing +Z.
import * as THREE from 'three';
import { Field, cutHoles, layTrim, randomBetween, texture, trimSheet } from 'cashel/model';

export const params = {
	detail: { value: 2, min: 0, max: 2, step: 1, label: 'Detail' },
};

// The kit's own numbers: true sizes first, whatever the style.
const plan = {
	wall: [2.4, 2.6, 0.24], // the panel the doorway stands in: width, height, depth
	opening: [1.0, 2.1], // the door's hole
	sill: 0.16, // the step's height, which the hole starts at
	frame: [0.12, 0.08], // a jamb's face and depth, sunk 0.02 into the wall
	step: [1.5, 0.36], // the step's length and depth, out in front of the wall
	cornice: 1.6, // the cornice's length over the door
	sink: 0.02, // how far each part stands into what holds it
	lip: 0.01, // how far a jamb stands into the hole's side
};

const box = (w, h, d, x, y, z) => new THREE.BoxGeometry(w, h, d).translate(x, y, z);
// How far round a closed outline is: the metres its strip shows across.
const round = (points) => points.reduce((sum, p, i) => sum + p.distanceTo(points[(i + 1) % points.length]), 0);

// The cornice's profile, out from the wall (x) and up (y): a bed, a cove
// and a rounded nosing under a flat top, its back sunk into the wall.
function cornice() {
	const s = new THREE.Shape();
	s.moveTo(-plan.sink, 0);
	s.lineTo(0.06, 0);
	s.lineTo(0.06, 0.03);
	s.quadraticCurveTo(0.06, 0.11, 0.15, 0.11);
	s.lineTo(0.16, 0.11);
	s.quadraticCurveTo(0.2, 0.14, 0.17, 0.18);
	s.lineTo(0.17, 0.2);
	s.lineTo(-plan.sink, 0.2);
	s.closePath();
	return s;
}

// The sheet's picture: stone at its real size by the sheet's fields, the
// same grain on every strip, a joint every so often along, and each strip
// its own shade. Its noise and joints come a whole number of times along
// the sheet's length, so the picture meets itself at its left and right.
function stone(sheet, W, H) {
	const { along, across, share, strip } = sheet.fields();
	const cells = Math.round(sheet.length * 8);
	const joints = Math.max(1, Math.round(sheet.length / randomBetween(0.6, 0.9)));
	const z = randomBetween(0, 50);
	const grain = Field.fbm(along.mul(cells / sheet.length), across.mul(8), z, { period: [cells, 4096] }).mul(0.5).add(0.5);
	const joint = along.mul(joints / sheet.length).fract().smoothstep(0.015, 0.005);
	// Each strip's edges worn darker, as an arris gathers dirt.
	const edge = share.sub(0.5).abs().smoothstep(0.42, 0.5);
	const height = grain.mul(0.3).sub(joint.mul(0.6)).sub(edge.mul(0.2));
	const shade = strip.lookup([0.86, 0.95, 0.8]).mul(grain.mul(0.18).add(0.82)).mul(joint.mul(-0.4).add(1)).mul(edge.mul(-0.25).add(1));
	return new THREE.MeshStandardMaterial({
		name: 'trim',
		map: texture(Field.rgba(shade.mul(0.92), shade.mul(0.86), shade.mul(0.74)), W, H),
		// The normal and roughness maps from the same fields, so every map
		// lines up with the colour, strip for strip.
		normalMap: texture(height.normalMap(3), W, H, { srgb: false }),
		normalScale: new THREE.Vector2(1, -1),
		roughnessMap: texture(Field.rgba(0, grain.mul(0.15).add(0.75).add(joint.mul(0.1)), 0), W, H, { srgb: false }),
	});
}

export default function build(p) {
	const curves = [2, 4, 8][p.detail];
	const [ww, wh, wd] = plan.wall, [ow, oh] = plan.opening, [fw, fd] = plan.frame;
	const profile = cornice();
	// Each strip's metres is its profile's own round, so every part shows
	// the picture at its real size and the kit at one texel size.
	const sheet = trimSheet([
		{ name: 'cornice', metres: round(profile.extractPoints(curves).shape) },
		{ name: 'frame', metres: 2 * (fw + fd) },
		{ name: 'step', metres: 2 * (plan.sill + plan.step[1]) },
	], { width: 512, height: 256 });
	const material = stone(sheet, 512, 256);
	material.userData.trim = sheet;
	const plaster = new THREE.MeshStandardMaterial({ name: 'plaster', color: 0xd8cfc0, roughness: 0.95 });
	const wood = new THREE.MeshStandardMaterial({ name: 'door', color: new THREE.Color().setHSL(randomBetween(0, 0.1), 0.45, 0.22), roughness: 0.7 });

	// The wall with a real hole, and the door set back in it, standing a
	// little into the hole's sides, top and threshold.
	const hole = box(ow, oh, 1, 0, plan.sill + oh / 2, 0);
	const wall = cutHoles(box(ww, wh, wd, 0, wh / 2, -wd / 2), [hole]);
	const door = box(ow + 2 * plan.sink, oh + 2 * plan.sink, 0.05, 0, plan.sill + oh / 2, -0.1);
	// Long thin parts, each laid on its strip by name along its longest
	// side. A jamb stands upright, so its strip's top faces the front.
	const z = (fd / 2) - plan.sink;
	const jamb = (side) => layTrim(box(fw, oh + plan.sink, fd, side * ((ow + fw) / 2 - plan.lip), plan.sill + (oh - plan.sink) / 2, z), sheet, 'frame', { up: [0, 0, 1] });
	const head = layTrim(box(ow + 2 * fw, fw, fd, 0, plan.sill + oh + fw / 2 - plan.sink / 2, z), sheet, 'frame');
	const step = layTrim(box(plan.step[0], plan.sill, plan.step[1], 0, plan.sill / 2, plan.step[1] / 2), sheet, 'step');
	// The cornice: its profile pulled along x, sitting on the head.
	const run = new THREE.ExtrudeGeometry(profile, { depth: plan.cornice, bevelEnabled: false, curveSegments: curves });
	run.clearGroups();
	run.rotateY(-Math.PI / 2).translate(plan.cornice / 2, plan.sill + oh + fw - plan.sink, 0);
	const moulding = layTrim(run, sheet, 'cornice');

	const scene = new THREE.Group();
	const part = (name, geometry, wears) => {
		const mesh = new THREE.Mesh(geometry, wears);
		mesh.name = name;
		scene.add(mesh);
	};
	part('wall', wall, plaster);
	part('door', door, wood);
	part('jamb_left', jamb(-1), material);
	part('jamb_right', jamb(1), material);
	part('head', head, material);
	part('step', step, material);
	part('cornice', moulding, material);
	return { scene };
}
```
