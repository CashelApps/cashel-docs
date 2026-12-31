---
title: "Loot (loot)"
description: "Fills its object's pack from a loot table as it comes into play: each entry has a chance and how many."
part: "game-files"
slug: "game-files/behaviours/loot"
order: 460
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Loot (loot)

Fills its object's pack from a loot table as it comes into play: each entry has a chance and how many. Rarer things get a lower chance. Once emptied, it fills again after a while. Give the object a pack too.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `chance_1` | Item 1 chance | whole number, 1 to 100 | `50` |  | The chance, out of 100, that it holds this item each time it fills. |
| `chance_2` | Item 2 chance | whole number, 1 to 100 | `50` |  | The chance, out of 100, that it holds this item each time it fills. |
| `chance_3` | Item 3 chance | whole number, 1 to 100 | `50` |  | The chance, out of 100, that it holds this item each time it fills. |
| `chance_4` | Item 4 chance | whole number, 1 to 100 | `50` |  | The chance, out of 100, that it holds this item each time it fills. |
| `item_1` | Item 1 | an object in the scene | none |  | An item it may hold. Leave it empty for fewer entries. |
| `item_2` | Item 2 | an object in the scene | none |  | An item it may hold. Leave it empty for fewer entries. |
| `item_3` | Item 3 | an object in the scene | none |  | An item it may hold. Leave it empty for fewer entries. |
| `item_4` | Item 4 | an object in the scene | none |  | An item it may hold. Leave it empty for fewer entries. |
| `least_1` | Item 1 fewest | whole number, 1 to 100000 | `1` |  | The fewest it holds when it holds this item. |
| `least_2` | Item 2 fewest | whole number, 1 to 100000 | `1` |  | The fewest it holds when it holds this item. |
| `least_3` | Item 3 fewest | whole number, 1 to 100000 | `1` |  | The fewest it holds when it holds this item. |
| `least_4` | Item 4 fewest | whole number, 1 to 100000 | `1` |  | The fewest it holds when it holds this item. |
| `most_1` | Item 1 most | whole number, 1 to 100000 | `1` |  | The most it holds when it holds this item. |
| `most_2` | Item 2 most | whole number, 1 to 100000 | `1` |  | The most it holds when it holds this item. |
| `most_3` | Item 3 most | whole number, 1 to 100000 | `1` |  | The most it holds when it holds this item. |
| `most_4` | Item 4 most | whole number, 1 to 100000 | `1` |  | The most it holds when it holds this item. |
| `refill` | Fills again after | number, 0 to 86400 | `300.0` | yes | How long after it is emptied it fills again, in seconds. 0 never fills again. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `loot.wait` | keeps it; the object must carry it | its own object | The time until it fills again. |
| `loot.fills` | keeps it; the object must carry it | its own object | How many times it has filled. |
