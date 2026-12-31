---
title: "Custom screen controls"
description: "A game can draw its own buttons, dials and whole screens, in any shape and style, and move them as the player points, presses or plays."
part: "making-games"
slug: "making-games/custom-screen-controls"
order: 164
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Custom screen controls

A game can draw its own buttons, dials and whole screens, in any shape and style, and move them as the player points, presses or plays. This guide has the drawing commands and a fuel gauge to start from. Read it when an ordinary button or bar doesn't suit the game's look.

Custom screen controls. Use the game's art direction to choose the control's silhouette, type, materials and motion. A game's screen script can draw a control, a layer or the full screen. Put `:c-draw="frame.paint"` on a normal element with space laid out for it. Its list of drawing commands uses pixels relative to the element's content box. The drawing follows the element's transforms and clips. Text, other controls and live 3D can sit over the drawing as children. `image-rendering: pixelated` on the element keeps its pictures and gradients as pixel art.

Commands are lists. Shapes take a CSS color or gradient. `path` takes SVG path data. `picture` names a game picture. Groups end with `["end"]`.

- `["rect", x, y, width, height, fill, radius?]`
- `["ellipse", centerX, centerY, radiusX, radiusY, fill]`
- `["line", x1, y1, x2, y2, paint, width]`
- `["path", svgPath, fill, stroke?, fillRule?]` with stroke `[paint, width, cap?, join?, dashes?]` and fill rule `"nonzero"` or `"evenodd"`
- `["picture", source, x, y, width, height, fit?, pixelated?]`
- `["clip", svgPath, fillRule?]`, `["layer", opacity, cssFilters?]` or `["transform", a, b, c, d, e, f]`

Use a real button or other control for focus, labels and actions. `c-hit-path` takes a filled SVG path in the same coordinates as `c-draw`. A bound `:c-hit-path` can change along with the drawing. Use `c-hit-rule="evenodd"` for holes. Put an `aria-label` or text on a control whose drawing supplies its face.

`@frame="draw_gauge(car.fuel.percent)"` calls `export function draw_gauge(local, fuel, input)` when it first shows or its arguments, size or input change. The engine appends `input`: the element's own content box as `width` and `height`, `pointer` (`{x, y, down}` in the drawing's pixels, also when it is outside the box, or null), `stick` (`{x, y}` from −1 to 1, with positive y down), and `focused` (the engine's own name for whichever element on the screen has focus, or null). To light a control up under the pointer or focus, keep its state from `@pointerenter`, `@pointerleave`, `@focus` and `@blur` and pass it in as an argument. `now` is the screen clock in seconds. `c-motion` requests fresh clock samples. Use `:c-motion="frame.moving"` for motion that settles. Without `c-motion`, a control that slides or scrolls along under a still pointer isn't called again, so keep it on while the control moves. A frame handler's `local` data is available as `frame.*` in the drawing, hit outline, hit rule and motion bindings. An input handler's values still use `local.*`. Pass them as `@frame` arguments and send gameplay actions from ordinary input handlers.

Limits: 16 frame handlers in view on a screen and 128 commands a drawing, with groups 8 deep. Each value a handler leaves in `local` is at most 2,048 bytes written out: one `path` can hold many marks, and a rich drawing can be split over stacked elements, `frame.back` on one and `frame.face` on the next. A hit outline written in the screen is at most 8 KB and 256 path commands, and a stroke at most 4,096 dashes. A handler call has work for about 200 turns of a plain loop. A drawing or handler that goes over leaves the control its label, focus and actions, while an outline that is empty or can't be read leaves nothing to press. The check names each one.

```html
<button id="gauge" aria-label="Fuel" @click="open('fuel-details')"
        @frame="draw_gauge(car.fuel.percent)" :c-motion="frame.moving"
        :c-draw="frame.paint" :c-hit-path="frame.hit"
        style="width: 144px; height: 56px; padding: 0; border: 0"></button>
```

```js screens/hud.js
export function draw_gauge(local, fuel, input) {
  const target = Math.max(0, Math.min(1, (fuel ?? 0) / 100));
  if (local.target !== target) {
    local.from = local.shown ?? target;
    local.target = target;
    local.since = now;
  }
  const t = Math.min(1, (now - local.since) / 0.16);
  local.shown = local.from + (target - local.from) * (1 - (1 - t) ** 3);
  local.moving = t < 1 && local.from !== target;
  const w = input.width, h = input.height, mid = h / 2;
  local.hit = `M4 ${mid} L20 8 H${w - 20} L${w - 4} ${mid} L${w - 20} ${h - 8} H20 Z`;
  local.paint = [["path", local.hit, "#20382f"],
                 ["line", 24, mid, 24 + local.shown * (w - 48), mid, "#ffe299", 4]];
}
```

Check with `read_game` screens `check`. Look at the control with take_game_screenshot's `screen`, and use the `playtest screens` guide to exercise input partway through the motion. Take game screenshots of moments in that playtest to judge how the motion and the control's focus look in play.
