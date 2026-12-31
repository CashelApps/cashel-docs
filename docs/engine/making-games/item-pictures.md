---
title: "Item pictures"
description: "This guide draws a game's items on screens as they look in the game, or as dark outlines of things not found yet."
part: "making-games"
slug: "making-games/item-pictures"
order: 162
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Item pictures

This guide draws a game's items on screens as they look in the game, or as dark outlines of things not found yet. Use it for recipe books, codex pages, bestiaries and shops.

Item pictures: a screen draws a game object as it looks, live in 3D: \<c-model object="axe"> draws the object with id axe with all its parts, models, materials and colours, one kept out of play with `set template = true` too. \<c-model :item="player.crafting.making"> draws whichever item type a value names, as crafting.making holds one (its number in play plus one; 0 draws nothing), so one box follows the value. silhouette="#2b2118" draws it flat in exactly that colour (black when bare), for a recipe not made yet, a relic not found or a creature not met; outline="2px #f4e3c1" rings what the box draws evenly round any shape, up to 16 pixels of its picture wide. Bind them to the game's own state so the page is never rewritten: :silhouette="book.found.club ? false : '#2b2118'" shows the club in colour once the game sets found.club (a bound false takes the attribute away), and write "???" for its name the same way. Keep what is found in a declared state the game's rules or scripts set, so saves, online play and replays keep it. tint="#c9b183" shows it in another colour before it is chosen, as if its own `material_tint` were that one (a piece inside that sets its own keeps it): a gun's finish, a dyed coat, a team's kit; bind it as :tint="shop.colour". children="none" draws the object without the objects inside it, so each can have a box or a tint of its own. A pixel-art box (image-rendering: pixelated, sized in art pixels and scaled up) gets a hard-edged silhouette and outline, whole pixels only. camera-orbit and auto-rotate frame it as for any model; \<c-mesh> in a \<c-scene> takes object, item, silhouette and tint, \<c-group> tints all it holds, and \<c-scene> takes outline and, with no camera of its own, camera-orbit and auto-rotate, framing the meshes marked `frame` (all when none is), so parts can come and go on a gun, a car or a character without the picture jumping. In a flat 2D game show an item's picture asset with \<img> and filter: brightness(0) for a black silhouette. For what a bag or chest holds, bind place.id or place.picture from its pack (the `drag and drop` guide). Design every page for this game's own style, never a template, then run read_game screens `check` and take_game_screenshot with `screen` to see it.
