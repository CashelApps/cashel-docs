---
title: "Hot (hot)"
description: "Something that heats and cools, and in 3D glows as hot metal does at its heat: an ingot fresh from the forge, a horseshoe on the anvil, embers, a stone by the fire."
part: "game-files"
slug: "game-files/behaviours/hot"
order: 455
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Hot (hot)

Something that heats and cools, and in 3D glows as hot metal does at its heat: an ingot fresh from the forge, a horseshoe on the anvil, embers, a stone by the fire. It cools towards the air by itself and warms towards a burning heat source's temperature while it lies within that heat's reach for things (heats_within). It glows dull red from about 550 °C, orange near 1,000 °C and yellow past 1,200 °C, in every art style, and is dark below 450 °C. A script's game.set_glow shows over it, and its heat holds, until the script gives the glow back with nil. Scripts and screen text read and set its heat, such as {object.hot.heat}.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `air` | Air | whole number, -100 to 3000 | `20` |  | The heat it cools towards, °C: a mild day's 20, a frozen night's -20. |
| `cools` | Cools in | number, 0.05 to 86400 | `30.0` | yes | Seconds for the gap between its heat and the air's to halve as it cools: about 30 for a small ingot, minutes for a big casting. |
| `glow` | Glow | number, 0 to 100 | `1.0` | yes | How brightly it glows at its heat: 1 as real hot metal does, which daylight drowns below about 1,000 °C; 5 to 20 reads at a glance in sunshine; 0 glows not at all. |
| `heats` | Heats in | number, 0.05 to 86400 | `10.0` |  | Seconds for the gap between its heat and a fire's to halve while it lies in one. |
| `starts_at` | Starts at | whole number, -100 to 3000 | `20` |  | Its heat when play starts or it is made, °C: 20 for the air's, about 1,200 for a bar fresh from a furnace. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `hot.heat` | keeps it; the object must carry it | its own object | Its heat now, °C. |
