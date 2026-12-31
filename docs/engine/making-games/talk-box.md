---
title: "Talk box"
description: "A talk box is a box on a screen where the player types or says a line to AI characters, with subtitles of what is said."
part: "making-games"
slug: "making-games/talk-box"
order: 166
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Talk box

A talk box is a box on a screen where the player types or says a line to AI characters, with subtitles of what is said. Read this guide when players should talk to characters in their own words.

Talk box: the player types a line to the game's AI characters (those with model_enabled and `talk`, which the `talking_character` edit makes in one step) in a text box on a screen, often the HUD, and reads what is said as subtitles, a chat log or bubbles over heads, all in the game's own look (the `screens` guide first). A box: \<input c-text="talk">: a text box (a \<textarea> takes Enter as a new line), named by c-text, else name or id; what it holds reads as local.text.talk; type="password": draws a dot for each character, and no screen or script can read it (local.text reads ''): an action takes it by the box's name in quotes, as join_game(local.text.address, 'password'); maxlength: caps it in characters; \<c-placeholder>: draws its placeholder while it is empty; [typing]: is on it while typed into, with \<c-caret> at the caret and \<c-compose> round an accent or other script being composed; @submit: Enter, a pad keyboard's Send or a form's submit button sends it with what it holds; it is then emptied, unless it has c-keep, and stays typed into; accesskey="t": focuses it (clicks a button) on that key, pad:north or any of several parted by spaces, or several ("j pad:select"), while no box is typed into; autofocus: focuses it as it first shows; c-voice: takes what the player says aloud while holding the world's voice_key: the words go in and it sends @submit as Enter does, typed into or not; \<c-keyboard>: the pad's on-screen keyboard under the box: \<button c-key="…"> keys (c-letter, rows in c-key-row; .upper while shift is on); write \<c-keyboard for="talk"> to place and style your own; leaving: Escape, Enter on an empty box, the pad's East or a press elsewhere lets go of it. It holds at most 1024 bytes, and only its player sees what is typed until it is sent.

say(to, text) speaks: `to` is a character's id, or 'nearest' for the one in earshot the player faces; say({to: 'id', text: local.text.talk}) works too. The line is said aloud as play's own talk is: everyone in earshot remembers who said what to whom, the character answers with a line checked against what it knows (or a nod), and replays keep it. A playtest's `talk` steps say lines for the player (the `ai players` guide). Its run's pictures and films show what was heard by then, bubbles too. While typed into, a box takes every key, the game's too, so give it an accesskey no game input uses, and tell the player which. Online, say works the same: every player's characters remember it, and they answer with the model of whoever hosts (with none, their `talk.say` lines). The line shows once the game has said it; a player may say 20 at once, then about one a second. Give each line with a seat a Mute button, voice_mute(line.seat): it hides what that player types.

game.talk: near and name, whom 'nearest' would talk to now (empty if no one), refused, why the last line couldn't be said (no one near enough, or too far away to hear), empty once one is, and voice, listening and hearing for talking aloud. game.heard: the lines the player heard, oldest first, each with id (for :key), who (the speaker's id, empty for the player), name, object (what it speaks from, to pin a bubble over it: `pins` guide), to, text, nod (true for a nod or shrug; text is empty), mine (the player's own line), seat (another player's, online, else 0), feeling and feeling_strength (its strongest feeling, 0 to 100, to colour or shake its bubble), ai_voice (true when its voice was made by AI: mark it), seconds (game time when heard) and fresh (true while just said). A line is fresh for 2.5 s plus 0.06 s a character, at most 8 s; the world's heard_seconds makes that one time for every line. Unset, a line goes once it isn't fresh, at most 8 showing; the world's heard_lines (1 to 64) keeps that many, fresh or not, so one list makes a chat log (every line) and subtitles or bubbles (v-if="line.fresh").

```html
<style>.chat { position: absolute; left: 5vw; right: 5vw; bottom: 6vh; } .bubble { position: absolute; left: var(--c-at-x); top: var(--c-at-y); } .bubble[unseen] { display: none; }</style>
<div class="chat">
  <p v-for="line in game.heard" :key="line.id">{{ line.mine ? 'You' : line.name }}: {{ line.nod ? '(nods)' : line.text }}</p>
  <p v-show="game.talk.near">T: talk to {{ game.talk.name }}</p>
  <p v-show="game.talk.refused">{{ game.talk.refused }}</p>
  <p v-show="game.talk.listening">Listening</p>
  <input c-text="talk" c-voice accesskey="t" maxlength="200" placeholder="Say something" @submit="say('nearest', local.text.talk)">
</div>
<p class="bubble" v-for="line in game.heard" v-if="line.fresh && line.object" :key="line.id" :c-at="line.object" c-at-height="2">{{ line.text }}</p>
```

Talking aloud: with the world's voice_talk on (off unless set) the player holds voice_key (KeyV unless set, or a key code such as KeyT or F2; never a lock, modifier or system key, the engine menu's key or a key the Studio keeps: Escape, F1, F3, F5 to F8, F11, F12) and speaks. The sound is heard on their own computer, never sent or kept; only the words reach the c-voice box. Its @submit says them, or hands them to the scripts: press('command', local.text.talk), read with game.pressed_with (at most 512 bytes, so maxlength="400"). The game never gets that key while voice_talk is on, so pick one no input uses. game.talk.voice is the key's label (empty where talking aloud is off: a child, or a browser that can't hear on the device); listening (while held) and hearing (until the words come) show it works, and with no c-voice box showing, refused says so. A spoken line reaches a character as a typed one does, so playtest `talk` steps test both.

That only places it inside a TV's safe area: style the box, its [typing] state, caret, log and bubbles for this game, never a template. Then run read_game screens `check` once; fix what it finds.
