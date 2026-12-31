---
title: "Wanted (wanted)"
description: "Can be wanted by the police: crimes someone sees raise its stars, which cool a star at a time once the police have not seen it for a while."
part: "game-files"
slug: "game-files/behaviours/wanted"
order: 490
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Wanted (wanted)

Can be wanted by the police: crimes someone sees raise its stars, which cool a star at a time once the police have not seen it for a while. Police chase, search for and arrest it. A screen text shows the stars, such as {@me.wanted.stars||★|★★|★★★|★★★★|★★★★★}.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `caught_to` | Taken to | an object in the scene | none |  | Where it is taken when arrested, such as the police station; it stays where it is if none. |
| `cools` | Cools after | number, 1 to 600 | `10.0` | yes | Seconds out of the police's sight before a star goes. |
| `fine` | Fine | whole number, 0 to 100 | `0` |  | The share of its points an arrest takes, in hundredths. |
| `fired` | Firing stars | whole number, 0 to 5 | `0` |  | Stars for firing a weapon where someone sees; 0 is no crime. |
| `most` | Most stars | whole number, 1 to 5 | `5` |  | The most stars it can be wanted at. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `wanted.stars` | keeps it; the object must carry it | its own object | How wanted it is, 0 to 5 stars. |
| `wanted.seen` | keeps it; the object must carry it | its own object | When the police last saw it while wanted, plus one. |
| `wanted.caught` | keeps it; the object must carry it | its own object | How many times it has been arrested. |
| `wanted.caught_at` | keeps it; the object must carry it | its own object | When it was last arrested, plus one. |
| `wanted.last_x` | keeps it; the object must carry it | its own object | Where it was last seen, across, in centimetres. |
| `wanted.last_z` | keeps it; the object must carry it | its own object | Where it was last seen, along, in centimetres. |
| `score.points` | changes it when carried | its own object | An arrest's fine takes from its points. |
