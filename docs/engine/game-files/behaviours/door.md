---
title: "Door (door)"
description: "Opens when something touches it carrying what it needs: amount of the item needs_item names, from a pack, or the keys or collectables of the older inventory counter."
part: "game-files"
slug: "game-files/behaviours/door"
order: 442
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Door (door)

Opens when something touches it carrying what it needs: `amount` of the item `needs_item` names, from a pack, or the keys or collectables of the older `inventory` counter. An open door leaves play. Touches come from physics, so give it a body: fixed (static in 3D), so it blocks until it opens.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `amount` | How many | whole number, 1 to 9999 | `1` |  | How many it needs. |
| `needs` | Opens with | one of `keys`, `items` | `"keys"` |  | Keys, which opening it uses up, or collectables, which it only counts. |
| `needs_item` | Opens with the item | an object in the scene | none |  | The object that carries `item`. The door opens when touched by a pack carrying `amount` of that item in its slots, held or stowed. This setting takes precedence over `needs`. |
| `takes` | Uses the items up | yes or no | `true` |  | With `needs_item`, opening uses up the requested amount. Turn this off to keep the items, like a reusable keycard. |
