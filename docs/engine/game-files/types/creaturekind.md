---
title: "CreatureKind"
description: "One creature kind: how a kind of creature decides."
part: "game-files"
slug: "game-files/types/creaturekind"
order: 202
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CreatureKind

One creature kind: how a kind of creature decides.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `about` | text | no | What it is like, in a line or two, for a person and the assistant. |
| `amble` | number | no | How fast it wanders, as a share of its walk speed: 0.5 unless set. |
| `breaks_when_looking` | true or false | no | It bangs on what blocks its way when it goes to look or searches, as well as when it hunts (its object's `breaks_through` still says whether it breaks anything). |
| `calls` | true or false | no | It calls out when it starts a hunt on what it sees, and others of its kind within earshot hear it, as a zombie's groan. |
| `counts_as` | `CreatureNature` | no | What it counts as for creatures set by `acts_like`, and for a kind's lists that name `prey`, `predator`, `zombie` or `companion`: whether prey fear it and predators hunt it. `prey` unless set. |
| `drifts` | true or false | no | A look or a search it finishes makes where it got to its home, so a crowd of them drifts towards noise. |
| `errands` | `CreatureNode` or null | no | What it sees to after the look while it is free (wandering, drinking or going to bed) and awake, having first taken its herd leader's home as its own: drinking and going home to bed. |
| `fears` | list of text | no | Whom it fears, in the same words. Whoever hurt it is feared too. |
| `follows` | list of text | no | Whom it keeps near, in the same words. |
| `grazes` | true or false | no | Calm and standing, it grazes, faster at food it knows, and hungry it wanders by that food. |
| `hears` | `CreatureNode` or null | no | What it does the moment it hears a noise (a player's footsteps, a bang, a groan), unless it is fleeing, chasing or feeding. It walks this without a look, so it asks only of itself and the noise. |
| `hunts` | list of text or null | no | Whom it hunts: `players`, the presets' names (each standing for every creature that counts as one) and the game's kind names. Left out, its object's `hunts` setting says. |
| `hunts_alone` | true or false | no | It hunts on its own, even in a herd: it takes no place round the quarry, and charges without waiting for its pack. |
| `hurt` | `CreatureNode` or null | no | What it does the moment it is hurt, having remembered who hurt it and where. |
| `joins` | list of `CreatureDoing` | no | What of its herd's it joins in, for `herd_doing`: a mate hunting what it still sees, feeding (only for one hungry), going to look or searching. The first mate doing one of these leads it. |
| `needs` | map of `CreatureNeed` | no | Its needs, `hunger` and `thirst`, by name, each with where it starts out of 100. They grow as its object's `hungry_after` and `thirsty_after` say while its `needs` setting is on. One it lacks starts at 10 and never grows. |
| `picks` | `CreaturePick` | no | Which of those it hunts it goes after: the `weakest` it sees (the young, the hurt and the alone count as nearer; the default) or the `nearest`. |
| `remembers_places` | true or false | no | It remembers water, food and dens it sees, and one that leads its herd makes the first den it finds its home. On unless set off. |
| `search_pace` | number | no | How fast it walks from place to place as it searches, as a share of its walk speed: 0.7 unless set. |
| `search_spots` | whole number from 0 | no | How many places round about it searches before it gives up: 2 unless set, 1 through 16. |
| `surrounds` | true or false | no | Close to its quarry, a crowd of them spreads round it rather than queueing behind one another. |
| `thinks` | `CreatureNode` or null | no | What it thinks at each look. Left out, it goes on with whatever it does. |
| `wades` | true or false | no | It wades straight into deep water as onto land, when its game names no `walk_costs`. |
