---
title: "Coming from three.js"
description: "How three.js scenes, geometries and materials map to Cashel objects, shapes and game materials, and how Cashel models are written as three.js code."
order: 5
---

A builder or an agent who knows three.js has two head starts. Cashel's scenes, shapes and materials use names close to three.js's, and Cashel's models made as code are written as three.js recipes, with `import * as THREE from 'three'`.

This page is for building with Cashel Engine. Cashel Studio also opens a three.js project as it is, and starts new ones: see [Engines in the Studio](https://docs.cashel.io/studio/engines/engines-in-the-studio/). [Moving a three.js game](https://docs.cashel.io/engine/making-games/moving-a-three-js-game/) takes an existing game to Cashel Engine one feature at a time.

three.js is named here only to help builders find their way. The three.js authors did not make or endorse Cashel.

## Names

| three.js or glTF | Cashel |
|---|---|
| `Scene`, `Object3D`, `Group` | A scene and its tree of objects, made with `create_scene` and `create_object` |
| `position`, `rotation`, `scale` | The `position`, `rotation` and `scale` settings: metres, and degrees rather than radians |
| `BoxGeometry`, `SphereGeometry`, `CapsuleGeometry`, `PlaneGeometry` | `shape`: `box`, `sphere`, `capsule` or `plane`, 1 metre across, sized by `scale` |
| `MeshStandardMaterial` | A game material from `set_material`: `colour`, `metalness`, `roughness`, `emissive`, `map`, `normal_map` and more |
| `MeshBasicMaterial`, `MeshLambertMaterial`, `MeshPhongMaterial`, `MeshToonMaterial`, `MeshMatcapMaterial` | The material's `type`: `basic`, `lambert`, `phong`, `toon` or `matcap`. `standard` is the default |
| `DirectionalLight`, `PointLight`, `SpotLight`, `RectAreaLight`, `HemisphereLight` | `light`: `directional`, `point`, `spot`, `rect_area` or `hemisphere` |
| A glTF file | A model asset. glTF's front is +Z, and Cashel turns it to face forward on import |
| The render loop | Cashel runs the game itself: scripts answer hooks such as `on_tick` |

## Models made as code

The `make_game_model` tool takes a three.js recipe, written as in any three.js project:

```js
import * as THREE from "three";

export const params = {
  height: { value: 1.2, min: 0.6, max: 2, step: 0.1, label: "Height" },
};

export default function build(p) {
  const scene = new THREE.Scene();
  const wood = new THREE.MeshStandardMaterial({ color: 0x8a5a33, roughness: 0.8 });
  const post = new THREE.Mesh(new THREE.BoxGeometry(0.15, p.height, 0.15), wood);
  post.name = "oak_post";
  post.position.y = p.height / 2;
  scene.add(post);
  return { scene };
}
```

- `params` gives one slider for each number, so the builder can change the model without a new recipe.
- Work in metres with Y up, the model standing on y = 0, and give every part a `name`.
- The recipe has no files, network, clock or loaded pictures. Draw textures in code.

## Shaders

A material can use a shader written the three.js way, as `ShaderMaterial` fragment code kept in `shaders/<id>.glsl`, and a screen effect can be a ShaderToy-style `mainImage` shader. A surface shader can also hold a Godot-style `light()` function. See [Looks and shaders](https://docs.cashel.io/engine/looks/).

## Next

- [A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/)
- [Making games](https://docs.cashel.io/engine/making-games/)
