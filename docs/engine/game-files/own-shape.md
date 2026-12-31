---
title: "What the art sheet's own shape leaves to the game"
description: "A game's art sheet can give every part of a world one style, such as low-poly or toon."
part: "game-files"
slug: "game-files/own-shape"
order: 497
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# What the art sheet's own shape leaves to the game

A game's art sheet can give every part of a world one style, such as low-poly or toon. When none of those styles is the look you want, set its shape to own and choose each part's look yourself. This page lists every part, what to set for it, and how it looks when you set nothing.

The art-direction sheet's `shape` gives every part of a game one style. When none of its styles is the look a game wants, `own` gives no part a style: each part below draws as the game's own setting says, or as the last column says where the game sets nothing. The sheet's `detail`, `colours`, `mood` and `pixel_size` still count.

| Part | What the shape decides | With `own`, set | When nothing is set |
|---|---|---|---|
| The ground's surfaces | the style each ground type is drawn in | `ground_surfaces` | toon when every lit material of the game is toon, else realistic; an `all: style ...` entry chooses one, and a material named after a ground type draws it in the game's own look |
| Buildings' surfaces | the style the walls, roofs and doors of generated buildings are drawn in | `building_surfaces` | toon when every lit material of the game is toon, else realistic; an `all: style ...` entry chooses one, and a material named by a style or made under a finish's id draws it in the game's own look |
| Rooms behind buildings' windows | whether the light in them falls in steps, and how much of a window's own glass shows by day | `building_rooms`, `style_glass_material` | lit smoothly behind clear glass; a glass material of a style's own draws its windows in the game's own look, and `building_rooms` false leaves them plain |
| Grass and ground cover | how the blades are drawn | `material`, `cover_look` | realistic blades, or pixel tufts at a `pixel_size` of 2 or more; the terrain's `material` chooses by its type |
| Roads | how the carriageway, kerbs and pavements are shaped | `road_style` | realistic |
| Fine detail | how much is kept when the sheet's `detail` says nothing: how many windows a building has, how deep they sit, how fine its trim is, and how much a made model is asked for | the sheet's `detail`, `style_bay_width`, `style_window_depth` | all of it, or half for a made model when every lit material of the game is toon |
| Models made for the game | the style their surfaces are drawn in, and how they are checked | `style` in the model's own surfaces, `own_materials_look` | toon when every lit material of the game is toon, else realistic; drawn as the model gives them until `own_materials_look` names a material to take the style of |
| Ink lines, and what follows them | the world's outlines, and with them whether rain, and the splashes and driving effects left on `auto`, are a cartoon's | `outline`, `outline_thickness`, `water_splash_look`, `driving_effects_look` | no ink lines; `auto` follows the world's own outlines, pixels and toon materials |
| Water | how the sea, lakes and rivers are drawn: their waves, their foam and spray, and the edge at the shore | `water_look`, `water_shader` | as the world itself is drawn: pixel art's at a `pixel_size` of 2 or more, a cartoon's with ink lines or mostly toon materials, low-poly with mostly `flat_shading` materials, else realistic |
| Pixel art | whether the picture is drawn in big pixels | the sheet's `pixel_size` | drawn smooth |
| Plain words | the letters a game's `text` objects, notes and subtitles are written in when none are chosen | `text_font` | Outfit, the Studio's own font, or blocky pixel capitals at a `pixel_size` of 2 or more; the family name of one of the game's own fonts writes them in that |
| Restyling a place | whether a restyle takes off the `road_style` and ground style the game has | `keep_own_looks` in restyle_place | both stay as the game has them; under another shape `keep_own_looks` keeps them |
| Dressing models read from above | how the materials made for them are lit | `dress_materials` in restyle_place | lit smoothly, as a realistic one |
| Pictures painted from words | the style the painter is asked for | the sheet's `style_words`, the sheet's `palette` | only the words the picture is asked for in |
| Models found in the free libraries | which looks a search keeps to | `filters.looks` in find_asset_packs | every look |
| The Marketplace's search | which listings are said to fit the game's style | `query` in search_marketplace | none is favoured for its style |

Every other look (soft edges, the colour curve, the sky, particles and the rest) is a setting of its own that the shape never chose; the list of "pick one" lists says how a game makes its own of each.
