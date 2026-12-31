---
title: "Crime (crime)"
description: "Hurting it, taking it down or driving off in it is a crime: whoever does it where a witness or the police can see gets the stars it costs."
part: "game-files"
slug: "game-files/behaviours/crime"
order: 438
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Crime (crime)

Hurting it, taking it down or driving off in it is a crime: whoever does it where a witness or the police can see gets the stars it costs. Put it on passers-by, officers, shops and cars. A weapon's hits are heard by themselves; a script that harms it some other way (a punch it throws, a window it smashes, someone it runs down) reports the crime by setting its `crime.by` to the one who did it plus one. Each crime that costs stars raises `crime` on it, with whoever did it as the source.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `down` | Taking it down | whole number, 0 to 5 | `2` |  | Stars for the hit that takes it out of health. |
| `hurt` | Hurting it | whole number, 0 to 5 | `1` |  | Stars for hurting it. |
| `seen_only` | Only when seen | yes or no | `true` |  | Whether it is a crime only where a witness or the police see it; off, an alarm tells them at once. |
| `taken` | Driving off in it | whole number, 0 to 5 | `0` |  | Stars for getting in its driving seat, for a vehicle. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `crime.driver` | keeps it; the object must carry it | its own object | Who drove it last, plus one, so taking it counts once. |
| `crime.by` | keeps it; the object must carry it | its own object | Who a script says hurt it, plus one; the law judges it and sets it back to 0. |
