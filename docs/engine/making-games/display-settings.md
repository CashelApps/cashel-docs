---
title: "Display settings"
description: "This guide makes a game's settings screen for the player's own window and screen, sharpness, field of view, brightness and interface size."
part: "making-games"
slug: "making-games/display-settings"
order: 169
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Display settings

This guide makes a game's settings screen for the player's own window and screen, sharpness, field of view, brightness and interface size. Read it when a game needs a settings or options screen.

Display settings: a game's settings screen offers the player's own window, sharpness, field of view, brightness and interface size with `c-setting`, as it offers volume. Each changes only that player's picture, is kept on their computer and never reaches the game's rules, and each takes `default` to follow the game's own value again: a reset is @click="set('interface.scale', 'default')". Design the screen for this game's own style, never a template.

Window and screen: `display.mode` is windowed, borderless or exclusive, and `display.fullscreen` true is borderless. List the modes with v-for over `settings.display.modes`, which holds only those this computer offers: exclusive never on a Mac, and none in the Studio's game panel. `display.screen` names one of `settings.display.screens`, each with `name`, `width`, `height`, `main` and `current`; while the chosen screen is unplugged the game opens on the main screen, and `settings.display.screen` names the one it is on. The world's `window_mode` (borderless or windowed, the first unless set) is how the published game opens until the player chooses; the Studio and playtests play it in a window. In a browser, full screen follows `display.fullscreen` and `display.mode` only after a press, such as the click that changes the setting, with no exclusive mode and no choice of screen.

The published game's own window: on the world, `window_size` is how large it opens when it isn't full screen ([1280, 720] unless set; give a game drawn for one shape that shape), `window_resizable` false holds it at that size, and `game_icon` names the image it wears as its icon, one of the game's own pictures, which a game its person will share should have: a square that still reads at 32 pixels. Players also have their system's own keys for full screen and back: Control+Command+F on a Mac, and Alt+Enter or F11 on Windows, though F11 stays with a game that uses it. What they choose is kept as `display.mode`.

Sharpness: `graphics.render_scale`, the share of the window's pixels the game's picture is drawn with, 0.25 to 1 (`graphics.sharpness` is another setting: how much the upscaler sharpens). Show it as pixels, `settings.graphics.render_width` by `settings.graphics.render_height`, upscaled to the window's `settings.display.width` by `settings.display.height`. Beside it offer `graphics.lowest_render_scale`, the least sharp the engine may go while it holds the frame rate (0.85 to prefer sharpness; without one, a size the player picked is held as it is), and `graphics.upscaler`, one of `settings.graphics.upscalers`. The world's `render_scale`, `lowest_render_scale` and `quality` are where a player starts, and their choice wins. Every 3D game offers sharpness, or says in one sentence of finish_game_request's `basics_left_out` why not.

Tuned to the computer: the engine fits a game to each player's computer, so it runs steadily with nothing to choose. Offer `graphics.tune_automatically` as a switch, `graphics.save_battery` (fewer frames on battery) beside it, and under them what it chose here and why, `settings.graphics.tuned`, with v-if="settings.graphics.tuned" since it is empty while off. What the player chose stays as they set it. The world's `tune_automatically` and `save_battery`, true unless set, are where a player starts.

Field of view: `graphics.fov_first_person` (through the character's own eyes) and `graphics.fov_third_person` (every other camera), in degrees up and down as the camera's `fov` is. Give the slider :min="settings.graphics.fov_least" and :max="settings.graphics.fov_most", the first camera's range: three quarters to one and a half times its `fov` (45 to 90 for the usual 60), unless the world sets `player_fov_least` and `player_fov_most`, each from 30 to 110; each camera holds the choice to its own range. Show it only v-if="settings.graphics.player_fov": the world's `player_fov` false keeps the game's own lens. A scope still zooms as much. A wider view shows more than the game's own camera, and a click out there reaches the game on the edge of its picture, so a 3D game played with a free pointer (a strategy game, a point-and-click) sets `player_fov` false or `player_fov_most` to its camera's `fov`.

Brightness: `display.brightness`, 0 to 1, where 0.5 leaves the picture as the game drew it. Calibrate it beside the slider with the game's own picture: a nearly black mark on black, barely visible. Offer it in settings and never force it at first play. Show `display.hdr_white` (paper white, 1 to 6 times white) and `display.hdr_peak` (1 to 16, null for the screen's own) only v-if="settings.display.hdr".

Interface size: `interface.scale`, 75% to 150% in steps of 5%, 100% until the player chooses. It scales every px, em, vh and vw of the HUD and menus, `text.scale` works on top, and screens on things in the world keep their size. A box that fits the window still fits, but a row of fixed-pixel boxes can run out of room: lay each screen out to fit at 150% and at every shape read_game screens `check` tries, letting rows wrap or shrink. A settings page is tall at 150%: let its list scroll (overflow-y: auto) inside a panel sized in % of the screen, since vh and vw sizes grow with it. A top, left, right or bottom in vh or vw stays put, so stack rows with flex, not a `top` each.

With a pad or the arrow keys, left and right on a slider or a choice change it and up and down move on. Make each choice one stop: `c-control="choice"` on the row and tabindex="-1" on its `c-option` children. A column of only sliders and choices cannot be left sideways, so put a button (a tab, the way back to the game) above or below each column.

See it as a player will: take_game_screenshot and playtest_game take `shape`, one of `720p`, `1080p`, `1440p`, `4k`, `ultrawide`, `mac`, `phone`, `phone_upright`, `tv`, to draw or play at that screen's own pixels with the HUD laid out at its scale.
