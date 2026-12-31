---
title: "Wear and cracks"
description: "Stone rubbed pale on its edges, dirt in its hollows, and cracks and chips broken out of it make a model look real instead of like clay."
part: "making-games"
slug: "making-games/wear-and-cracks"
order: 83
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Wear and cracks

Stone rubbed pale on its edges, dirt in its hollows, and cracks and chips broken out of it make a model look real instead of like clay. This guide adds them to any model, and shows how to write a shader that draws them in the game's style. Read it when a model looks too clean or too smooth.

Wear and cracks: a new model looks the same all over, which is what makes it look like clay. Real things are rubbed pale on their edges, dark in their hollows, and cracked and chipped where they were knocked. The `wear` step finds those places from the shape itself, on a model made in code or a loaded one (a maker's, a pack's, the person's own), in any art style. It needs no texture coordinates and no pictures. This is skill, not a look: choose how old each thing is and what it is made of from its game.

## The wear step

Run it last, once the shape, its bones and its texture coordinates are done. In three.js, import `wear` from `cashel/model` and call `wear(statue, { amount: 0.6, cracks: 3, chips: 14, seed: 5 })`. In Python: `cashel.wear(statue, amount=0.6, cracks=3, chips=14, seed=5)`, on an object, a list or a loaded model. Each mesh is measured alone, so join parts first where dirt should gather between them.

- `amount` (0 to 1, 0.5 unless set) is its age. `edges` and `cavities` (0 to 1) weaken one side of it: a polished idol keeps clean edges and dark folds.
- `cracks` and `chips` cut the shape, none unless set. Put a few where the thing would take knocks. A plaster wall cracks and a crate chips, while rubber, cloth and skin do neither. Give each copy its own `seed`, or make two or three and mix them.
- The game's art style sets the kind of damage: broad and bold for toon, whole facets for low-poly, square steps for pixel art, wobbling lines for hand-drawn. `style` overrides it.
- `maxTriangles` (`max_triangles`) caps the model. When it runs out of room it cuts fewer and a note says so. Keep a breakable at 65,536 or under.

It keeps three numbers from 0 to 1 on every corner, saved in the model file: worn, hidden in a hollow or crack, and near an outer edge. On their own they change nothing you see. The look comes from a surface shader, below, or, with no shader, from `color: 'tint'`, which paints paler edges and darker hollows as corner colours.

A `surface` or `cashel.surfaces` look already draws wear into its pictures (the `surfaces` guide). Use this step with it for real cracks and chips, and use the numbers for loaded models, for props that share one material and for looks a game wants to change in play.

## Reading it in a surface shader

Write `shaders/<id>.glsl` with write_game_file, name it in a game material's `shader`, and give each worn object that material. The shader reads `vWear`, `vCavity` and `vEdge`. `vWear` is uneven, as use is, and `vEdge` is the clean edge under it. A model without them reads 0, so one shader suits worn and new things. `vColor` is the model's own corner colour, white if it has none. Cracks read as deep hollows and fresh chips as fully worn.

Break the numbers up with a pattern, or the wear looks airbrushed. Draw it from `vPosition`, in metres, so no texture coordinates are needed. That is a place in the world, so on something that moves the pattern would slide: use the numbers alone there, or `vUv`. Fade fine grain with distance, or it shimmers.

Old stone, pale where it is rubbed and dark in its cracks:
```glsl shaders/worn_stone.glsl
varying vec3 vPosition;
varying float vWear;
varying float vCavity;
uniform vec3 rubbed = vec3(0.56, 0.53, 0.47);
uniform vec3 grime = vec3(0.035, 0.035, 0.025);
float hash(vec3 p) {
  p = fract(p * vec3(0.1031, 0.1030, 0.0973));
  p += dot(p, p.yxz + 33.33);
  return fract((p.x + p.y) * p.z);
}
float grain(vec3 p) {
  vec3 i = floor(p);
  vec3 f = smoothstep(0.0, 1.0, fract(p));
  vec4 near = vec4(hash(i), hash(i + vec3(1, 0, 0)), hash(i + vec3(0, 1, 0)), hash(i + vec3(1, 1, 0)));
  vec4 far = vec4(hash(i + vec3(0, 0, 1)), hash(i + vec3(1, 0, 1)), hash(i + vec3(0, 1, 1)), hash(i + vec3(1, 1, 1)));
  vec4 a = mix(near, far, f.z);
  return mix(mix(a.x, a.y, f.x), mix(a.z, a.w, f.x), f.y);
}
void main() {
  float close = 1.0 - smoothstep(6.0, 18.0, distance(cameraPosition, vPosition));
  float rough = mix(0.5, grain(vPosition * 45.0), close);
  float patches = 0.6 * grain(vPosition * 5.0) + 0.4 * rough;
  float pale = smoothstep(0.2, 0.7, vWear + 0.5 * (patches - 0.5));
  float dark = smoothstep(0.1, 0.7, vCavity + 0.25 * (patches - 0.5));
  vec3 stone = csm_DiffuseColor.rgb * (0.7 + 0.6 * patches);
  stone = mix(stone, rubbed * (0.85 + 0.3 * rough), 0.75 * pale);
  csm_DiffuseColor.rgb = mix(stone, grime, 0.85 * dark);
  csm_Roughness = clamp(0.95 - 0.2 * pale, 0.0, 1.0);
}
```

Painted metal that has worn through to bare steel, on a thing that moves:
```glsl shaders/worn_paint.glsl
varying float vWear;
varying float vCavity;
uniform vec3 steel = vec3(0.56, 0.57, 0.58);
uniform vec3 rust = vec3(0.16, 0.05, 0.015);
uniform float worn = 0.45;
void main() {
  float bare = smoothstep(worn, worn + 0.08, vWear);
  float rusty = smoothstep(0.35, 0.8, vCavity);
  vec3 paint = mix(csm_DiffuseColor.rgb, rust, 0.7 * rusty);
  csm_DiffuseColor.rgb = mix(paint, steel, bare);
  csm_Metalness = bare;
  csm_Roughness = mix(mix(0.45, 0.9, rusty), 0.35, bare);
}
```

Drawn styles take flat steps in place of blends, as a toon, low-poly or pixel game's own shading does:
```glsl shaders/worn_toon.glsl
varying float vWear;
varying float vCavity;
uniform float lighter = 1.45;
uniform float darker = 0.45;
void main() {
  float shade = 1.0;
  if (vWear > 0.4) { shade = lighter; }
  if (vCavity > 0.45) { shade = darker; }
  csm_DiffuseColor.rgb = min(csm_DiffuseColor.rgb * shade, vec3(1.0));
}
```

Give each material its own `uniforms`, such as `{"worn": 0.3}`. A script ages a thing in play with `part:SetShaderParameter("worn", 0.2)`, so paint wears off a car with no new model. Moss in the hollows, snow or gold on the edges and glowing cracks are the same few lines with other colours: for glowing cracks, `csm_Emissive = vec3(400.0, 90.0, 10.0) * cashel_exposure * smoothstep(0.7, 1.0, vCavity);`.

## Look at it

Take a picture close up and one from where the player stands. Too much wear on everything reads as plastic too: leave most of each face plain, and age the oldest and most handled things most. The pieces of a broken object read 0 for the three numbers and keep the model's corner colours.

The three numbers add a little to the size of a model that has them, and nothing to the rest.
