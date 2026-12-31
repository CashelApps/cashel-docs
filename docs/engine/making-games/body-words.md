---
title: "Body words"
description: "This guide gives any skeleton body language: a nod, a shrug, a flinch, a stagger, reflexes when hit, shoved or startled, and fidgets while waiting."
part: "making-games"
slug: "making-games/body-words"
order: 179
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Body words

This guide gives any skeleton body language: a nod, a shrug, a flinch, a stagger, reflexes when hit, shoved or startled, and fidgets while waiting. Read it when characters should look alive between big moves.

Body words: the things a body does by name. Any character or creature plays one, on any skeleton, in any style, 2D or 3D: the six signs of the `gestures` guide, small signs (`nod`, `shake_head`, `shrug`, `bow`), reactions (`flinch`, `stagger`, `step_aside`, `brace`, `cower`, `startle`, `duck`, the dodges, `turn_to`), looks and fidgets. The table below has every word. No character needs a clip for any of them.

Who plays one. The same rules hold for every asker: a script, with `game.react(object, word, at, strength)`, reading what a body plays with `game.reacting(object)`; a player, by holding an input: one of the six signs by the game's input of its name, as the `gestures` guide says, and any other word only by the input the world's `body_words` gives it, `nod: input` for the input named `nod` or `duck: input crouch` for another (declare the input too, `input nod "Nod" key:n`), so an emote wheel is a few inputs and one line of `body_words`, and a game's `look` or `duck` input plays no word unless the game says so; a saved AI character, by a declared move whose action is that same input, or its fight tree's `gesture` step with the word as its `sign`; and the engine, by reflex. `at` is who or what the word is towards; a flinch, a stagger and a dodge go away from it. `strength`, 0 to 100 and 100 unless given, scales how far the body goes, how long the word lasts and how far a word that moves the character moves it. A word that matters as much as the one being played, or more, takes its place (a stagger over a flinch, a flinch over a nod, anything over a fidget), one that matters less is not played, and the same word asked for again starts over only when asked for more strongly; `brace`, `cower`, `hands_up` and `look` hold on while they are still asked for. A word that moves the character (at full strength `stagger` 0.9 m, `step_aside` 0.7 m, a dodge 1 m) moves it through its own mover: it stops at a wall, never steps off a ledge and stays on its feet.

Reflexes: what a body does with no script and no AI. Set `reflexes` on the world for every character, or on one object for itself: `on`, `off` or a list. `hit`: a body a weapon's shot or blow lands on flinches away from it, harder for a head hit, lighter for an arm or a leg. `shove`: a body something touches while closing on it at 1 m/s or faster (a player walking into it, a car nudging it) staggers a step or two the way it was pushed and turns its head to who did it. `bang`: a body within 12 m of a loud noise, such as a gunshot, startles and looks towards it. A list chooses each, such as `hit: flinch; shove: stagger, speed 1.5, strength 60; bang: startle, within 20`, or `bang: off`. So a street's pedestrians rock, step and look round when the player walks into them, and a boss flinches when hit while its attack carries on: a flinch takes the upper body only, and the attack's clip, its timing and the game's state go on under it. In a crowd shoved all at once, not everyone reacts on the same tick. A word a script, a player or an AI character asks for on the tick of the hit, shove or bang is played in the reflex's place, and later a stronger one takes over a reflex still playing.

How one looks in 3D. The model's own clip for the word when it has one, tried in this order: the clip the object's `clip_roles` names for it (`"flinch_front": "HitReact_F"`, `"nod": "Yes"`), a clip the world's `body_words` names, then a clip whose name says the word (the table's clip names; with `_front`, `_back`, `_left` or `_right` after it, the one for the side it came from). It plays on the part of the body the word uses, over whatever the rest is doing. With no clip the engine poses the body from its skeleton: a person's spine curls, the head pulls back and the shoulders lift; a four-legged animal uses its trunk, neck and head; a one-piece or blocky character tips, bobs and turns whole; a body with no arms lifts its head for a hand's word. Give a character a clip where the game wants a word acted in its own style (a cartoon's big flinch), and leave it out to have the engine pose it. In 2D a body plays its picture's animation named for the word (`flinch`, `nod`, `stagger_left`) from the tick the word began, and keeps its own frames when it has none.

The game's own words: the world's `body_words` adds up to 64 and changes the engine's, such as `dab: like cheer, clips dab dabbing, seconds 1.5, input; flinch: clips recoil_small, seconds 0.4`; `like` is the engine's word it behaves as, and `input` lets a player play it (a fidget takes none). Scripts, players and AI characters' declared moves play one as they play the engine's; a fight tree's `gesture` step takes the engine's words only.

Who sees one: the words the table marks as seen are seen and heard as the `gestures` guide says (`seen_gesture`, `saw_gesture`, `gestured_at`, with the word as the note), so a guard can answer a `taunt` and a crowd a `cheer`.

What is game state and what is drawing. Which word a body plays, at whom, how strongly and where it ends up are game state: saved, replayed, rolled back, and the same for every player, a joined one too. How it is drawn is each player's own device's. The world's `body_word_detail` says how far from the player's own character words are drawn: at `auto` in full within 30 m and, to 80 m, only as a clip the model has of its own; `low` halves both, `high` doubles them and `off` draws none. At every level but `off` the six first signs are drawn at any distance. A word that moves a character still moves it. The world's `fidgets` (true) has characters standing about shift their weight, stretch, yawn, scratch, look around or check a watch now and then: drawing only, never game state, at most 64 at once. Both are measured by the `tune` guide's /tune, with a run that keeps the game's characters in view.

| Word | What the body does | Part | Moves the character | Seconds | Clip names | Others see it |
|---|---|---|---|---|---|---|
| `wave` | A hand raised and waved side to side | arms | no | 2 | wave, waving, waves | yes |
| `hail` | An arm held out high for a taxi or a bus | arms | no | 3 | hail, hailing, taxi | yes |
| `rude` | The middle finger held up at someone | arms | no | 1.5 | rude, middlefinger, flipoff | yes |
| `thumbs_up` | A thumbs up | arms | no | 1.5 | thumbsup, thumbup | yes |
| `fist` | A fist raised and shaken at someone | arms | no | 2 | fist, fists | yes |
| `point` | A finger pointed at someone or something | arms | no | 1.5 | point, pointing, points | yes |
| `look` | The eyes, head and chest turned to something and held (the look) | eyes and head | no | 3, held | look, lookat, looking | no |
| `glance` | A brief look (the look) | eyes and head | no | 0.8 | glance, glancing | no |
| `turn_to` | Turns the body to face the target, then looks | whole body | its facing | 1.2 | turnto, turnandlook | no |
| `flinch` | A quick recoil away from where it came from: spine curls, head back, shoulders up | upper body | no | 0.6 | flinch, flinching, recoil, hitreact, hitreaction, gethit, takehit, hurt | no |
| `stagger` | Rocks and takes one or two steps the way it was pushed, then recovers | whole body | yes: the way it was pushed | 0.9 | stagger, staggering, stumble, stumbling, knockback | no |
| `step_aside` | A sidestep to the side with room | whole body | yes: to the side with room | 0.6 | sidestep, sidestepping, stepaside | no |
| `brace` | Arms up towards the threat, knees bent, held while the threat lasts | upper body | no | 0.8, held | brace, bracing, block, guard | yes |
| `cower` | Crouches, arms over the head, turned away, held | whole body | no | 1.5, held | cower, cowering, cringe | yes |
| `startle` | A small jump and a look towards a bang | upper body | no | 0.7 | startle, startled, surprised, surprise | no |
| `dodge_left` | A quick move out of the way to its left | whole body | yes: to its left | 0.45 | dodgeleft, dodgel | yes |
| `dodge_right` | A quick move out of the way to its right | whole body | yes: to its right | 0.45 | dodgeright, dodger | yes |
| `duck` | A quick drop of the head and body under something | whole body | no | 0.6 | duck, ducking | yes |
| `nod` | The head nodded: yes | eyes and head | no | 1 | nod, nodding, yes, agree | yes |
| `shake_head` | The head shaken: no | eyes and head | no | 1.2 | headshake, shakehead, no, disagree | yes |
| `shrug` | The shoulders raised and dropped: who knows | upper body | no | 1.2 | shrug, shrugging | yes |
| `bow` | A bow from the waist | upper body | no | 1.8 | bowing, bow | yes |
| `salute` | A hand to the brow | arms | no | 1.6 | salute, saluting | yes |
| `beckon` | A hand waved towards itself: come here | arms | no | 1.6 | beckon, beckoning, comehere | yes |
| `stop` | A palm held out flat: stop | arms | no | 1.5 | halt, stop, stopsign | yes |
| `hands_up` | Both hands raised: don't shoot | arms | no | 2, held | handsup, surrender | yes |
| `clap` | The hands clapped | arms | no | 2 | clap, clapping, applause | yes |
| `cheer` | Both arms thrown up in a cheer | arms | no | 2 | cheer, cheering, celebrate, victory | yes |
| `laugh` | A laugh that shakes the shoulders | upper body | no | 2 | laugh, laughing | yes |
| `taunt` | A come-on with the hand and the chin up | upper body | no | 2 | taunt, taunting | yes |
| `facepalm` | A palm to the face | arms | no | 1.8 | facepalm | yes |
| `shift` | The weight shifted from one foot to the other | whole body | no | 2.5 | weightshift, shift, shiftweight | no |
| `stretch` | The arms stretched up and the back arched | upper body | no | 3 | stretch, stretching | no |
| `yawn` | A yawn, a hand to the mouth | upper body | no | 2.5 | yawn, yawning | no |
| `scratch` | A scratch of the head or the neck | arms | no | 2 | scratch, scratching | no |
| `look_around` | A look round, one way and then the other | eyes and head | no | 3 | lookaround, lookingaround | no |
| `check_watch` | A wrist raised and looked at | arms | no | 2.5 | checkwatch, watch | no |
| `shiver` | A shiver, arms hugged in | upper body | no | 2 | shiver, shivering, cold | no |

Part is the part of the body a word uses, so two words on different parts never fight over a clip's legs. Seconds is its length at full strength; held words go on while asked for. A model's check (make_game_model's answer) says `no_spine` or `no_arms` of a skinned character the engine can find no spine or no arms in, where a word with no clip is drawn with less of the body: name its bones as the finding says, or give it clips for the words the game uses.
