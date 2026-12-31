---
title: "Voice chat"
description: "In online games players can talk to each other with their microphones."
part: "making-games"
slug: "making-games/voice-chat"
order: 49
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Voice chat

In online games players can talk to each other with their microphones. This guide covers turning voice chat on, who hears whom (everyone, a team, people nearby or a room), push to talk, muting and the game.voice calls. Read it before adding voice to an online game.

# Voice chat

Players in an online game (the `online play` guide) talk to each other with their microphones, the way other engines' push to talk and positional voice work. Turn it on with set_setting on the world object: `voice_chat` is off (unless set), everyone, team (players whose team.number is the same, never 0), nearby (players within `voice_chat_range` metres, 20 unless set, 1 to 1000; heard from where the talker stands, full within a quarter of it and quieter farther off) or rooms (players whose voice.room is the same, never 0). For rooms, keep a `voice` state with an int field `room` on each player's body and set it from scripts, game.set(body, "voice.room", 3), for a radio channel, a party, a squad or a booth: 0 is no room. A game service's answer reaches voice chat the same way, by a script setting voice.room.

A player holds `voice_chat_key` (KeyT unless set) to talk, at most 30 s a hold (then let go and hold again), a keyboard key's code name such as KeyT, KeyB or F2; the game never gets that key while voice chat is on, so pick one no input uses: while it is also one of the game's controls voice chat is off for that player, and the screens' findings say so. While a player's microphone is open the window itself shows a red dot and `Talking` at its top left, over every screen, so keep the game's own top left clear of anything a player must read as they talk. Nobody talks or hears until they say yes on Cashel's own card, `cashel-voice`, ticking that they are 16 or older: the first press of the key shows it, or a screen button with voice_join(). The card is the engine's, in its own look that no game's style sheet reaches, and never on an object; a game opens it only with voice_join() and never answers it, and a game for children has no voice chat. A yes is to the key and the hearing rule the card showed: when either `voice_chat` setting changes in play, the card asks each player again. Screen actions: voice_join(), voice_leave(), voice_mute(seat) (again to unmute) and voice_mute_all() (again to hear everyone). A muted player's voice isn't even sent, and what they type to characters isn't shown; muting works with voice chat off too, by a line's seat in game.heard (the `talk box` guide).

game.voice: offered (this game and copy offer voice chat), on (this player said yes), key (the talk key's label), hearing (the rule's word), talking (the key is held), muted_all and players, the players heard lately, each with seat, talking and muted. A player hears at most 16 voices at once.

```html
<ul v-if="game.voice.on" class="voices"><li v-for="p in game.voice.players" :key="p.seat" :class="{ talking: p.talking }" @click="voice_mute(p.seat)">Player {{ p.seat }}{{ p.muted ? ' (muted)' : '' }}</li></ul>
<p v-else-if="game.voice.offered">Hold {{ game.voice.key }} to talk</p>
```

Style it for this game, never a template. Voice is never game state: saves, replays, playtests and the online sync run neither hear nor keep it, and a game plays the same with it on or off. It works in the Studio's window while a game is hosted or joined; in a browser there is no online play yet, so game.voice.offered is false there.
