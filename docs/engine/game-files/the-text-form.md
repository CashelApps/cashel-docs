---
title: "The text form"
description: "Every game can also be written as plain text, with one fact per line and no line for a setting left at its default."
part: "game-files"
slug: "game-files/the-text-form"
order: 424
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The text form

Every game can also be written as plain text, with one fact per line and no line for a setting left at its default. It is the same game as its JSON files, just easier for a person or an AI to read and compare. This page shows a whole small game in text form.

The same game as canonical text: one fact per line, two-space nesting, settings at their defaults left out, and scripts, modules and plan text behind `| `. This example is a small game written that way:

```text
cashel game 8
id coin-dash
title "Coin Dash"

art
  palette #112233ff #ffeeddff
  style "cosy" "pixel art"
  references hero
  pixel-size 4
  sound-mood "bright, bouncy"

state health "Health"
  field hp "Hit points" int 0 10 = 3
  field mood "Mood" choice calm angry = "calm"
  field speed "Speed" number 0.0 20.0 step 0.25 = 5.0

input jump "Jump" key:space pad:south

rule fall "Gravity" script gravity order -1

asset hero sprite_sheet "Hero \"Pip\""
  content sha256:abababababababababababababababababababababababababababababababab
  source drawn
  licence "Own work"
  made-on 2026-09-26

script gravity
  | function on_tick() end

script player-move
  | local Deal = require(game.ReplicatedStorage.deal)
  | function on_tick(dt)
  | 	local x = 1
  |
  |   -- keep going
  | end
  |

module deal
  | local Deal = {}
  |
  | function Deal.coins(n)
  | 	return n * 2
  | end
  |
  | return Deal
  |

scene main "Main"
  object player "Player"
    script player-move
    set label = "the \\ hero"
    set position = vec(0.0, 2.5)
    set tint = #336699ff
    behaviour jump platformer.jump v1
      set double_jump = true
      set jump_height = 12.0
    state health
      set hp = 5
    bind sprite hero
    object shadow "Shadow"
  object coins "Coins"
    object coin-1 "Coin"
    object coin-2 "Coin"

scene boss "Boss room"
  object boss "Boss"
    set follows = object(player)
    behaviour chase topdown.chase v2
      set target = object(player)

plan goal "Goal"
  | Collect every coin.
  |
  | Then beat the boss.

plan empty "Later"
  |
```

A sound or music asset may add a `sound-facts seconds <n>` line: how long it lasts, more than 0 and at most 3600 seconds, as its importer read it, so a script's `Sound` knows its `TimeLength` and when one that plays once ends.

A video asset (from format 17) is AV1 in a WebM file, shown on game screens. It adds a `video-facts seconds <n> size <width> <height>` line, more than 0 and at most 3600 seconds and 1 to 1920 pixels on each side, ending `sound <id>` when one of the game's sound or music assets holds its sound, so a script's `VideoFrame` knows its `TimeLength` and `Resolution` and plays its sound from where it shows.

A picture or model the person imported (from format 58) may add `original sha256:<hex>`, naming the file as they gave it, kept beside the game when importing changed it, and `most-side <n>`, the most its pictures are kept on their longer side, 1 to 2048 pixels, as Unity's Max Size; a model may add `most-side picture <place> <n>` lines for one of its pictures by its place in the model's images, from 0. The game's copy is always made from the original at that size.

A tile set the person imported from a level (from format 123) may add `original sha256:<hex>` too, naming the level's files as its editor wrote them, kept beside the game so the level can be sent back to that editor. A tile set takes no `most-side`: only a picture or model does.

In a 3D game any other picture or model (from format 59), a painted or library picture or a model made as code among them, may add `most-side <n>` too: its pictures are drawn at most that many pixels a side and its file stays as it is. The world's `picture_most_side` and `picture_most_side_browser` set the same for every picture the game draws on each kind of device, each picture drawn at the least of them.

A picture a material's code drew (from format 98) may add `picture-recipe sha256:<hex> picture <name>`, ending `seed <n>` for a variant: the recipe file `<hex>.recipe.json` beside the game's pictures, and the picture in it, a lower-case name of at most 32 characters such as `map`. The picture's file stays the picture, and not every code-made picture has a recipe; a build whose world `picture_recipes` switch is on carries the recipe instead, a smaller download, and draws the picture as the game opens.

A model may be a recipe (from format 147): a small list of steps with settings that are ranges or picks, and the seeds the game keeps of it, each a different tree, rock or building, which each player's machine builds from the recipe. The code of a model gives one with `scenery` (`make_model`), and the Studio measures it: the asset's lines add `scenery <version>` with the recipe's JSON behind `| ` under it (at most 16384 bytes), then one `scenery-variant <seed> low <x> <y> <z> high <x> <y> <z> solid <print> meshes <corners> <triangles> ...` line for each kept model, 1 to 32 of them. A game packed to download its models built says `file sha256:<hex>` before `meshes`. The file (`content`) is the first of them. An object with that model shows one of them, the same for every player; its `model_variant` setting names one instead, and one with `breakable` always shows the first, which its pieces are cut from.

Any picture or model (from format 99) may add `exact-pictures`: a build to publish keeps its pictures exactly as the game has them. Without it, a build may keep a model's pictures that have no see-through parts as JPEG where the model looks the same, which makes the build much smaller, as Unity's and Unreal's compressed textures and Godot's lossy import do. Keep it for pictures where JPEG's slight blur would show, such as fine text or pixel art. It changes nothing the game draws in the Studio.

A model the person imported (from format 113) may add `as-is-pictures`, in place of a most-side: the game keeps the model as its file gave it, with pictures up to 8,192 pixels on a side, and every computer draws each picture as big as it takes, never bigger than the file's. A computer that can't take all of a picture draws it smaller, as one that takes 2048 draws a fast model's, and still opens the game. Unity, Unreal and Godot import a texture at its own size unless a max size is set; this is that, for one model. A fast model, without it, keeps its pictures within 2048 and loads quicker.

A model made as code keeps the values it was made with as `recipe-param` lines: a number, `true` or `false`, and (from format 171) a colour or the option a choice holds, written bare, such as `recipe-param "coat" #8a5a2b` or `recipe-param "roof" gable`. A colour is `#` and six lower-case hex digits; an option's name is 1 to 64 letters, digits or `_`, starting with a letter, and never `true` or `false`. A game moves to that format only when a made model first keeps one.

Any asset (from format 121) may keep the words of its asset card, which the Marketplace's search reads when the game or a pack is published: `card title "Red oil barrel"` (3 to 60 characters), `card line "..."` (one line of at most 140), `card description "..."` once for each of its lines (at most 2000 characters in all), `card category props/industrial`, `card style realistic`, `card tags barrel metal rust` (3 to 15 tags), `card own-word "oil drum"` for each of at most 5 words of the builder's own, `card setting modern`, `card mood gritty`, `card use prop` (hero, prop, background or interface), `card game-kinds shooter` (at most 5) and `card part "lid"` for each part or variant (at most 20). A bare `card` is a card with nothing written yet. The keys are the Marketplace's own lists; the game keeps any key written as a key, and the Studio checks them against the lists when the words are saved and again at Send. What the Studio measured from the file (its size, triangles, seconds and the rest) is never written here.
