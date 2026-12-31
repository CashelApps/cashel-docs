---
title: "Pins"
description: "A pin places part of a screen over a thing in the world: a speech bubble, a name tag, a marker or a health bar over an enemy."
part: "making-games"
slug: "making-games/pins"
order: 167
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pins

A pin places part of a screen over a thing in the world: a speech bubble, a name tag, a marker or a health bar over an enemy. Read this guide when a label should follow something in the game.

Pins: put any element of a flat screen (the HUD or a menu) over a thing in the world, in a 2D or a 3D game: a speech bubble over whoever spoke (the `talk box` guide's line.object), a name tag, a quest marker, a health bar over an enemy, a price over a stall. c-at="villager": pins the element over that object (bind it, :c-at="line.object", to follow a value; `#` and a number, :c-at="'#' + foe", is the object in play a script knows by that number, a copy too); :c-at="z.at": pins it over a thing made in play: z is an item of kinds.\<id>, and line.object works the same; c-at="12, 3, -4": pins it over that place, x, y and in 3D z (bind a list, :c-at="[hit.x, hit.y, hit.z]"), for what has no object, such as the number over a last hit; c-at-height="2": lifts the spot that many metres (tiles in 2D) above the object's origin, such as over a head; --c-at-x, --c-at-y, --c-at-distance: where the spot is drawn in the screen's pixels, and how many metres it is from the camera: opacity: calc((20 - var(--c-at-distance)) / 5) fades it out from 15 to 20; [unseen]: is on it while the spot is behind the camera, off the picture or not in play; c-at-sight: asks whether anything solid stands between the camera and the spot (3D); [covered]: is on it while something does: hide it with [covered] { display: none }, or dim it. Sit it on the spot with position: absolute; left: var(--c-at-x); top: var(--c-at-y), and use transform: translate(-50%, -100%) to stand it above; hide it with [unseen] { display: none }, or show an arrow at the edge instead. The spot follows the object as it is drawn, moving smoothly, lifted at most 100 m; an object nothing draws (an empty marker in 3D) is always unseen, so pin a drawn one. A screen may ask for 256 spots and shows at most 32 at once; the rest are [unseen]. A moving pin costs its screen drawing time every frame, so show pins only while they matter (v-if on a value: near, fresh, hurt). Screens on things in the world don't pin.

```html
<style>.tag { position: absolute; left: var(--c-at-x); top: var(--c-at-y); } .tag[unseen] { display: none; }</style>
<p class="tag" c-at="hero" c-at-height="2.2">Hero</p>
```

Things made in play: `kinds.zombie` lists every object in play made from the object `zombie`, the original and each copy a script or spawner made, at most 256, in the same order on every machine. Each item is that object's state, as `objects.zombie` gives it, plus `at` (what to give `c-at`) and `mine` (true for the player's own body). Write `kinds['clock-key']` for an id that can't stand alone; a kind worked out at run time lists nothing. A script can hand a screen one thing too: put the handle of a thing in play (never what `game.spawn` just answered, which names the copy only in that call) in a state number and write `:c-at="'#' + me.lock.target"`. The `screen lists` guide has the other lists. A tag is as big over a far thing as over a near one, so fade it out, as this bar does by 40 m.

```html
<style>.bar { position: absolute; left: var(--c-at-x); top: var(--c-at-y); width: 48px; height: 6px; opacity: calc((40 - var(--c-at-distance)) / 10); } .bar[unseen], .bar[covered] { display: none; }</style>
<div class="bar" v-for="z in kinds.zombie" v-if="!z.mine" :key="z.at" :c-at="z.at" c-at-height="2.1" c-at-sight></div>
```

Design each for this game's own style, never a template, then run read_game screens `check` and take_game_screenshot with `screen` to see it.
