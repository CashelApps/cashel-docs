---
title: "Screens"
description: "A screen is a HUD, menu or panel written in HTML and CSS."
part: "game-files"
slug: "game-files/screens"
order: 383
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Screens

A screen is a HUD, menu or panel written in HTML and CSS. Each screen is its own file, and the game can show it over play, at the start, on pause or when the game ends. This page covers how screens are stored, named and shown.

- A screen (`replace_screen`) is a HUD, menu or panel written in HTML and CSS with Vue-style joining words, as the screens guide says. Each screen is the file `screens/<screen>.html`, and `screens/theme.css` (the screen id `theme`) holds the look every screen shares. A game moves to format 10 when it first saves a screen, in the same change; new games start in format 8, and removing every screen keeps format 10.
- The engine knows four names: `hud` shows over play all the time, `start` opens when the game starts, `pause` opens on the pause button (P or a gamepad's Start, or what the input action `pause_menu` is bound to in a game that has one) and `game-over` opens when the game says it is over. A single-player game's world stops while `start`, `pause` or `game-over` is open; an online game's never does. No screen comes ready-made: a game has only the screens it writes.
- Screens belong to each player's own view: a press on one becomes the game's named input action, recorded and replayed like a key, and screens never change the game's shared state. `remove_screen` deletes one.
- A 3D game shows a screen on objects in the world (a phone, a monitor, a dashboard) through a material's `screen`, which takes the place of its `map`: the screen is laid out `screen_size` pixels (1024 by 576 unless set, 16 to 2048 each way) and drawn once over each face of every object wearing the material. The material's `type` is how the world lights it: `basic` shows it as it is, a lit type lights it like a printed sign, and a glow (`emissive` with `emissive_nits`) makes it shine like a display; where it paints nothing the face is black. Clicking or aiming at the face is clicking the screen there. A screen on an object is never opened as a menu, a screen a material shows can't be removed, and such a material sets no `repeat`, `offset` or `studs_per_tile`. Put it on a plane in front of the object's body so only its front shows it.
- In the text form, `screen <id>` blocks follow the modules and any compiled code and hold the source behind `| `. A game may hold 64 screens, the style sheet included, of up to 131072 bytes each.
- A screen may have one script of its own (`replace_screen_script`), whose exported functions are the screen's handlers: `screens/<screen>.js` in JavaScript, the default, or `screens/<screen>.ts` in AssemblyScript with `"language": "assemblyscript"`. The Studio compiles an AssemblyScript one to WebAssembly each time it saves it, in the same change, and keeps the code beside it (`set_screen_code`: the WebAssembly as base64, the compiler and its options, and a `sha256:` hash of the compiler and the script's source); only the Studio's compiling sets it. A script needs its screen: write `screens/<screen>.html` too, and remove the script (`remove_screen_script`) before its screen. The style sheet has no script. An AssemblyScript screen script without its code, or with code compiled from what it no longer holds, is a problem until it is saved again, as is code without its script (`remove_screen_code` takes it away) or over 1,024 KB. Writing the script in JavaScript, or removing it, removes its code too. Each script may be as long as a screen, and a JavaScript one up to 64 KB. A game moves to format 20 when it first saves one, in the same change; removing or undoing every one keeps format 20.
- In the text form, `screen-script <id>` blocks follow the screens and hold the script behind `| ` (`screen-script <id> assemblyscript` for one in AssemblyScript), then `screen-code <id> "<compiler>" sha256:<hex>` blocks hold each one's WebAssembly as base64, 76 letters a line behind `| `. The files hold no compiled code: the Studio writes it.
