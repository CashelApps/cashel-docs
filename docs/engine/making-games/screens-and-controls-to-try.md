---
title: "Screens and controls to try"
description: "A game that looks right on one screen can lose a button on a narrow phone, or open a menu a controller can't close."
part: "making-games"
slug: "making-games/screens-and-controls-to-try"
order: 63
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Screens and controls to try

A game that looks right on one screen can lose a button on a narrow phone, or open a menu a controller can't close. This guide shows how to list the screens and inputs a game is for, play one short journey on all of them and fix what that finds. Read it before saying a game works on phones, televisions or a controller.

A game that looks right on one screen can lose its pause button on a narrow phone, or open a menu a controller can't close. Save the devices the person means the game for and one short journey through it, then play that journey on all of them.

When: before saying a game works on phones, televisions or a controller, after changing a HUD, a menu or the controls, and when a person says a button is missing or won't press. For the rules of one mechanic use saved tests instead (the `tests` guide).

### Doing it

1. Read it. read_game_devices gives the saved list, the journey, the builds this game has and what each run did last. With nothing saved it suggests devices that fit those builds.
2. Save the list. Keep the devices the person named. When they named none, use the suggested ones and say which. Three or four devices that differ (a wide desktop, an upright phone, a television with a controller) find more than ten that are alike. Add interface sizes of 75, 100 and 150 percent to the devices where people change them.
3. Save the journey. Start, play, pause and resume is a good first one. Every step needs something that must then be true in `expect`, or a press that did nothing still passes.
4. Play it with try_game_devices, and call it again while `left` is above 0.
5. Fix what it found, play the failed runs again with `only` as `failed`, then play everything once more, since a fix for a phone can push a button off a television.

### A first save

A whole first save, for a game with a Start button, a pause menu and a controller, as the call to make and what it answers:

```cashel-call
{
  "tool": "save_game_devices",
  "arguments": {
    "devices": [
      {"id":"desktop"},
      {"id":"phone_upright","scales":[75,100,150]},
      {"id":"tv"},
      {"from":"phone","id":"fold_open","name":"Folding phone, open","width":884,"height":820}
    ],
    "journey": [
      {"name":"Start","do":"press","on":"Start","expect":[{"fact":"screen","equals":""}]},
      {"name":"Pause","do":"press","on":"Pause","key":"Escape","pad":"start","expect":[{"fact":"paused","equals":true}]},
      {"name":"Resize","do":"resize","width":1280,"height":600},
      {"name":"Resume","do":"press","on":"Resume","expect":[{"fact":"paused","equals":false}]}
    ]
  },
  "expect": {"says": "Saved 4 devices and 4 steps"}
}
```

### What a step holds

- `on` is the button's words, label or id. A finger taps it and a mouse clicks it where it is drawn. A keyboard or controller player walks the focus to it, which is how the try finds a menu they can't use. `key` and `pad` are what those players press instead, when the game has a key or button for the same thing. Leave them out where it has none. The focus moves only over an open menu, never over the buttons that show during play, so a step on one of those needs both.
- `fact` is `paused`, `screen` (the menu on top, empty with none open), or a value of an object such as `hero.x` or `hero.health`. Give `equals`, with a `tolerance` for a number, or `at_least` and `at_most`.
- For a game played with gestures use `swipe`, `pinch` and `turn`. For a controller use `unplug` and `plug`, then check that the game paused or still plays. `use` changes to another input part way, as a person does who puts the controller down and picks up the mouse. A step that a device can't do, such as turning a television, is passed over there and says so.

### What the answers mean

These four are never the same thing:

- `failed`: the game has a mistake on this device. Each finding names the step, the place on the screen and what is wrong. An `error` is the game's own script stopping, with its file and line. Fix that first, since nothing after it was tried.
- `no_mapping`: this player has no way to do the step, because the game has no key, controller button or reachable control for it. Add one (the `controls` guide), or ask the person whether that input matters to them.
- `no_build`: the game has no build for that device yet. Its screens can't be called ready. Say so rather than fixing anything.
- `unsupported`: this preview can't do one of the steps or stand in for the device. That part needs the real one.

### Fixing what it finds

Fix each in the way that suits the game's own look:

- A button off the screen or partly off it: it was placed for one shape. Hold it to the nearest edge or corner with `right: 6vw`, which also clears a television's border, rather than a `left` measured on a wide screen, let a row wrap, or stack the row when the screen is narrow with `@media`.
- A button under a camera cutout or a television's border: move it in from that edge. The finding says how much is covered.
- A button that doesn't answer where it is drawn: another part lies over it, or it is drawn away from its own box. Take the part that is on top out of the way of presses, or move the box together with the drawing.
- A menu a controller can't reach or close: make it real buttons, and give closing it a button of its own as well as a press outside it.
- A prompt for the wrong input ("Press E" on a phone): show the words for the input the player holds, or words that suit every input.
- A button smaller than a fingertip: at least 44 points each way on a touch device.
- Words that don't fit at 150 percent: let the button grow or the words wrap. Making the text smaller undoes the size the person asked for.

Findings marked `advice` don't fail a run. Fix the ones a player would notice, and leave the rest with a word about why.

### What it proves

Say what a pass proves. This is a preview on the person's computer: it shows layout, controls, menus and what the journey did. It never shows a phone's speed, heat, battery or memory, how a control feels under a thumb, or whether vibration is felt, so don't claim any of them. Each answer lists what needs the real device. The person can play the same steps on one and write down what happened in the Studio's Devices panel. read_game_devices then shows their notes beside the preview's answer, with any step where the two disagree: trust the real device, and look for what the preview missed. You can't write those notes for them.

The list belongs to the game. It never changes the person's own settings for interface size, controls or display, and neither should you to make a run pass.
