---
title: "Building tool (build.tool)"
description: "Lets a player build: shows where the chosen piece goes, places it, and takes their own pieces down."
part: "game-files"
slug: "game-files/behaviours/build-tool"
order: 429
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Building tool (build.tool)

Lets a player build: shows where the chosen piece goes, places it, and takes their own pieces down.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `cell` | Cell width | number, 1 to 10 | `3.0` |  | Metres across one square of the building grid. |
| `claim` | Claim | number, 0 to 100 | `0.0` |  | Metres round each piece in which nobody else may build. 0 lets anyone build anywhere. |
| `doorway` | Doorway | an object in the scene | none |  | The building piece copied for doorways. |
| `eye_height` | Eye height | number, 0 to 3 | `0.6` |  | Metres from the player's middle up to where they look from. |
| `floor` | Floor | an object in the scene | none |  | The building piece copied for floors. |
| `foundation` | Foundation | an object in the scene | none |  | The building piece copied for foundations. |
| `next` | Next piece | an input action's id | `"next_piece"` |  | The input that chooses the next kind of piece. |
| `others_take_down` | Others may take down | yes or no | `false` |  | Whether a player may take down pieces someone else built. |
| `pays_with` | Pays with | one of `items`, `keys`, `points` | `"items"` |  | What the pieces' cost is taken from. |
| `place` | Place | an input action's id | `"fire"` |  | The input that places the chosen piece. (Needed control.) |
| `put_away` | Put away | an input action's id | `"put_away"` |  | The input that puts the tool away and takes it out again. |
| `raft` | Raft | an object in the scene | none |  | The building piece copied for raft decks. |
| `reach` | Reach | number, 1 to 30 | `6.0` |  | How far away, in metres, a piece can be placed. |
| `roof` | Roof | an object in the scene | none |  | The building piece copied for roofs. |
| `stairs` | Stairs | an object in the scene | none |  | The building piece copied for stairs. |
| `storey` | Storey height | number, 1.5 to 10 | `2.8` |  | Metres from one floor to the next. |
| `take_down` | Take down | an input action's id | `"take_down"` |  | The input that takes down the piece aimed at. |
| `thickness` | Thickness | number, 0.05 to 1 | `0.2` |  | Metres through a floor or a wall. |
| `wall` | Wall | an object in the scene | none |  | The building piece copied for walls. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `build_tool.choice` | keeps it; the object must carry it | its own object | Remembers the kind of piece chosen. |
| `build_tool.refused` | keeps it; the object must carry it | its own object | Says why the last piece was refused. |
| `build_tool.placed` | keeps it; the object must carry it | its own object | Counts the pieces placed. |
| `build_tool.away` | keeps it; the object must carry it | its own object | Remembers whether the tool is put away. |
| `build_tool.asked` | keeps it; the object must carry it | its own object | Remembers that it asked for its preview. |
| `look.yaw` | reads it when carried | its own object | Aims where the player looks. |
| `look.pitch` | reads it when carried | its own object | Aims where the player looks. |
| `inventory.items` | changes it when carried | its own object | Pays for pieces when they cost things collected. |
| `inventory.keys` | changes it when carried | its own object | Pays for pieces when they cost keys. |
| `score.points` | changes it when carried | its own object | Pays for pieces when they cost points. |
| `controls.held` | reads it when carried | its own object | Places and takes down nothing while its player is held still. |
