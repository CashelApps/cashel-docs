---
title: "Accessibility"
description: "Some players need larger words, captions, other keys, calmer motion or a second sign beside a colour."
part: "making-games"
slug: "making-games/accessibility"
order: 64
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Accessibility

Some players need larger words, captions, other keys, calmer motion or a second sign beside a colour. This guide shows how to give them those choices, try several together by playing the game and fix what gets in the way. Read it before calling a game finished.

A player who turns camera shake off, makes the words larger and moves jump to another key still has to read the goal, use the menus and finish the level. Each choice can work alone and fail beside another: larger words push a button off the menu, or a prompt goes on naming the old key. Try the choices together, by playing.

When: before calling a game finished or accessible, after changing its menus, HUD, controls, captions, sounds or effects, and when a person asks for captions, larger text, other keys, colour blind modes or calmer motion.

### Doing it

1. Read it. read_game_accessibility lists every choice as `game` (its players can already use it), `engine` (the engine does it, and the game gives players no control for it yet) or `code` (it needs work in the game).
2. Save a route with save_game_devices: start, play, pause, resume, and the moments that matter, such as a warning, a locked door or the end. Each step says in `expect` what must then be true, and no choice may change what you name there. The check plays that route, so what the route never reaches is never checked.
3. Check the game as it is: try_game_accessibility with no `trial`. Fix what it finds.
4. Try choices together, as a player would have them. `starting` in the reading has sets to begin with, such as large words with captions, or calm motion.
5. Fix the findings, and try the same choices again. The answer's `since` says what is gone.
6. To make the game start with choices you tried, send the edits in `keep` to apply_game_edits. Most games should start as they were and let each player choose.

One key moved, in a game with two actions and a prompt that follows the player's keys. Dash already has that key, so nothing is played, and the finding offers a swap and a free key:

```cashel-call
{
  "tool": "try_game_accessibility",
  "start": [
    {"edit":"create_scene","scene":"main","name":"Main"},
    {"edit":"set_input","action":"jump","definition":{"label":"Jump","bindings":["key:space","pad:south"]}},
    {"edit":"set_input","action":"dash","definition":{"label":"Dash","bindings":["key:f","pad:west"]}},
    {"edit":"replace_screen","screen":"hud","source":"<p>Press {{ settings.control_labels.jump }} to jump.</p>"}
  ],
  "arguments": {"trial": {"keys": {"jump": "KeyF"}}},
  "expect": {"says": "Nothing was played."}
}
```

A free key, such as `KeyK`, is played along the route with the prompts it changes. Several choices go in one `trial`: `{"options": {"text_size": 1.5, "captions": 1}, "keys": {"jump": "KeyK"}}`.

### Giving a player the choices

The engine keeps some choices for each player, on their own computer, in every game. They only need a control on a screen, usually on an options page that both the start menu and the pause menu open:

- A box for each action's key: `<div c-control="key" c-setting="controls.jump"></div>`.
- Text size: `<input type="range" min="1" max="2" step="0.25" c-setting="text.scale">`.
- Captions: a toggle for `subtitles.on`, with `subtitles.size` and `subtitles.background`.
- Camera shake and sway: `graphics.camera_motion`. Colours: `colour_blind.mode`.

Write a prompt with `{{ settings.control_labels.jump }}`. It names the action's first key and follows a player who moves it.

A game's own choices are fields of a state called `accessibility` on the player: `toggle` (press once instead of holding), `caption_time`, `caption_names`, `contrast`, `colour_cues`, `sound_cues` and `flashes`. The reading's `add` holds the edits that make it. It does nothing until the game reads it:

- A script reads `game.get(self, "accessibility.flashes")` and draws a flash that much weaker, or reads `accessibility.toggle` where it checks that a button is held.
- A screen reads `me.accessibility.sound_cues`, so `<p v-if="me.accessibility.sound_cues && me.alarm.on">Alarm</p>` shows a sign with the sound.
- Keep these choices out of the rules. A choice that changes how far a jump goes, or when a door opens, is found as `game-changed` when a step's `expect` names it, and as `moved-other` when none does.

This state is part of the running game. It is not saved for each player between games, so put its controls on the first menu.

Mark captions so the check can read them: `<p class="captions" v-if="settings.subtitles.on">`, with the speaker first in bold.

### What the answers mean

- `problem` stops or misleads a player. `risk` needs a look, and may be right as it is.
- `measured` was seen in the play. `simulated` is a guess at how colours look to somebody who is colour blind.
- `route`: a player with only a keyboard can't do the step. `trapped`: the controller dropped out and the keyboard couldn't go on. Pause when a controller is lost, and give every step a key.
- `option-same`: the choice changed nothing. The game doesn't read it yet.
- `colour-only` and `sound-alone`: say it a second way as well, with a shape, a sign or a word.
- `flashes`: more than three large flashes in a second. Slow them for everyone, not only for a player who asks.
- `text-cut` and `caption-cut`: let the box grow with its words. Never make the words smaller to fit.
- `not_measured`: what nobody could see here. It is not a pass.

### What it proves

A clear answer means this route worked in a preview on this computer, with these choices. It doesn't mean that a disabled person can play the game, and no colour filter shows what somebody sees. Never call a game accessible, or say it meets a standard, because of it.

The desktop player reads the open menu to VoiceOver and Narrator, and `reader-unnamed` and `reader-words` check what it says there. A button is read by its words or its `aria-label`, so an `aria-label` on a key box has to hold the key too: `:aria-label="'Key for jump: ' + settings.control_labels.jump"`. Words shown during play, such as a score or a caption, aren't read out. Say so when a person asks about blind players. The engine doesn't vibrate a controller either.

`by_hand` lists what only people can check: a screen reader, low vision, colour vision, playing without sound, comfort with motion, a certified flash test and a real controller. The person writes down what they saw in the Studio's Accessibility tab. You can't write it for them. Tell them which checks are left.
