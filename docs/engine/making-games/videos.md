---
title: "Videos"
description: "This guide plays videos with sound on screens, started and stopped from scripts."
part: "making-games"
slug: "making-games/videos"
order: 160
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Videos

This guide plays videos with sound on screens, started and stopped from scripts. Read it when a game should show a video, such as a cutscene on a TV.

Videos: the person imports an AV1 WebM video (.webm), at most 1920 pixels on a side and an hour long (17 minutes with sound); its sound becomes its own sound asset, named on the video's `video-facts` line. Removing a video removes its sound too, in one Undo, unless a script, screen or other asset names that id, even in part; then offer to remove both. Ask for .webm: a phone's MP4 or MOV is refused with how to convert it. A screen shows one by its asset id. `<video src="channel" autoplay loop>` plays on the game's time, as a moving picture does: paused with the game, the same frame at the same tick in replays and for every player. Without `autoplay` it shows its first frame. A screen script plays it with `play(id)`, `pause(id)` and `seek(id, seconds)` on the screens' own clock, for that player alone. A screen's own video is silent. For one every player sees and hears together (a TV channel, a cinema), a game script keeps a `VideoFrame` on the object, and its world screen shows it with `<video frame="TV">`; see the `sound` guide's VideoFrame. At most 4 play at once; past that, some show their first frame. A video costs by the size it is drawn, so a small TV costs little. Size the box with CSS (object-fit works). The screens `check` names unreadable videos and too many playing on a screen, or on the HUD with the start menus, any one menu or menus its `open('id')` buttons stack. Playtest the rest. Browser games play videos and moving pictures too, screen scripts included, each frame the same pixels as on a computer; a slow browser shows a video late but never slows the game.
