---
title: "Full examples to copy"
description: "Complete, working code for five common jobs in a Cashel game: a timer, saving a best score, a health bar on screen, a shader on an object, and one action on both a key and a gamepad button."
order: 2
---

This page has complete code for five common jobs. All of it comes from one small 3D game called Coin yard, whose [two shared files](#the-whole-game) are at the end. An agent can write those files as they are and play the game, or copy one part into another game.

| Job | Files |
|---|---|
| [A timer](#a-timer-turn-a-lamp-off-after-three-seconds) | `scripts/plate.luau` |
| [A saved best score](#save-a-best-score) | `scripts/coin.luau`, `scripts/hero.luau` |
| [A health bar](#a-health-bar-on-screen) | `screens/hud.html` |
| [A shader on an object](#a-shader-on-an-object) | `shaders/ripple.glsl` |
| [One action on a key and a gamepad button](#one-action-on-a-key-and-a-gamepad-button) | `scripts/pond.luau` |

## A timer: turn a lamp off after three seconds

The player steps on a plate, and a lamp comes on for three seconds.

A timer lives in a whole-number field of an object's shared state. `game.start_timer` writes the moment it ends, and `game.timer_done` says whether that moment has passed. `game.ticks(3)` turns three seconds into the game's own steps.

`scripts/plate.luau`:

```luau
-- Stepping on the plate turns the lamp on for three seconds.
function on_touch(self, other)
    if game.player(other) then
        game.start_timer(self, "plate.off_at", game.ticks(3))
    end
end

function on_tick(self, dt)
    local on = not game.timer_done(self, "plate.off_at")
    workspace.Lamp.Brightness = if on then 1 else 0
end
```

The field is declared once, under `state` in `game.json`:

```json
"plate": {"label": "Plate", "fields": {"off_at": {"label": "Off at", "type": "int", "default": 0, "min": 0, "max": 100000000}}}
```

The plate object in the scene names the script and carries the field: `"sensor": true, "script": "plate", "state": {"plate": {"off_at": 0}}`. A sensor feels a touch without stopping the player.

A timer that was never started counts as done, so the lamp starts off. The yard is lit by an evening sun, so its lamp is as bright as a floodlight. A lamp indoors or at night needs far less `intensity`. [Timers](https://docs.cashel.io/engine/scripting/timers/) has the three calls in full, with `game.timer_left` for a countdown on screen.

## Save a best score

The player picks up coins. The best count is kept on the player's device, so it is still there the next time they play.

`scripts/coin.luau` gives the coin to whoever touches it:

```luau
-- A player who touches the coin takes it.
function on_touch(self, other)
    if game.player(other) then
        game.set(other, "score.coins", game.get(other, "score.coins") + 1)
        game.despawn(self)
    end
end
```

`scripts/hero.luau` keeps the best score:

```luau
-- Saves the best score on the player's device and shows it on the player.
function on_tick(self, dt)
    local saved = tonumber(game.save_get("scores", "best")) or 0
    local best = math.max(saved, game.get(self, "score.coins"))
    if best > saved then
        game.save_set("scores", "best", tostring(best))
    end
    game.set(self, "score.best", best)
end
```

The save area holds text, so `tostring` writes the number and `tonumber` reads it back. `scores` and `best` are names this game made up. The first time anyone plays there is nothing saved, and `or 0` covers that.

The two counts are declared under `state` in `game.json`:

```json
"score": {"label": "Score", "fields": {
  "coins": {"label": "Coins", "type": "int", "default": 0, "min": 0, "max": 999},
  "best": {"label": "Best", "type": "int", "default": 0, "min": 0, "max": 999}
}}
```

A match played online can't use the save area, because a saved value stays on one player's device. A world that keeps running online has a save area of its own, shared by everyone in it. [Saving between play sessions](https://docs.cashel.io/engine/scripting/saving-between-play-sessions/) has the limits and `DataStoreService`, which works too.

## A health bar on screen

The player has 5 health, spikes take 1 each time, and a bar at the top left shows what is left.

A file called `screens/hud.html` is on screen whenever the game is played. It is ordinary HTML and CSS. `me` is the player looking at the screen, and `me.health.points` is their health.

```html
<div class="hud">
  <div class="bar"><div class="fill" :style="{ width: percent(me.health.points / 5) }"></div></div>
  <p>Health {{ me.health.points }} of 5</p>
  <p>Coins {{ me.score.coins }}, best {{ me.score.best }}</p>
</div>
<style>
.hud { position: absolute; left: 5vw; top: 5vh; padding: 16px 20px; background: #10141ce6; border-radius: 16px; color: #ffffff; font-size: clamp(26px, 2.5vh, 60px); }
.hud p { margin: 8px 0 0; }
.bar { width: 300px; height: 24px; background: #4a5160; border-radius: 12px; overflow: hidden; }
.fill { height: 100%; background: #e04040; }
</style>
```

Words need a font. A new game has none, and until it does the bar shows and the words don't. The tool [`add_game_font`](https://docs.cashel.io/studio/tools/sounds-voices-and-fonts/) adds one from a library of open-licence fonts, with `{"game": "coin-yard", "family": "Nunito"}`. The first font added draws all words that don't name another.

The dark panel keeps the words readable over a bright sky. To check a screen's words on a phone, a computer and a TV, call `read_game` with `"screens": "check"`.

The health itself needs no script. The player object has the `health` behaviour and starts with 5 points:

```json
"behaviours": {"health": {"type": "health", "settings": {"most": 5, "when_out": "stay"}}},
"state": {"health": {"points": 5}}
```

The spikes have the `damage` behaviour:

```json
"behaviours": {"hurt": {"type": "damage", "settings": {"amount": 1}}}
```

A script can hurt something too, with `game.damage(target, 1)`. [Health](https://docs.cashel.io/engine/game-files/behaviours/health/) and [Damage](https://docs.cashel.io/engine/game-files/behaviours/damage/) list their settings, and [Screens](https://docs.cashel.io/engine/making-games/screens/) covers menus and everything else a screen can do.

## A shader on an object

Rings of light spread across a pond. The shader is GLSL, written as it would be for a three.js `ShaderMaterial`.

`shaders/ripple.glsl`:

```glsl
// Rings of light that spread from the middle of the surface.
uniform float speed = 1.0;
uniform vec3 tint = vec3(0.1, 0.6, 1.0);

void main() {
    float far = length(vUv - 0.5);
    float wave = 0.5 + 0.5 * sin(far * 40.0 - time * speed * 6.0);
    csm_DiffuseColor = vec4(tint * (0.3 + 0.7 * wave), 1.0);
}
```

A material in `game.json` names the shader and sets its values:

```json
"materials": {
  "ripple": {"name": "Ripple", "colour": "#2a80ff", "shader": "ripple", "uniforms": {"speed": 1.5, "tint": [0.1, 0.6, 1.0]}}
}
```

The object uses the material by its id: `"material": "ripple"`.

- `time` and `vUv` are there without being declared.
- Setting `csm_DiffuseColor` keeps the game's lights and shadows on the surface. Setting `gl_FragColor` instead draws a flat colour with no lighting.
- Write the shader file before the `game.json` that names it. The other way round is refused.

[Shaders](https://docs.cashel.io/engine/making-games/shaders/) covers screen effects, moving shapes, sky, water and particles.

## One action on a key and a gamepad button

A control is a named action in `game.json`, and `bindings` lists every key and button that sets it off:

```json
"inputs": {
  "jump": {"label": "Jump", "bindings": ["key:space", "pad:south"]},
  "calm": {"label": "Calm the water", "bindings": ["key:e", "pad:west"]}
}
```

`pad:south` is A on an Xbox pad and Cross on a PlayStation one. `pad:west` is X or Square.

The `character.move` behaviour reads an action called `jump` by itself, so jumping needs no script. With `"air_jumps": 1` in its settings the player can also [double jump](https://docs.cashel.io/engine/game-files/behaviours/character-move/).

A script asks about the action, never the key. In `scripts/pond.luau`, holding E or X slows the ripples:

```luau
-- Holding the "calm" action slows the ripples down.
function on_tick(self, dt)
    local calm = game.held(workspace.Hero, "calm")
    script.Parent:SetShaderParameter("speed", if calm then 0.2 else 1.5)
end
```

`game.held` is true for as long as the action is held, and `game.pressed` only at the moment it goes down. [Controls](https://docs.cashel.io/engine/making-games/controls/) names every key and button.

## The whole game

These two files put the parts above together. An agent makes the game with `create_game`, then writes `shaders/ripple.glsl`, `game.json`, the scripts and the screen with `write_game_file`, and the scene after them. `add_game_font` comes last.

`game.json`:

```json
{
  "id": "coin-yard", "title": "Coin yard", "space": "3d", "scenes": ["yard"], "art": {},
  "state": {
    "score": {"label": "Score", "fields": {
      "coins": {"label": "Coins", "type": "int", "default": 0, "min": 0, "max": 999},
      "best": {"label": "Best", "type": "int", "default": 0, "min": 0, "max": 999}
    }},
    "plate": {"label": "Plate", "fields": {"off_at": {"label": "Off at", "type": "int", "default": 0, "min": 0, "max": 100000000}}}
  },
  "inputs": {
    "forward": {"label": "Forward", "bindings": ["key:w", "key:arrow_up"]},
    "back": {"label": "Back", "bindings": ["key:s", "key:arrow_down"]},
    "left": {"label": "Left", "bindings": ["key:a", "key:arrow_left"]},
    "right": {"label": "Right", "bindings": ["key:d", "key:arrow_right"]},
    "jump": {"label": "Jump", "bindings": ["key:space", "pad:south"]},
    "calm": {"label": "Calm the water", "bindings": ["key:e", "pad:west"]}
  },
  "rules": {}, "assets": {},
  "materials": {
    "ripple": {"name": "Ripple", "colour": "#2a80ff", "shader": "ripple", "uniforms": {"speed": 1.5, "tint": [0.1, 0.6, 1.0]}}
  }
}
```

`scenes/yard.json`:

```json
{
  "id": "yard", "name": "Yard",
  "children": [
    {"id": "ground", "name": "Ground", "shape": "box", "position": [0, -0.25, 0], "scale": [24, 0.5, 24], "body": "static", "color": "#4a5a3a"},
    {"id": "sun", "name": "Sun", "light": "directional", "rotation": [-12, 40, 0], "intensity": 2000, "color": "#ffb070"},
    {"id": "hero", "name": "Hero", "shape": "capsule", "position": [0, 1, 8], "scale": [0.8, 0.9, 0.8], "body": "kinematic", "player": 1, "script": "hero",
      "state": {"score": {"coins": 0, "best": 0}, "health": {"points": 5}},
      "behaviours": {
        "move": {"type": "character.move", "settings": {"walk_speed": 5.0, "air_jumps": 1}},
        "health": {"type": "health", "settings": {"most": 5, "when_out": "stay"}}
      },
      "children": [{"id": "camera", "name": "Camera", "camera": true, "position": [0, 3, 6], "rotation": [-20, 0, 0]}]},
    {"id": "coin-1", "name": "Coin 1", "shape": "sphere", "position": [0, 0.6, 5], "scale": [0.5, 0.5, 0.5], "body": "static", "sensor": true, "script": "coin", "color": "#ffd040"},
    {"id": "coin-2", "name": "Coin 2", "shape": "sphere", "position": [0, 0.6, 4], "scale": [0.5, 0.5, 0.5], "body": "static", "sensor": true, "script": "coin", "color": "#ffd040"},
    {"id": "plate", "name": "Plate", "shape": "box", "position": [0, 0.05, 2], "scale": [1.5, 0.1, 1.5], "body": "static", "sensor": true, "script": "plate", "state": {"plate": {"off_at": 0}}},
    {"id": "lamp", "name": "Lamp", "light": "point", "position": [-2.5, 2, 0], "intensity": 6000},
    {"id": "spikes", "name": "Spikes", "shape": "box", "position": [0, 0.1, -2], "scale": [2, 0.2, 1], "body": "static", "sensor": true, "color": "#c03030",
      "behaviours": {"hurt": {"type": "damage", "settings": {"amount": 1}}}},
    {"id": "pond", "name": "Pond", "shape": "box", "position": [6, 0.05, 0], "scale": [6, 0.1, 6], "body": "static", "material": "ripple", "script": "pond"}
  ]
}
```

[A small game as files](https://docs.cashel.io/engine/start/a-game-as-files/) explains the parts every scene has, such as `shape`, `body` and `children`.
