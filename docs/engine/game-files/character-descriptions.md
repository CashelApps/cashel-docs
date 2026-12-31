---
title: "Character descriptions"
description: "A character description builds a character, creature or thing from choices, the way a character creator does: body, face, hair, clothes and colours."
part: "game-files"
slug: "game-files/character-descriptions"
order: 390
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Character descriptions

A character description builds a character, creature or thing from choices, the way a character creator does: body, face, hair, clothes and colours. It works for things too, such as a weapon with a scope or a horse with its tack.

A character description is a character, creature or thing as its choices (from format 42), the way a character creator lets a player pick a body, a face, hair, clothes and colours; an object that wears it is drawn from those choices. It is not for characters only: a weapon with a scope and a grip, a horse with tack and a vehicle's kit are descriptions too. `set_character` adds or replaces one by its id and `remove_character` takes it away. Its `definition` names its `base` model asset and may set its `scales` (`height`, `width`, `depth`, `head`, `body_type`, `proportion`, `leg_length`, `arm_length` and `build`, each 1 for the base as it was made, read under Roblox's `HeightScale`, `WidthScale`, `DepthScale`, `HeadScale`, `BodyTypeScale` and `ProportionScale` too), its `shapes` (the base model's own shape sliders by name, each 0 to 1), its `parts` (each slot's part assets in order, the first nearest the body), its `colours` (a colour for each named region) and its `layers` (pictures laid over regions, each its `picture`, `region` and optionally its `tint`, `opacity` and where it lies, `at`).
- A size is 0.1 to 10, a shape and an opacity 0 to 1, and a layer lies inside its region. A description has at most 256 of each of shape sliders, slots, parts in a slot, coloured regions and layers, each name at most 128 bytes with no control character, and is at most 16000 bytes as JSON. A field it doesn't have is refused. Every slider is kept to the nearest thousandth. A game holds at most 1024 character descriptions.
- A game moves to format 42 when it first holds a character description, in the same change; removing every one keeps format 42.
- A region's colour written as a colour multiplies its picture, which can only darken a painted one. One written `{"tone": "#rrggbb"}` sets the picture's average to that colour and keeps its shading, freckles and muscle lines, so a painted skin can go paler or darker, and moves the game to format 106 in the same change. A description that only multiplies stays at format 42.
- Each is the file `characters/<character>.character.json`; writing the file sets the description and deleting it removes it. In the text form each is a `character <id>` block after the small networks, holding the same JSON behind `| `.
