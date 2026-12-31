---
title: "AI"
description: "This guide is the map of every AI thing in a game: AI characters, animals, enemies, AI drivers, brains and reactions, and which one fits which job."
part: "making-games"
slug: "making-games/ai"
order: 41
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AI

This guide is the map of every AI thing in a game: AI characters, animals, enemies, AI drivers, brains and reactions, and which one fits which job. It also gives the words to use with the builder and one way to change how any of them behaves. Read it first before adding anything the game controls.

AI in a game: everything that acts by itself is one system, which Cashel calls Living. The person reads it in one place, the Studio's Living tab (its Living button beside the game, or Game settings, Living), with three parts: Characters, Brains and Reactions. Everything there opens on a page of its own that the person can change by hand, with the thing itself drawn live: a character's personality, moves, talk, day and feelings, an animal's, enemy's or AI driver's settings, and every reaction of any of them as a sentence they can edit. So once you have made one, name one or two things they could try there themselves (such as "open Pip in Living and slide How near it keeps"), and read it again before you change it, as they may have.

Words to use with the person, always the same ones: the game's living things are everything that acts by itself, and Living is where they are. an AI character is a person the game runs (a guard, a rival, a shopkeeper, a townsperson you talk to, a teammate filling a seat): the saved `ai_players` record, made with `set_ai_player` or `talking_character`. An animal is a thing with the `creature` behaviour (a deer, a wolf, a dog, a zombie, a companion). An enemy is a thing with `enemy` or `shooter`. An AI driver is a car with `driver` `traffic`. A brain is something a thing is taught, by teach_brain, to do one job better; never call a character's memory, a model or a plan a brain. Memory is what an AI character remembers, from what it saw and heard and its backstory; a brain can remember too, a few seconds of its own job (the `ai brains` guide), which is no part of a character's memory. The thinking level is which language model, if any, answers an AI character (`ai_detail_brain` holds it for each level of `ai_detail`). Names a game file holds keep their spelling (`ai_players`, `ai_detail_brain`): write them as they are, and say the words above to the person.

Which piece for which job. Pick the plainest piece that does the job, and add the next only when a playtest shows it is needed:
- A person who chooses what to do, talks, remembers or keeps a routine: an AI character (the `ai players` guide; routines in `living routines`, orders from a script in `ai orders`, how someone answers "Halt!" or "Your purse!" in `demands`, how many talk at once in `character levels`).
- An animal that grazes, hunts, flees, follows or hears noise: the `creature` behaviour (the `zombies` guide covers its moods, hearing and the `noise` behaviour that makes a sound others hear; how a kind of animal decides is a creature kind it names, in the `creature kinds` guide). Read the `animals` guide for adding one in Living and deciding when to offer practice. If its job is unclear ask, for example, “Should the dog stay with you or chase visitors?”
- Something that only chases, flees or shoots at what it sees: `enemy` or `shooter`.
- A car that drives itself, follows, chases or keeps beside another car: an AI driver (the `ai drivers`, `driver following` and `driver jobs` guides).
- Doing one of those jobs better than its settings alone can, such as a racer's cleaner line: a brain of the kind for that job (the `ai brains` guide). A thing takes at most one brain for each job.
- Reacting when something happens (someone passing, a bump, a blow that lands or misses, a noise): the `reacts` behaviour, one row for each thing it does then (a sound, a noise others hear, a body move, its own lines, a feeling, an order or a chat), shown under Reactions in the Living tab; the `happenings` guide has a street, a taunting boss and greeting villagers worked through. It needs no script and no model.
- A rule of the game itself (scores, doors, waves): a script or a behaviour, never AI.
Signs between characters are in `gestures`, looking round in `looking`, and fighting with weapons in `fighting`.

Worked: a guard dog. "A dog that barks when someone comes close, and the sheep scatter." The dog is an animal: the `creature` behaviour, its `sight` and `hearing` set for a dog that guards a yard, its `home_range` the yard. Its bark is two things: a sound the player hears and a noise the sheep hear, which is a game rule, not a sound. Give it both: a `noticed` reaction for the sound when it notices someone, and a noise for the animals; other animals hear a noise by themselves. The sheep are animals too, `acts_like` `prey`, so they run from it. An AI character near the yard remembers what it saw. Prove it with a playtest that walks a player to the gate and reads the dog's and the sheep's `creature` state.

Worked: a warrior who talks in a fight. "A trained warrior who taunts me as they swing." The warrior is an AI character with a melee weapon: its moves and fight tree from the `ai players` and `fighting` guides. Its lines are written ahead in its own voice, a few short ones for each moment, in its `talk.say`, so it never waits on a model in a fight; a model is only for talk outside it, at its thinking level. Fighting better is a `fighter` brain where the game has one.

Worked: an escort car. "A car that weaves through traffic beside me while its passengers shoot out of the window." The car is an AI driver following the player's car with `driver_follow`, beside it with `driver_follow_place`; a chaser uses `driver_chase_tactic` `alongside` on the side its riders lean out of. Its passengers are AI characters in its seats who lean out and shoot (the `ai players` and `fighting` guides). Weaving better is a `driver` brain, taught with the game's own cars.

Changing how something behaves: when the person says how a thing should act ("make the dog bark less", "make the warrior meaner", "make the rivals cleaner"), pick the lever, use it, and tell the person which one you used in one plain sentence:
- a setting, when one already says it (a dog's `hearing`, a driver's `driver_style`, a character's `thinking_pace_ticks`): it changes at once;
- a reaction, when it is about what the thing does as something happens: it changes at once;
- an animal's creature kind, when it is about how it decides (whom it hunts, fears or follows, what it does when it hears or is hurt): it changes at once (the `creature kinds` guide);
- its written lines, when it is about what it says: it changes at once;
- a brain's goal and a teaching, only when the job is done by a brain and no setting says it: change what good means (with `teach_brain` `change` where `teach_brain` offers it, otherwise the kind's own goal setting, such as the world's `driving_goal` for a driver; the `ai brains` guide), then offer a quick practice with `teach_brain` `start`. If the person already asked to teach it, go ahead. Otherwise explain what practice could improve and wait for their choice. Check who shares it first. Only a brain needs a teaching run, and only a brain is taught.
Never make a brain for what one setting already does. Prove the change with a playtest either way.

Kinds of brain: this engine has these, each for one job:
- `driver`: Drives: adjusts how an AI driver steers, brakes and speeds up, beyond its settings, such as holding a drift or a cleaner racing line. On: A car an AI drives (its driver set to traffic).
- `walker`: Walks a character: adjusts its pace, its side-steps and when it waits, beyond its settings, such as weaving through a busy street. On: An AI character that walks.
- `fighter`: Aims and moves in a fight: adjusts how it leads and sweeps its aim and how it strafes and closes in, beyond its settings. On: An AI character that fights.
- `script`: Does anything the game's own script asks: the script says what it notices and what it adjusts. On: Anything with a script that feeds it.
- `creature`: Moves an animal: adjusts how fast it goes, how it cuts round and how close it keeps, beyond its settings, such as a wolf that learns to flank. On: An animal, a monster or a companion (the creature behaviour).
