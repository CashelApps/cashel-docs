---
title: "Habitat (habitat)"
description: "A place creatures use: water to drink at, food to eat at (a meadow, a berry bush) or a den to sleep in."
part: "game-files"
slug: "game-files/behaviours/habitat"
order: 449
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Habitat (habitat)

A place creatures use: water to drink at, food to eat at (a meadow, a berry bush) or a den to sleep in. Creatures that see it remember it and come back when thirsty, hungry or tired.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `herd` | For herd | whole number, 0 to 999 | `0` |  | Only creatures with this herd number use it; 0 lets every creature use it. |
| `kind` | Kind | one of `water`, `food`, `den` | `"water"` |  | What it gives: water to drink, food to eat, or a den to sleep in, which becomes the home of creatures that find it. Put water at the water's edge where animals can walk down to it, such as a sloping shore. |
