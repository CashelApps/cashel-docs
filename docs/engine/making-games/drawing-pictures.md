---
title: "Drawing pictures"
description: "This guide draws sprites, walk cycles, tile sets, icons and sketched pictures as code, in pixel art or any other flat style."
part: "making-games"
slug: "making-games/drawing-pictures"
order: 154
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Drawing pictures

This guide draws sprites, walk cycles, tile sets, icons and sketched pictures as code, in pixel art or any other flat style. Read it before drawing a picture for a 2D game, or one a 3D game shows on a card or a screen.

Drawing pictures: a flat picture written as code with draw_game_picture: a sprite, a sheet of animation frames, a tile set, an icon, a card, a sign, a backdrop. The code draws exact shapes, paths and noise, so a change is a changed line and one recipe always gives one picture. This is skill, not a set of pictures: decide what this game's picture has to say, then draw that, and never carry one game's drawing to another.

1. Plan before drawing: Settle what it shows, how large it stands on the screen and what stands beside it. Read the art sheet in the recipe (`artSheet()` in JavaScript, `cashel.sheet()` in Python, nothing when the game has none) and take its colours from there. Things that stand together share one pixel size, one light direction, one outline rule and one short palette: that is what makes separate pictures look like one game. To match a picture the game has, name it in `uses` and read its colours, or recolour it with `replace`.

2. Big shapes first: Draw the whole outline in one colour and look at it: it must read as the thing with nothing inside it. Then the large parts, then a lighter and a darker shade of each on its lit and far side, then a few marks where the eye goes first (a face, a hand, a blade), and the outline last. `mirror` copies one half onto the other, so draw half a body once, mirror it, then draw what differs. `rect`, `circle`, `ellipse`, `polygon`, `line` and `path` draw shapes; `grid` types a small picture as text, a letter a pixel; `part` and `blit` cut and reuse a piece. Noise from `Field` coloured with `fromField` (`cashel.field` and `from_field` in Python) makes ground, bark, cloud, rust and stone.

3. Styles: Every style is drawn from the same calls. For pixel art give the canvas a `palette`, keep edges hard, `dither` where a soft shade would go, and draw at the art's own size, never larger and shrunk. For cartoon and toon use smooth paths, flat colour, one shadow shape and an even outline. For low-poly build the thing from polygons, each one shade. For hand-drawn give shapes and paths a `sketch`: hatching, scribble and a wobble, another hand for another seed. For realistic or painted use `smooth` shapes, noise at several scales and many close colours, with no outline.

4. Frames that move: Make a `Sheet` of one frame size and draw every frame with the same code and other numbers (a lift, a swing, a lean), so nothing flickers that shouldn't move. Keep the feet on one line and the middle on one column. Give the two far ends of the move their full reach and the frames between them less; a cloak, a plume or hair follows a frame late. `add` names each frame's animation, `animation` its speed and whether it repeats, `ms` how long one frame shows when it differs, and `hit` and `hurt` boxes mark where a blow lands and where it is felt. In a 2D game the answer has a `sprite_animations` edit for each object that shows the sheet; one that shows it later takes the same text, from the answer's `sprite_animations`, with `sprite_animation` naming the one it starts with.

5. Tiles that meet: Draw each tile to meet itself: noise with a whole `period` across the tile, marks that leave one side and come back on the other (`shift` with `wrap` brings the seam to the middle to look at). `Tileset` lays them out, and `add` gives the letter a tile map's `tiles` writes for each. Bind the picture to the map's `tileset` slot and set `tile_pixels` to the tile's side. Make two or three of any ground that covers much of the screen, so it doesn't show as a grid.

6. Where it goes: Apply the edits in `add` inside a request, then use the asset by its id: an object's `sprite` slot, a tile map's `tileset`, a screen's picture (`<img src="id">`) or a map of a game material. A normal map (`normals`, kept as `<asset>-normals`) says which way each pixel faces, so lights shade the picture: name it as a material's `normal_map`. A 3D object wears that material. So does a 2D sprite or tile map: set its `material` and leave its own picture bound, and a torch lights the side that faces it. A surface that covers a 3D model or its ground is make_game_material's work instead.

7. Look, then change it: Open the picture the answer shows at the size a player sees it, then see it in the game, against its real background. Weak silhouette, muddy colours and a jumping frame show there first. Give a JavaScript recipe `params` for what you will want to turn (a size, a colour, how worn it is), and draw variants by calling again with new `values` or `seed` and no `recipe`. Notes in the answer say what the drawing noticed, such as a shape off the canvas or a colour that isn't in the palette.

Walk cycle recipe: A test of the calls for four frames with a normal map; every call works. Not a sprite to copy or start from. As a JavaScript recipe:

```js
// A knight walking: half of it drawn and mirrored, legs and arms by the
// frame, an outline last. 32 pixels a side, four frames.
import { Canvas, Sheet } from 'cashel/draw';

const palette = ['clear', '#1a1c2c', '#566c86', '#94b0c2', '#f4f4f4', '#b13e53', '#ffcd75', '#5d275d'];

export default function build() {
  const sheet = new Sheet(32, 32);
  for (const [lift, swing] of [[0, 0], [1, 2], [0, 0], [1, -2]]) {
    const c = new Canvas(32, 32, { palette });
    // The left half: helmet, chest and shoulder.
    c.rect(11, 6 - lift, 5, 8, 3).rect(12, 9 - lift, 4, 2, 1);
    c.rect(10, 15 - lift, 6, 8, 2).rect(8, 15 - lift, 3, 3, 3);
    c.mirror('x');
    // What isn't the same on both sides: a plume, legs, a sword.
    c.polygon([[16, 6 - lift], [23, 2 - lift], [25, 6 - lift], [20, 7 - lift]], 5);
    c.rect(11, 23, 4, 6 - Math.max(swing, 0), 7);
    c.rect(17, 23, 4, 6 - Math.max(-swing, 0), 7);
    c.line(25, 22 - lift, 28, 10 - lift - Math.abs(swing), 4);
    // Shade on the chest, one pixel in four.
    c.dither(1, { amount: 0.25, on: 2 }).outline(1);
    sheet.add(c, 'walk');
  }
  sheet.animation('walk', { fps: 8 });
  return { picture: sheet, normals: sheet.normals({ bevel: 3, steps: 3 }) };
}
```

The same as a Python script, for a Studio that offers `python`:

```python
"""A knight walking: half of it drawn and mirrored, legs and arms by the
frame, an outline last. 32 pixels a side, four frames."""

import cashel
from cashel import draw

PALETTE = ["clear", "#1a1c2c", "#566c86", "#94b0c2", "#f4f4f4", "#b13e53", "#ffcd75", "#5d275d"]

sheet = draw.Sheet(32, 32)
for lift, swing in [(0, 0), (1, 2), (0, 0), (1, -2)]:
    c = draw.Canvas(32, 32, palette=PALETTE)
    # The left half: helmet, chest and shoulder.
    c.rect(11, 6 - lift, 5, 8, 3).rect(12, 9 - lift, 4, 2, 1)
    c.rect(10, 15 - lift, 6, 8, 2).rect(8, 15 - lift, 3, 3, 3)
    c.mirror("x")
    # What isn't the same on both sides: a plume, legs, a sword.
    c.polygon([(16, 6 - lift), (23, 2 - lift), (25, 6 - lift), (20, 7 - lift)], 5)
    c.rect(11, 23, 4, 6 - max(swing, 0), 7)
    c.rect(17, 23, 4, 6 - max(-swing, 0), 7)
    c.line(25, 22 - lift, 28, 10 - lift - abs(swing), 4)
    # Shade on the chest, one pixel in four.
    c.dither(1, 0.25, 4, on=2).outline(1)
    sheet.add(c, "walk")
sheet.animation("walk", fps=8)

cashel.keep(picture=sheet, normals=sheet.normals(bevel=3, steps=3))
```
