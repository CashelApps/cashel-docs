---
title: "Moving pictures"
description: "This guide plays GIFs, clips and videos on screens."
part: "making-games"
slug: "making-games/moving-pictures"
order: 159
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Moving pictures

This guide plays GIFs, clips and videos on screens. Read it when a screen should show something that moves.

Moving pictures: a screen shows one of the game's picture assets by its id, \<img src="neon-sign"> or src="asset:neon-sign", on a HUD, menu or world screen. A GIF, WebP or PNG that moves, which the person imports, is kept as one animated PNG and plays wherever it shows, looping as its file says: a TV channel's loop, a billboard advert, an animated shop sign, a menu's moving background. It plays on the game's time, so it stops when the game pauses and shows the same frame at the same tick in replays and for every player online; on a menu that stops the world it plays on the menu's own clock. Give pixel art `image-rendering: pixelated` so its pixels stay hard squares. Limits: 1024 frames, 1024 pixels on a side (the Studio halves a bigger one as it imports it), and 128 MB of the game's pictures decoded on screens; past it a picture isn't shown. Size the box with CSS as for any picture (object-fit works). `read_game` with screens `check` reports unreadable picture files and picture limits encountered while checking each screen.
