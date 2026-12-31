---
title: "Moving clothes"
description: "A character's skirt, coat or cloak can swing, fold and lie on the body as it moves."
part: "making-games"
slug: "making-games/moving-clothes"
order: 181
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Moving clothes

A character's skirt, coat or cloak can swing, fold and lie on the body as it moves. This guide shows how a model marks a garment as cloth, which fabrics there are and the settings that choose how many characters wear it at once. Read it before making clothes that should move.

Moving clothes: a garment on a character that swings, folds and creases as the body moves and lies on it instead of passing through: a skirt, a dress, a coat, a cloak, a robe, a loose shirt, a scarf's tails. The model says which of its garments are cloth and nothing else is needed: no keyframes, no simulation settings, no extra objects. It is drawn that way in every style and changes nothing the game plays by: no collision, no save, no difference between players.

Make the garment as you would without it: a mesh of its own, skinned to the body's bones, so it already follows every clip. Then mark its object. In a Python recipe set a custom property, `skirt['cloth'] = 'wool'` or `cloak['cloth'] = {'like': 'wool', 'weight': 0.6, 'held': ['leftUpperArm', 'rightUpperArm']}`, and export with `export_extras=True`. In three.js set `mesh.userData.cloth` the same way. The mark covers the object and every mesh below it (buttons, a hem's trim, pockets), so they ride on the cloth; `False` on one of those leaves it out. A garment that is a part of a customisable character is marked in its own file and lies on whatever body and clothes it is worn over. Mark at most 8 garments on one model.

Fabrics: `True` or `cotton` (a light skirt or shirt), `silk` (floats), `knit` (a jumper: soft and heavy), `wool` (a cloak or a heavy coat), `denim`, `oilskin` (heavy, holds a fold) and `leather` (hangs heavy, hardly creases). A dictionary starts from one with `like` and changes what the look asks for: `weight` (kilograms a square metre, 0.05 to 2), `stretch` (how hard it is to stretch, 10 to 150), `bend` (how hard it is to fold, 0 to 0.002; the fabrics run from silk's 0.000006 to leather's 0.0008) and `held`.

Where it is pinned: a garment always hangs from its highest edge (a skirt's waist, a coat's collar and shoulders, a cloak's neck), and a belt, a strap or a harness modelled over it holds it in there. `held` names more bones whose part of it stays as it was modelled: the upper arms for a tight sleeve, the chest for a fitted bodice over a loose skirt. Leave tight things (trousers, gloves, boots, a fitted shirt, armour) unmarked: they look the same and cost nothing.

Model it so it can move. Cut it out from the skin all the way round, 1 to 3 cm on a person, more for a loose coat, and each layer outside the one under it. It may be a single sheet or have a thickness. Its own triangles carry the folds you see, so give a skirt or a cloak rows of faces about 3 to 5 cm apart from top to hem and a clean edge at the hem; a low-poly one with a few long faces still swings, in flat panels. Skin a skirt or a cloak to the hips, spine and thighs as you would for a clip, smoothly round the body: that is the shape it goes back to.

Then read make_game_model's answer: `facts.garments` lists each garment as it was read (`weight`, `stretch`, `bend`, `held`) with `moves`, whether it moves by itself on the body in that file, and a `cloth_left_out` warning says what kept one from moving, such as a bone that isn't there or a garment far too big for its body. A garment made in a file of its own has no `moves`: check_game_character says how it goes on the character that wears it. To see it, film the character walking, turning and stopping (film_game_shot, a `draft`) rather than judging it from a still, in which it hangs at rest.

In a game five settings on the world choose how much of it there is: `moving_clothes` (on unless set false), `moving_clothes_people` (the most characters at once, 4), `moving_clothes_reach` (how near, metres, 10), `moving_clothes_tries` (how closely it keeps its shape, 1 to 12; best left out, as the device's own is used unless set) and `moving_clothes_spacing` (how fine its folds are, metres, 0.05). /tune measures them for the game: a crowd wants more people and fewer tries; a game about one character seen from behind wants one, with finer folds. Clothes blow in the world's wind and its fans and gusts.

Everywhere else (further away, past that many characters, in the simple look, in an old browser or on a computer that can't do it) a garment follows its bones. So give a long skirt or a cloak springy bones as well (`cloth`, the `animation` guide): that is the swing people see there, and the two go over into each other.

Which cloth to use: this for clothes on a character; an object's `cloth` setting for a flag or a curtain that only moves in the picture; `soft` for cloth the game plays by, which things land on and tear (the `soft things` guide).
