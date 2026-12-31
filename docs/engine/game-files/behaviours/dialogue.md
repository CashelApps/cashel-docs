---
title: "Dialogue (dialogue)"
description: "Talks with a player nearby who presses the talk control."
part: "game-files"
slug: "game-files/behaviours/dialogue"
order: 440
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Dialogue (dialogue)

Talks with a player nearby who presses the talk control. With a story, it runs the game's Yarn Spinner conversation from that node: the game's screens show it from `story` and choose an option by pressing talk with its number, as @click="talk(option.number)". Without one, it steps through numbered lines a screen text shows, such as {npc.dialogue.line||First line|Second line}.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `beats` | Story beats | yes or no | `false` |  | Plays its story beat by beat: `story` names its first beat, a node with a `beat:` header, and talking starts at the beat it is in. An AI character improvises within its beat, told the beat's goal and what it may tell, and never what a later beat tells; the story moves on only by the beat's `next:` ways (an event or a time), never by what anyone says. Scripts hear `beat_entered` and `beat_left` with the beat's title. Fixed while the game plays: what the game listens out for is worked out as it opens. |
| `commands` | Commands | command names separated by spaces, such as `give_item open_door`; empty for none | `""` |  | The commands its story may run, such as give_item open_door: each reaches the scripts as an event of that name aimed at this character, with the command's other words as its note. Its story may run no other. |
| `lines` | Lines | whole number, 1 to 12 | `3` |  | How many lines it has, without a story. |
| `reach` | Reach | number, 0.1 to 100 | `2.5` |  | How near a player must be to talk, in tiles (metres in 3D). |
| `starts` | Starts | one of `on_press`, `when_near` | `"on_press"` |  | When a player presses talk nearby, or as soon as a player comes near. |
| `story` | Story | a node of the game's stories, by its `title:` in `dialogue/<id>.yarn`; empty for none | `""` |  | The node of the game's stories this character's conversation starts at, by its title, such as Shopkeeper. Empty steps through numbered lines instead. Fixed while the game plays: what the game listens out for is worked out as it opens. |
| `talk` | Talk control | an input action's id | `"talk"` |  | The control that starts talking and moves to the next line; pressed with an option's number, it chooses that option. (Needed control.) |

| Shared state | Use | On | What for |
|---|---|---|---|
| `dialogue.line` | keeps it; the object must carry it | its own object | The line showing. 0 is none. With a story: 1 while a player talks with it, 2 once they finish while still near, and 0 when no one is near. |
| `beat.at` | changes it when carried | its own object | The beat of its story the character is in, by its number; 0 before it starts. |
| `beat.since` | changes it when carried | its own object | The tick the character came to its beat. |
| `beat.was` | changes it when carried | its own object | The beat it left for this one, by its number; 0 for none. |
| `beat.told` | changes it when carried | its own object | Whether `beat_entered` was said for its beat yet. |
| `beat.greets` | changes it when carried | its own object | Whether it still has to speak first in its beat, which it does once a player is in earshot. |
