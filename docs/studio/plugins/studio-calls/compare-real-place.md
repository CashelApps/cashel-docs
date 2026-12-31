---
title: "compare_real_place"
description: "Sets a scene built of a real place beside the map it was built from (a place read_real_place kept) and says what differs, biggest first, each difference with its fix and, for a building set's line, the edit that fixes it: a building on the map with none built, one built where the map has none…"
part: "plugins"
slug: "plugins/studio-calls/compare-real-place"
order: 18
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# compare_real_place

Sets a scene built of a real place beside the map it was built from (a place read_real_place kept) and says what differs, biggest first, each difference with its fix and, for a building set's line, the edit that fixes it: a building on the map with none built, one built where the map has none, an outline that overlaps the map's too little, the wrong storeys, height, roof shape or wall and roof colour; a mapped road with nothing built along it, or built too wide or too narrow for its tags; mapped trees and street furniture with nothing standing at them. It also runs the world's own checks on the buildings: doors the ground buries or leaves hanging, doors facing a wall, buildings with no way in, no street or a street cut off from the rest, the same facade repeated in view, streets of blank fronts whose style models no window, door or shop front, buildings standing in water, in one another or on a road, and things standing in a road's lanes. Answers how alike they are in numbers (buildings found, footprint overlap, storeys and roofs right, road metres and widths right, trees and furniture found), with a picture: the map and the scene from straight above side by side at one scale, the map's outlines over the scene and each difference numbered where it is; give located `photos` (kept with keep_reference_pictures, with where each was taken and the way it faces) to see the scene drawn from the same spot beside each, with how their skylines and looks differ. The look is measured in numbers (lightness, contrast, colourfulness, main colours, how flat, how much the game's art sheet palette covers): give `style`, the person's own words for the look they asked for, to judge the pictures against it. Give `at` and `origin` as the place's roads and ground were laid, and `area` to compare one part. It changes nothing: fix with the edits and tools it names, then compare again; the `real places` guide has the whole loop.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `area` (array or null): Compare only this part of the place, `[x0, z0, x1, z1]` metres in its frame; the whole place if left out.
- `at` (array or null): Where in the scene the place's origin went, `[x, z]` metres: the `at` its roads and ground were laid with; `[0, 0]` if left out.
- `most` (integer or null): How many differences and checks to list, biggest first (40 unless set, at most 120); every kind is still counted, and each kind of check has its first listed.
- `no_pictures` (boolean): Leave the pictures out, for a quick count.
- `origin` (array or null): The scene's origin, `[latitude, longitude]`, when the place was laid with an `origin` other than its own middle.
- `photos` (array): Up to 4 photos taken in the place, with where from: the scene is drawn from the same spot beside each.
- `place` (string, required): The real place, by the id read_real_place kept it under.
- `scene` (string or null): The scene it was built in; the scene the game starts in if left out.
- `style` (string or null): The look the person asked for, in their own words, to judge the pictures against ("low-poly, dark and rainy, neon signs").

Answers `CompareRealPlaceAnswer` in each compiled helper:

- `text`: its words.
- `place`, text: The real place.
- `scene`, text: The scene compared with it.
- `likeness`, any JSON: How alike they are.
- `differences`, a list of a real place difference: Where they differ.
  - `n`, a whole number: Its number.
  - `kind`, text: What kind of difference it is.
  - `says`, text: The difference, in words.
  - `fix`, text: How to fix it, in words.
- `more_differences`, a whole number: How many more differences there are than are listed.
- `ms`, a whole number: How long it took, in milliseconds.
