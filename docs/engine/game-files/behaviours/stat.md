---
title: "Bar (stat)"
description: "A bar the game names, such as stamina, mana or a shield: whole points from 0 to its most, that fall and rise over time, wait after any fall before rising, and hurt another bar while empty."
part: "game-files"
slug: "game-files/behaviours/stat"
order: 482
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Bar (stat)

A bar the game names, such as stamina, mana or a shield: whole points from 0 to its most, that fall and rise over time, wait after any fall before rising, and hurt another bar while empty. A screen text shows it, such as {player.stamina.points}; anything that lowers \<name>.points spends it. With `runs` it works on health or armour instead: health that comes back, a shield that refills.

Other name: `stamina`.

Other name: `mana`.

Other name: `energy`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `empty_hurts` | Empty hurts | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar that loses points while this one is empty, such as health. Empty hurts nothing. |
| `empty_hurts_by` | Empty hurts by | number, 0 to 1000000 | `1.0` |  | Points a second the other bar loses while this one is empty. |
| `falls` | Falls | number, 0 to 1000000 | `0.0` | yes | Points it loses a second, all the time. 0 never falls. |
| `most` | Most | whole number, 1 to 1000000 | `100` |  | The most it holds. Lowered in play, its points come down to it. |
| `name` | Name | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | What the bar is called, such as stamina. Its points are kept as \<name>.points, and a script reads or changes this bar's settings by this name, as game.set_setting(me, "most", 120, "stamina") does. |
| `resets` | Starts again each round | yes or no | `false` |  | Whether a new round of the world's `match` puts it back to `start`, as stamina or a round's own count is. Off keeps it all match long, as a kills count or a wave game's score is. |
| `rises` | Rises | number, 0 to 1000000 | `0.0` | yes | Points it wins back a second. 0 never rises. Other name: `regen`. Points a second. |
| `rises_after` | Rises after | number, 0 to 600 | `0.0` | yes | Seconds after it last fell, by anything but its own falls, before it rises again. Other name: `regen_delay`. Seconds after it last fell. |
| `runs` | Runs | a name the game gives its shared state, such as `stamina`: 1 to 64 lower-case letters, digits or `_`, starting with a letter; empty for none | `""` |  | The bar whose points its rules work on instead of its own: `health` for health that comes back, `armour` for a shield that refills. It rises to that bar's own most; `most` and `start` here are not used. Empty runs its own. Other names: `regenerates`, `refills`. The bar it works on: health or armour. |
| `start` | Starts at | whole number, 0 to 1000000 | `100` |  | What it holds when the game starts, up to its most. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `<name>.points` | keeps it; the object must carry it | its own object | Its points. |
| `<name>.wait` | keeps it; the object must carry it | its own object | Counts down the time before it rises. |
| `<name>.was` | keeps it; the object must carry it | its own object | What it held at the end of the last tick, to notice a fall. |
| `<empty_hurts>.points` | changes it when carried | its own object | The bar it hurts while empty. |
| `<runs>.points` | changes it when carried | its own object | The bar it runs. |
