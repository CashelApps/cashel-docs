---
title: "Your tools"
description: "The builder can have buttons of their own in Cashel Studio's 3D viewer, its game window and their menus, such as one that takes a car apart."
part: "making-games"
slug: "making-games/your-tools"
order: 90
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Your tools

The builder can have buttons of their own in Cashel Studio's 3D viewer, its game window and their menus, such as one that takes a car apart. This guide shows how the assistant adds one, what a button can do with no code and how to write one that does more. Read it when a builder wants to do something themselves with one press.

Your tools: make_studio_tool adds a button of the person's own to the Studio, with no plugin to make, add or switch on. When the person wants to see or do something themselves, as often as they like, give them a button instead of doing it once for them: "I want to see inside the car" is a Take apart button, "let me place trees by hand" a brush. If they want it done once, do it.

Where a tool can stand (`places`, one or more):

| Place | Where it is | What `code` gets as `input.handed` beside `game` |
|---|---|---|
| `viewer` | the bar under the 3D viewer, whenever it shows an object, a model or an animation | `viewer` |
| `game_window` | the tool strip of the game window | nothing more |
| `object_menu` | the menu that opens on an object in the game window | `object`, `spot` |
| `ground_menu` | the menu that opens on empty ground in the game window | `spot` |
| `landscape_viewer` | the bar of the viewer that shows a landscape | `viewer` |
| `effect_viewer` | the bar of the viewer that shows an effect | `viewer` |
| `palette` | the list that opens with Mod+K | nothing more |
| `chat` | the commands the chat box lists after a slash | nothing more |

1. With no code: look in `does` first. The 3D viewer does these by itself, for every model, and a second press puts back what the first one changed:

| `does` | What it does | `args` |
|---|---|---|
| `play` | plays what is stopped, and holds what is playing | `clip` (a name, at most 120 characters): the animation to play, by its name; the one chosen when left out; `speed` (a number from 0.1 to 4): how fast, 1 when left out; `loop` (`true` or `false`): whether it goes round again; as the viewer is set when left out |
| `pause` | holds what is playing |  |
| `restart` | starts again from the beginning |  |
| `frame` | brings the subject back into view | `parts` (a list of 1 to 64 names of the model's parts, as the viewer lists them): the parts to come close to; the whole subject when left out |
| `spin` | turns the subject slowly, or stops turning it |  |
| `grid` | shows or hides the floor's grid |  |
| `wireframe` | shows or hides the model's wires |  |
| `bones` | shows or hides the model's bones |  |
| `picture` | saves a picture of what the viewer shows |  |
| `take_apart` | takes a 3D model apart: its parts glide out and hang in the air, and glide back at the next press (version 35) | `spread` (a number from 0.25 to 3): how far apart, 1 when left out; more leaves more air between the parts; `along` (one of `out`, `x`, `y`, `z`): which way they go: `out` from the middle (when left out), or along one line, as a stack of parts reads best; `parts` (a list of 1 to 64 names of the model's parts, as the viewer lists them): only these parts come away; every main part when left out; `detail` (one of `main`, `all`): `main` keeps small pieces with the part they belong to, `all` takes every piece away; `main` when left out; `names` (`true` or `false`): whether each part's name stands by it, true when left out; `one_by_one` (`true` or `false`): whether they come away one after another rather than together; `seconds` (a number from 0 to 10): how long it takes, 1.4 when left out |
| `hide_parts` | hides some of a 3D model's parts, or shows them again, such as a car's doors and roof (version 35) | `parts` (a list of 1 to 64 names of the model's parts, as the viewer lists them, needed): the parts to hide |
| `only_parts` | shows only some of a 3D model's parts, or all of them again (version 35) | `parts` (a list of 1 to 64 names of the model's parts, as the viewer lists them, needed): the parts to leave on show |
| `look_from` | looks at the subject from one side (version 35) | `yaw` (a number from -180 to 180, needed): the side it is seen from, in degrees: 0 the front, 90 the right, -90 the left, 180 the back; `pitch` (a number from -89 to 89): how far above it is seen from, in degrees, 0 when left out; `zoom` (a number from 0.1 to 10): how close, 1 when left out, which shows all of it |

`{"label": "Open the car", "does": "hide_parts", "args": {"parts": ["Roof", "Door left", "Door right"]}}` opens one car. A button that names parts shows only on models that have one of them, so read the model's part names first; `take_apart` with no `parts` works on every model with more than one part. A viewer never changes the model or the game.

2. With code: when `does` has no word for it, write `code`, whose `run(input)` does it. This one, in `object_menu`, lifts what the person right-clicked:

```luau plugin-tool
function run(input)
  local id = input.handed.object
  for _, object in studio.read_scene({}).objects do
    if object.id == id then
      local x, y, z = table.unpack(object.position)
      studio.edit_scene({ edits = { { object = id, position = { x, y + 1, z } } } })
      return { says = `{object.name} is a metre higher.` }
    end
  end
  return { says = "Pick something in this scene first." }
end
```

`studio.read_scene({})` and `studio.edit_scene({ edits = {...} })` read and move the scene's objects; `studio.read_game`, `studio.query_game`, `studio.read_game_file` and `studio.apply_game_edits` take what the tools of those names take. Everything one press changes is one change, which one Undo takes back. `says` is one short sentence the person reads. It has no internet, files or plays. Use what the person picked (`input.handed.object`, or `input.handed.viewer.subject` in a viewer), never one object's id written into the code, so it works everywhere.

3. A click or a brush: in the game window a tool can take the pointer. `pointer` is `click` for one spot, `drag`, `path` or `paint` for a stroke, and `on` is `ground` or `objects`. Its code reads `input.arguments.pointer.strokes[1].points`, or `input.arguments.pointer.picked[1].point` for a click. With `preview` it also runs while they drag, with `input.arguments.pointer.preview` true: answer `drawings` then, such as `{ kind = "ring", at = point, radius = 2 }`, and change nothing.

4. Trying it: `try_it` runs code on a copy of the game and says what it would change. Fix what it says, by giving the tool's `id` with its new `code`.

5. Telling the person: say in one sentence where the button is and what it does. The person keeps their tools in the Your tools tab: they rename, move, switch off and remove them there. Set `every_game` or a `key` only when they ask; a `key` in the viewer needs Shift or Alt, since the viewer uses most plain letters itself. Give an `icon` the bar doesn't have already: `blocks` suits taking apart, and `layers` is the viewer's own side panel.

6. Changing one: `read` gives one tool whole, with its `code`: read it before you change code you didn't write in this chat. `put_back` brings back a tool as it was before its last change or removal, the person's changes in the tab included.

When a tool needs a window of its own, files, the internet, a store of its own or other people to use it, it is a plugin: read the `plugins` guide.
