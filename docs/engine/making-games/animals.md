---
title: "Animals"
description: "Start here to add an animal, change how a pet follows you or practise movement."
part: "making-games"
slug: "making-games/animals"
order: 177
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Animals

Start here to add an animal, change how a pet follows you or practise movement. It shows when to ask the person, which settings to try first and how to compare practice with ordinary play.

Animals in Living
Show the person where to click when useful. Open Living at the top of the game's chat. If the button is hidden, choose More → Living. Under Behaviour, the main slider depends on the animal's role. Open More settings for the other sliders.

Start with the person's example. Use read_game_ai to find the animal, its scene, behaviour, kind, current brain and suggested goal. The list shows up to 12 animals. Narrow by scene or read the object for its settings. Use its display name with the person.

If the choice matters and isn't clear, ask one everyday question, then wait. For example, “Should Pip stay beside you, guard the gate, or chase visitors?” Use what they already told you. Never ask them for a brain name, weights, a seed or a learning method.

1. Choose what it does. Living → Characters → Add a character → Animal sends you a request with its name and role. For a 3D animal give it a body that can walk (kinematic with a collider), a place on the ground, the library’s `character` and `creature` states and the `creature` behaviour. Set `acts_like` to `companion` for a dog that follows a player, `prey` to graze and flee, `predator` to hunt or `zombie` to follow noise and chase. A valid `kind` takes precedence. Check the `creature kinds` guide for custom rules and check who shares them before editing. A new animal's steps are fitted to how fast it goes, so its feet stay put on the ground. If an animal made before slides, offer to turn that on for it (the `locomotion warps` guide).
2. Try a simple change first. Living → Characters → the animal opens its own page, with these settings under Behaviour, all of them under Everything, what it reacts to under Reactions, and Teach it when the person wants practice. Adjust `keeps_near` for following distance, `sight` for how far it sees, `run_speed` for running speed or `personal_space` for spacing. For a bark when someone approaches, add a reaction and read the `happenings` guide. Playtest with a nearby player and something to follow, hunt or avoid. If it stands still, check the body, ground, target, sight and walking route first.
3. Suggest practice only for a movement problem that remains or when requested. Explain what you saw and offer a choice, for example “Pip keeps up but blocks the doorway. Would you like a quick practice to help him stay close without getting in your way?” Wait for an answer unless they already asked for training. A brain can adjust pace, turns and following distance near a player. It cannot change whom Pip follows or teach him to bark.
4. For practice, check who uses this brain with read_game_ai. If the scope is unclear, ask “Should only Pip learn this, or both dogs?” For one, use teach_brain change `split` first on a shared brain. For an animal without one, Living → Brains → Make a brain creates and attaches it in one undoable change. Use teach_brain with {"game":"farm","action":"change","change":{"change":"give","object":"pip"}} using the actual game and object. Include "brain" inside the change only to use an existing creature brain. The request covers `ai` in `affects.parts` and the animal in `affects.objects`. If `written` is false, explain what is pending and stop there.
5. Check the goal. Stay close (`companion`), Get away (`prey`) or Catch up (`chaser`) follows the first participating animal unless the brain has its own goal. Check that the brain leads above zero and Brains lead is on in the participating scenes. Use movement lessons for animals. Copy me records driving. Choose Teach or use teach_brain `start` with the returned brain and `effort` `quick`. Follow the job through completion, giving follow `wait_seconds` so it waits for the end. Compare `best_score` with both `by_hand` and `start_score`. Report whether it was applied. Try a different route in play before calling it better. Show the person Bring back under Versions if they prefer the earlier movement. See `ai brains` for detailed goals and lessons.
