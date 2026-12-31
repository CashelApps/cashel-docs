---
title: "Dialogue"
description: "This guide writes conversations and branching stories in Yarn Spinner, a common language for game dialogue: shopkeepers, quest givers and choices."
part: "making-games"
slug: "making-games/dialogue"
order: 47
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Dialogue

This guide writes conversations and branching stories in Yarn Spinner, a common language for game dialogue: shopkeepers, quest givers and choices. Read it when characters should say lines you write ahead. For characters who answer in their own words, see the ai players guide.

Dialogue: write conversations in standard Yarn Spinner 3, in one or more files dialogue/\<id>.yarn that are read together: nodes with title:, lines with Name: speakers, -> options with \<\<if>> conditions, \<\<if>>, \<\<set>>, \<\<declare>>, \<\<jump>>, \<\<detour>>, once, line groups, node groups with when:, markup and the standard functions (visited, dice, random_range and the rest) all work as Yarn Spinner's own documentation says. Yarn is for lines you write ahead: set speeches, quests and story choices. A character the player may ask anything, who answers in its own words from what it knows and keeps its secrets, is a talking AI character instead: make it with the `talking_character` edit (the `ai players` guide's Talk section). Each of its lines is a model call, so a game for children, or one played online, where players can't say a line yet, writes its lines in Yarn. A character talks through the `dialogue` behaviour: set its `story` to the title of the node its conversation starts at, and its `commands` to the commands that story may run. A player near it presses its talk control to start, and again to go on; walking away ends the conversation. `starts` `when_near` starts it as a player comes near. A story played part by part, a talking AI character free in each part, is in the `story beats` guide. fact("debt") is what an AI character says of a fact, truth or lie: `guide` `questioning`.

Variables: a variable named after a number, whole-number or yes-or-no field of the player's shared state is that field of the talking player (`$points` for `score.points`, `$score_points` in full when two states share a field name), so `<<set $points -= 3>>` takes the player's points, and saves, replays and online play keep it. Declare every other variable with \<\<declare $met_mara = false>>: each player keeps their own, with what their stories remember (visits and once lines).

Commands: a story runs no code. A command is only words for the game: \<\<give_item lamp 1>> reaches the scripts as the event `give_item` aimed at the character, from the player, with `lamp 1` as its note (at most 32 plain characters), if `give_item` is in that character's `commands` (at most 32, lower-case letters, digits and _). A rule hears it as on_event(name, source, target, note) and an object's script in on_event; do the work there, such as giving the item. Any other command ends the conversation with a plain message. \<\<wait 2>> is built in.

Screens: the game's own screens show the conversation, in its own style; nothing shows it for you. `story` holds the viewing player's: talking, speaker, text, line (its #line: id), tags, choosing, options (each with number, text, speaker and available), waiting, node, and last_speaker and last_text, the line said last, which stay while the player picks. Show story.speaker and story.text while story.talking and not story.choosing; while story.choosing show story.last_text and list story.options under it as buttons that press talk with the option's number, @click="talk(option.number)", greyed out when available is false. In a `c-focus-group c-trap` box, each with `autofocus` and `:accesskey="option.number"`, number keys, arrows or a gamepad pick one, on the HUD too.

Checks: each write of a dialogue file compiles the dialogue files together, and its answer gives each problem with its file, line and column: a jump to a node that isn't there, a variable used as two types, a command the speaking character doesn't list, a `story` no node has, and a game whose screens never read `story`. Playtests report a conversation that ended on a problem.
