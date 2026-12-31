---
title: "AiFightNode"
description: "One node of a fight tree, written as {\"first\": [...]}, {\"sees\": \"player\"}, {\"use\": \"punch\"}, \"hold\" and so on."
part: "game-files"
slug: "game-files/types/aifightnode"
order: 138
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AiFightNode

One node of a fight tree, written as `{"first": [...]}`, `{"sees": "player"}`, `{"use": "punch"}`, `"hold"` and so on.

One of: `first` (Tries each in turn; works with the first that works. Also read as `selector` or `fallback`.); `all` (Each in turn; fails at the first that fails. Also read as `sequence`.); `not` (Works when the node fails; a doing under it is never done. Also read as `inverter`.); `sees` (Works while it sees this object.); `hears` (Works while it hears this object.); `near` (Works while it last saw the object within so many metres.); `need_below` (Works while one of its needs is below a value out of 100.); `chance` (Works this share of the times it is asked, in percent, the same in a replay and on every machine.); `use` (Chooses its declared move of this action, so it walks, aims and presses through ordinary controls; works when the move may be chosen.); `sees_gesture` (Works while it sees `from` make a sign: any sign, or only `sign`, and, with `at_me`, only one aimed at it.); `gesture` (Makes a sign at `at`, or at nobody in particular, standing where it is: a wave, a rude sign, a shaken fist. Always works.); `demand` (Tells `of` what to do, standing where it is: `stop`, `hands_up`, `get_out` (of what they ride in), `get_down`, `drop_it`, `leave`, `release`, or a word of the game's own for its script to answer. Tells them once as it gets here and again every 5 seconds while it stays. Always works.); `flee` (Runs this many metres away from where it last saw the object.); `hold` (Stands still.); `sees_among` (Works while it sees any object of this shared kind.); `near_among` (Works while the nearest object it sees of this kind is within metres.); `flee_among` (Runs away from the nearest object it sees of this kind.); `feeling_above` (Works while one of its feelings is above a value out of 100.); `feeling_below` (Works while one of its feelings is below a value out of 100.); `feel` (Moves one of its feelings while the tree reaches this, by so much a second out of 100, scaled by the feeling's `temper`: beside a check, what happening moves it. Always works, and is never what the tree has it do, so the tree goes on to choose that.); `try` (Runs the node and works whether it did or not: for a `feel` that should only happen sometimes without ending the `all` it sits in.).
