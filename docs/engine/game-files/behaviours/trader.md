---
title: "Trader (trader)"
description: "Sells an item for a price to a player nearby who presses the buy control: the price leaves their pack and the item arrives in one step, or nothing happens."
part: "game-files"
slug: "game-files/behaviours/trader"
order: 487
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Trader (trader)

Sells an item for a price to a player nearby who presses the buy control: the price leaves their pack and the item arrives in one step, or nothing happens. With a pack of its own it keeps what it is paid and sells from what it carries.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `buy` | Buy control | an input action's id | `"buy"` |  | The control a player near it presses to buy. (Needed control.) |
| `price` | Price item | an object in the scene | none |  | The item it is paid in, such as coins or scrap. Empty gives it away. |
| `price_amount` | Price | whole number, 1 to 1000000 | `1` | yes | How many of the price item one sale costs. |
| `reach` | Reach | number, 0.1 to 100 | `2.5` |  | How near a player must be, in tiles (metres in 3D). |
| `sells` | Sells | an object in the scene | none |  | The item it sells. |
| `sells_amount` | How many | whole number, 1 to 100000 | `1` |  | How many one sale gives. |
| `stock` | Stock | whole number, 0 to 1000000 | `0` |  | How many sales it makes before it is sold out. 0 never runs out. One with a pack sells only what it carries. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `trader.sold` | keeps it; the object must carry it | its own object | How many sales it has made. |
