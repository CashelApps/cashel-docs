---
title: "set_axis"
description: "Change one part of a vector setting, its x, y or z, and keep its other parts, on one object or on every object a selection picks."
part: "game-files"
slug: "game-files/edits/set-axis"
order: 23
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_axis

Change one part of a vector setting, its `x`, `y` or `z`, and keep its other parts, on one object or on every object a selection picks. It can raise twenty crates by a metre without moving any of them sideways. `target` names the setting as `set_setting`'s does. Give `to` to set the part to one number on every object, or `by` to add to each object's own part (a negative `by` takes away). An object that doesn't set the vector itself starts from the value it plays with: the setting's default, or zeros for a position, turn or speed and ones for a scale or a 2D size. Any other vector an object doesn't set, such as a balance point the engine works out, is refused: give it the whole vector with `set_setting` first. Objects whose part is already the new number are left as they are. One undo puts every object back.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `axis` | `Axis` | yes | Which part: `x`, `y` or `z`. |
| `target` | `SettingTarget` | yes | Which vector setting. |
| `by` | number or null | no | How much to add to the part on each object. Give this or `to`. |
| `to` | number or null | no | The number the part becomes on every object. Give this or `by`. |
