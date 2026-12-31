---
title: "Recipe (recipe)"
description: "How to make this object's item: what it takes, the tool, the workbench and how long."
part: "game-files"
slug: "game-files/behaviours/recipe"
order: 474
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Recipe (recipe)

How to make this object's item: what it takes, the tool, the workbench and how long. A player with a pack makes it by pressing the craft control, all or nothing; or it is made in the world with no menu, by two of its ingredients striking each other or by a workbench from what lies on it. Put it on an object with the item behaviour.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `at` | Workbench | an object in the scene | none |  | The object the maker must stand near, such as a workbench or a campfire; any copy of it works. Made by a strike, the two things must meet this near it, as hot metal is struck on an anvil. Empty can be made anywhere. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `craft` | Craft control | an input action's id | `"craft"` |  | The control that makes it. Recipes can share one: the first the maker can make, by recipe id, is made. Fixed while the game plays: others read it from the game itself, not from the one object. (Needed control when `made` is `"craft"`.) |
| `made` | Made by | one of `craft`, `struck`, `bench` | `"craft"` |  | How it is made. `craft`: a player with a pack presses the craft control and it is made from their pack. `struck`: two things lying loose strike each other, such as a rock thrown at a log, and it is made where they met from what the two hold; both must take part, as an ingredient or as the tool. `bench`: its workbench makes it from the things lying within the workbench's reach; give that object the workbench behaviour. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `makes` | Makes | whole number, 1 to 10000 | `1` |  | How many one making gives. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_1` | Ingredient 1 | an object in the scene | none |  | An item it uses up. Leave it empty for fewer ingredients. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_1_amount` | Ingredient 1 amount | whole number, 1 to 100000 | `1` |  | How many of it. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_2` | Ingredient 2 | an object in the scene | none |  | An item it uses up. Leave it empty for fewer ingredients. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_2_amount` | Ingredient 2 amount | whole number, 1 to 100000 | `1` |  | How many of it. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_3` | Ingredient 3 | an object in the scene | none |  | An item it uses up. Leave it empty for fewer ingredients. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_3_amount` | Ingredient 3 amount | whole number, 1 to 100000 | `1` |  | How many of it. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_4` | Ingredient 4 | an object in the scene | none |  | An item it uses up. Leave it empty for fewer ingredients. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `needs_4_amount` | Ingredient 4 amount | whole number, 1 to 100000 | `1` |  | How many of it. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `reach` | Reach | number, 0.1 to 100 | `3.0` |  | How near the workbench the maker must stand, in tiles (metres in 3D). Fixed while the game plays: others read it from the game itself, not from the one object. |
| `seconds` | Takes | number, 0 to 3600 | `0.0` |  | How long making it takes, in seconds. The maker stays by the workbench; walking away stops it, taking nothing. A workbench making it from what lies on it takes this long too, and stops if a thing it needs is taken away. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `strike` | Strike speed | number, 0 to 1000 | `5.0` |  | For `struck`, how fast the two things must meet, in tiles (metres in 3D) a second, so a tap or a drop makes nothing and a throw does: something dropped from waist height lands at about 4. Fixed while the game plays: others read it from the game itself, not from the one object. |
| `tool` | Tool | an object in the scene | none |  | An item the maker must carry in an ordinary slot or whole in either hand or stowed, such as a hammer. It is kept, and wears by one use only when making succeeds. An ingredient spent by the recipe cannot also be its tool. Made by a strike, the tool is one of the two things that met, such as a chisel thrown at a boulder; made by a workbench, it lies on the workbench or is carried by a player standing by it. Empty needs no tool. Fixed while the game plays: others read it from the game itself, not from the one object. |
