---
title: "Screen lists"
description: "A screen can show a row for each player, a tag for each enemy or a line for each stop on a route, and it fills itself as they come and go."
part: "making-games"
slug: "making-games/screen-lists"
order: 168
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Screen lists

A screen can show a row for each player, a tag for each enemy or a line for each stop on a route, and it fills itself as they come and go. This guide has the lists, how to put them in order and how a script keeps one of its own. Read it before making a scoreboard, a party list or a route on a map.

Screen lists: v-for repeats an element for each thing in a list, so a scoreboard, a row of party members or a tag over each enemy fills itself as things come and go, with no script and no row written for each.

Things in play, at most 256 in a list:
- `players`: every player's own body, in seat order, one who joins later too.
- `kinds.zombie`: everything made from the object `zombie`, the original while it is in play and each copy a script or spawner made, in the order they were made. Write kinds['clock-key'] for an id that can't stand alone.
- `carrying.tally`: everything whose state has `tally`, whatever it was made from, in the order they were made.

Each item reads as that object does, its state by part (row.kills.points, row.health.points), plus `id` and `name`, `at` (key rows by it, and give it to `c-at`: the `pins` guide), `mine` (true for the body `me` reads) and, in `players`, `seat`. Copies share an `id`, so never key by it. A list is read only while a screen that names it shows, and a name worked out as the screen runs (kinds[x]) lists nothing. An object of the game's own called `players` or `carrying` keeps that name, so call it something else. `players.length` counts them. Online with `online_runs` own or own_and_launched (or the big shared `world`, which starts so), a computer holds only what is near its player, and so do these lists: keep everyone's scores there on the world object, which every player always gets.

Order: sorted(list, 'tally.place') puts the lowest first, sorted(list, '-kills.points') the most first, and a further word parts those that are level; still level, they keep the list's order. v-if on the same element leaves some out. Give the box `overflow: auto`, or `c-list` for a pad, when it can outgrow the screen.

```html
<style>.board { width: 60vh; margin: 12vh auto; color: white; background: rgba(12, 18, 26, 0.92); } .row { display: flex; justify-content: space-between; padding: 1vh 2vh; } .row.mine { background: #35506b; }</style>
<div class="board">
  <div class="row" v-for="row in sorted(players, 'health.points')" :key="row.seat" :class="{ mine: row.mine }">
    <span>Player {{ row.seat }}</span><span>{{ row.health.points }}</span>
  </div>
</div>
```

A list of the game's own, such as a route on a map, a bag, a queue of orders or a log: a script keeps it in a text attribute of a player or of an object with a script (first set to "", then to a list or a table), and the screen reads that attribute as the list it is. An object keeps 384 bytes of text, about 30 points of a route in whole metres written one after another, so give a long one an object of its own, thin it out, and set it only when it changes. A Vector3 in it reads as [x, y, z] and an object in play as its number, which `'#' + foe` pins to; an attribute set to an object reads so too, and as nothing once that object leaves play.

```luau
local guide = script.Parent -- the object `navigator`
local function show_route(points)
  if #points == 0 then
    guide:SetAttribute("path", "")
    return
  end
  local flat, step = {}, math.max(1, math.ceil(#points / 29))
  local function add(point)
    table.insert(flat, math.round(point.X))
    table.insert(flat, math.round(point.Z))
  end
  for i = 1, #points - 1, step do add(points[i]) end
  add(points[#points]) -- it always reaches the end
  guide:SetAttribute("path", flat)
end
```

```html
<svg viewBox="-200 -200 400 400" style="width: 40vh; height: 40vh"><polyline :points="navigator.attributes.path" fill="none" stroke="#ffd23f" stroke-width="4" /></svg>
```

Design each for this game's own style, never a template, then run read_game screens `check`, which fills each list with sample rows and names a kind the game has no object for.
