---
title: "Situations"
description: "Things that start happening near players, out of their sight (from format 164): situations/<id>.json, which set_situation adds or replaces by id and remove_situation takes away."
part: "game-files"
slug: "game-files/situations"
order: 399
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Situations

Things that start happening near players, out of their sight (from format 164): `situations/<id>.json`, which `set_situation` adds or replaces by id and `remove_situation` takes away. An object's `director` behaviour stages one near a player now and then, where nobody sees it appear, and takes what is left of it away unseen once it is over; a script stages one now with `game.stage`. The whole cast finds a place or none of it appears. An id is a lower-case word of at most 32 letters, digits and `_`; a game keeps at most 64.

```json situations/wolf_pack.json
{"cast": [{"copy": "wolf", "count": 3, "needs": "walkable"},
          {"copy": "deer_carcass", "within": 6}],
 "over": {"gone": "wolf"}, "longest": 600, "weight": 2}
```

- `cast`: 1 to 16 entries, at most 32 copies in all. Each has `copy`, the object of the game it copies; `count`, 1 to 16 (1 if absent); `needs`, words with spaces between among `walkable`, `road`, `off_road`, `floats`, `lean`, as `game.find_spot`'s; and `within`, how far from the situation's place it may stand, 0 to 200 tiles (metres in 3D), 10 if absent. The first entry's place is the situation's place. An entry with `road` faces along its lane and the others face that place.
- `over`, one of: `{"gone": "wolf"}`, once none of its copies of that object is in play; `{"mission": "caller"}`, once the mission its one copy of that object holds is passed, failed or closed; `{"seconds": 120}`, after that long, 1 to 3600.
- `longest`: it is over anyway after this many seconds, 1 to 3600 (600 if absent).
- `weight`: how often it is picked against the others, 1 to 100 (1 if absent).
