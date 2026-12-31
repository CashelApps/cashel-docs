---
title: "MaterialVariant"
description: "One of the game's materials, which MaterialService:GetMaterialVariant returns."
part: "scripting"
slug: "scripting/familiar-object-names/materialvariant"
order: 92
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MaterialVariant

One of the game's materials, which `MaterialService:GetMaterialVariant` returns. Setting one of its values changes everything that wears the material from the end of the tick, as `game.set_material_setting` does, and it reads back as set at once. The change is game state: every player sees it, a save, a replay and a rollback keep it, and a restart undoes it. A value outside its range stops with an error and changes nothing. To change one object alone, set that object's `Color`, or its `material` setting.

- `.Name` (string): The material's name.
- `.Color` (Color3, settable): Its colour, which its pictures are tinted by.
- `.Transparency` (number, settable): How see-through it is, 0 to 1, for a material drawn see-through.
- `.Metalness` (number, settable): How metallic it is, 0 to 1.
- `.Roughness` (number, settable): How rough it is, 0 (a mirror) to 1 (chalk).
- `.EmissiveTint` (Color3, settable): The colour it glows; black for no glow.
- `.EmissiveStrength` (number, settable): How brightly it glows: 1 as its colour is, more for a glow that blooms.
- `.StudsPerTile` (number, settable): How far its pictures go before they repeat, in metres.
- `:GetAttribute(name: string)`: Any of the material's settings by its key, such as `"normal_scale"`, as `game.material_setting` reads it; a vector is a Vector3.
- `:SetAttribute(name: string, value: any)`: Changes any of the material's settings that may change while the game plays, by its key: a number, true or false, text, a `Vector2`, a list of numbers or a `Color3`; nil gives the game's own back. One that can't, such as its pictures, stops with an error that says why.
- `:IsA(class: string)`: True for `"MaterialVariant"` and `"Instance"`.
