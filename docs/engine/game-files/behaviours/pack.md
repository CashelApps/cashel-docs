---
title: "Pack (pack)"
description: "Carries items in slots, up to a weight: a player's pockets, a crate, a car's boot or a base's store."
part: "game-files"
slug: "game-files/behaviours/pack"
order: 465
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Pack (pack)

Carries items in slots, up to a weight: a player's pockets, a crate, a car's boot or a base's store. A player's pack picks items up, takes from containers near it, eats and drinks, holds a tool or weapon in hand and makes recipes. In 3D it also carries things with `holdable` whole, each its own object in its character's hand or on its back or hips, and swaps, drops and throws them. A screen text shows how many of an item it carries, such as {player.pack.wood}.

Other name: `inventory`. The `inventory` behaviour counts pickups without slots; use pack for new games.

Other name: `backpack`.

Other name: `bag`.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `carry` | Carries | number, 0 to 1000000 | `0.0` |  | The most it carries, in kilograms. 0 is no limit. |
| `draw_clip` | Take out clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip for taking out a thing that was put away, into the hand from its `grab` marker on. Empty plays the model's own `draw` clip, when it has one; `none` does it at once. |
| `drop` | Drop control | an input action's id | `"drop"` |  | The control that drops what is in hand (or else in its other hand), or else the last thing it carries, a step in front. A thing carried whole is let go of, falling if it has a body that falls; an item lies there as a copy of its item's object, to be picked up again. Give an item that can be dropped a look. A press that names a slot by its number or an item by its id (`press('drop', place.slot)`) drops what that slot of the pack holds instead, at once. |
| `drop_clip` | Drop clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip for dropping what is in hand, or setting it down when it has no body that falls. The hand lets go at the clip's `release` marker. Empty plays the model's own `drop` clip, when it has one; `none` does it at once. |
| `eat` | Eat control | an input action's id | `"eat"` |  | The control that eats, drinks or takes whatever in the pack helps most. A press that names a slot by its number, as screens and scripts count them, or an item by its id (a game screen's button on one slot, `press('eat', place.slot)`) takes that one instead. |
| `hand` | Hand control | an input action's id | `"next_item"` |  | The control that puts the next thing it carries whole, or else the next tool or weapon it carries, in hand. With only one thing carried whole, in hand, it puts that away. A press that names what to take out (a game screen's loadout button, or an AI move's `in_hand`) takes out the first named thing it carries instead. |
| `hand_point` | Holds in | a point of the model, by name: `rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight`, `hat`, or a bone's or marker's name | `"rightGrip"` |  | The point of its character's model a thing carried whole hangs on while in hand: `rightGrip`, in the right palm, for most; `leftGrip` for a left-handed character. |
| `holds_1` | Starts with 1 | an object in the scene | none |  | An item it carries as it comes into play, or in 3D a `holdable` thing it carries whole, such as a fighter's rifle: a copy of it, so make that object a template. |
| `holds_1_amount` | Starts with 1 amount | whole number, 1 to 100000 | `1` |  | How many of it. |
| `holds_1_place` | Starts with 1 in | one of `auto`, `hand`, `other_hand`, `stowed` | `"auto"` |  | Where it starts. `auto` puts an item in the pack's slots and carries a `holdable` thing that is no item whole, in hand while the hand is free and else stowed. `hand`, `other_hand` and `stowed` carry a `holdable` thing whole there, an item too, in 3D with `whole` above 0: in that hand while it is free, else stowed. A first-person pack that holds `in_view` holds it in front of the camera, so a player with no model holds it too. |
| `holds_2` | Starts with 2 | an object in the scene | none |  | An item it carries as it comes into play, or in 3D a `holdable` thing it carries whole, such as a fighter's rifle: a copy of it, so make that object a template. |
| `holds_2_amount` | Starts with 2 amount | whole number, 1 to 100000 | `1` |  | How many of it. |
| `holds_2_place` | Starts with 2 in | one of `auto`, `hand`, `other_hand`, `stowed` | `"auto"` |  | Where it starts. `auto` puts an item in the pack's slots and carries a `holdable` thing that is no item whole, in hand while the hand is free and else stowed. `hand`, `other_hand` and `stowed` carry a `holdable` thing whole there, an item too, in 3D with `whole` above 0: in that hand while it is free, else stowed. A first-person pack that holds `in_view` holds it in front of the camera, so a player with no model holds it too. |
| `holds_3` | Starts with 3 | an object in the scene | none |  | An item it carries as it comes into play, or in 3D a `holdable` thing it carries whole, such as a fighter's rifle: a copy of it, so make that object a template. |
| `holds_3_amount` | Starts with 3 amount | whole number, 1 to 100000 | `1` |  | How many of it. |
| `holds_3_place` | Starts with 3 in | one of `auto`, `hand`, `other_hand`, `stowed` | `"auto"` |  | Where it starts. `auto` puts an item in the pack's slots and carries a `holdable` thing that is no item whole, in hand while the hand is free and else stowed. `hand`, `other_hand` and `stowed` carry a `holdable` thing whole there, an item too, in 3D with `whole` above 0: in that hand while it is free, else stowed. A first-person pack that holds `in_view` holds it in front of the camera, so a player with no model holds it too. |
| `in_view` | Holds in view | yes or no | `false` |  | Holds the thing carried whole in hand in front of its player's first-person camera, low and to the right, instead of in its model's hand: for a first-person player who wears no model. |
| `leaves_when_empty` | Leaves when empty | yes or no | `false` |  | Leaves play once it carries nothing, as a dropped sack does. |
| `other_hand` | Other hand control | an input action's id | `"other_hand"` |  | The control that puts the next thing it carries whole, other than the one in hand, in its character's other hand: a second pistol, or a shield beside a sword. With nothing else to take out, it puts that away. A press that names what to take out puts the first named thing it carries whole there instead. A game without this control holds one thing at a time. |
| `other_hand_point` | Other hand | a point of the model, by name: `rightGrip`, `leftGrip`, `back`, `hipLeft`, `hipRight`, `hat`, or a bone's or marker's name | `"leftGrip"` |  | The point of its character's model a thing in its other hand hangs on: `leftGrip`, in the left palm, for most; a left-handed character, holding in `leftGrip`, holds its other hand's thing in `rightGrip` instead. |
| `pick` | Pick | one of `nearest`, `looked_at` | `"nearest"` |  | Which of the things in reach the use control picks up, or which container it empties, in 3D: `looked_at` takes the one nearest the way its player looks (under the crosshair), the nearer of two as near it, so a thing behind the player is never taken over one ahead; `nearest` takes the nearest, whichever way its player faces. Set `looked_at` for a first- or third-person game, `nearest` for a top-down one. A 2D game always takes the nearest. A game that wants a rule of its own sets `picks_up` to `never` and picks with a script, which has the same look test (`game.looked_at`). |
| `pick_up_clip` | Pick up clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip its character plays as it picks a thing up from about the waist, such as off a table: one of its model's, a keyframe clip of the game's, or one fitted from the library. The hand has the thing from the clip's `grab` marker on, or half way through a clip with none, and is bent onto the thing's own grip then. Empty plays the model's own `pick_up` clip, when it has one; `none` picks up at once, with no clip. A `holdable` thing's own `pick_up_clip` comes first. |
| `pick_up_low_clip` | Pick up off the ground clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip for a thing lying below its character's knees, with a `grab` marker as `pick_up_clip` has. Empty plays `pick_up_clip`, or the model's own `pick_up_low` clip. |
| `pick_up_walk` | Walks to pick up | yes or no | `true` |  | Whether its character, standing still, takes the last step to a thing out of its arm's reach and turns to face it as it picks it up with a clip. No reaches from where it stands. One on the move never stops for it, and one whose body faces the way its player looks never walks or turns. |
| `picks_up` | Picks up | one of `on_touch`, `on_press`, `never` | `"on_touch"` |  | Picks up items lying in the world when it touches them, when its player presses the use control near one, or never, as a crate. |
| `presses_wait` | Presses wait | yes or no | `true` |  | What a press to pick up, swap, drop or throw does while the hands are busy with a clip: `true` keeps the last one and does it as soon as they are free, `false` ignores it. |
| `reach` | Reach | number, 0.1 to 100 | `2.5` |  | How near an item or a container must be, in tiles (metres in 3D). |
| `sack` | Drops | an object in the scene | none |  | When it leaves play, what it carries is left in a copy of this object, such as a sack or a body, and so is anything an edit to what it wears leaves no slot for, where it stands; give that object a pack. Empty drops nothing when it leaves play, and each thing with no slot as its own item. |
| `slots` | Slots | whole number, 1 to 200 | `20` |  | How many slots it has, besides its worn slots. |
| `stow_clip` | Put away clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip for putting away what is in hand. It hangs where it is stowed from the clip's `stow` marker on. Empty plays the model's own `stow` clip, when it has one; `none` does it at once. |
| `stow_point` | Stows on | one or more points of the model, by name, with commas between, each a spot for one thing: `back`, `hipLeft`, `hipRight`, a bone's or marker's name, or a point of something its character wears; empty for none | `"back"` |  | The point of its character's model the things it carries whole but isn't holding hang on, such as a rifle on its `back`. Several names with commas between, such as `back, hipRight, hipLeft`, are several spots, each for one thing: a thing put away goes on the first that nothing else carried whole hangs on, and shares the first when all are taken. A point of something the character wears counts, such as a backpack's own point. Empty carries only what is in hand whole, so picking up another puts that down. |
| `throw` | Throw control | an input action's id | `"throw"` |  | The control that throws the thing carried whole in hand the way its player looks, in 3D. |
| `throw_clip` | Throw clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip for throwing what is in hand. It leaves at the clip's `release` marker, as fast as the hand moves then and the same way, or at `throw_speed` the way its player looks when the pack sets one. Empty plays the model's own `throw` clip, when it has one; `none` does it at once. |
| `throw_speed` | Throw speed | number, 0 to 60 | `8.0` |  | How fast it throws, in metres a second, the way its player looks. Left alone, a character with a throw clip throws as fast as its hand moves in it, and the same way. A thing with no body that falls is put down instead. |
| `use` | Use control | an input action's id | `"use"` |  | The control its player presses to pick up the item or whole thing in reach that `pick` picks (the nearest unless set), or to empty the container it picks. Needed for on-press pickups, and for whole things or containers. (Needed control on a player-controlled object.) |
| `wear` | Wear control | an input action's id | `"wear"` |  | The control that puts on the first thing it carries that is worn in one of its worn slots, taking off what that slot held; with nothing to put on, it takes off the last thing worn. A press that names a slot by its number or an item by its id (`press('wear', place.slot)`) puts that one on, swapping it with what a full slot held, or takes it off if it is worn. |
| `whole` | Carries whole | whole number, 0 to 8 | `2` |  | How many things with `holdable` it carries whole in 3D, the one in hand included: a rifle, a torch or a shield, each its own object hanging on its character. Picking up one more when full puts what is in hand down where the new one lay. 0 carries none. |
| `worn` | Worn slots | lower-case names separated by commas, such as `head, chest, legs, feet, ring`; empty for none | `""` |  | The slots things are worn in, before its other slots, each by the kind of thing it takes, such as `head, chest, legs, feet, ring, ring`: an item whose `worn_on` names a kind goes in a slot of that kind, one at a time, and nothing else does. Up to 16. What it starts holding that is worn in a slot it has starts worn there. With any, only worn clothing warms `needs`; a worn item's armour counts, and its `worn_look` shows on its wearer. Empty has none. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `crafting.making` | changes it when carried | its own object | The item it is making, for recipes that take time. |
| `crafting.ticks` | changes it when carried | its own object | How long it has been making it. |
| `needs.food` | changes it when carried | its own object | Fills food when it eats. |
| `needs.water` | changes it when carried | its own object | Fills water when it drinks. |
| `health.points` | changes it when carried | its own object | Gives or takes the health what it eats gives. |
| `status.give` | changes it when carried | its own object | Gives the effect what it eats gives. |
| `status.giver` | changes it when carried | its own object | Says nobody gave the effect what it eats gives. |
| `status.kind1` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind2` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind3` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind4` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind5` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind6` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind7` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.kind8` | reads it when carried | its own object | Finds the effect what it eats gives or ends. |
| `status.until1` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until2` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until3` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until4` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until5` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until6` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until7` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `status.until8` | changes it when carried | its own object | Ends the effect what it eats ends. |
| `look.yaw` | reads it when carried | its own object | Drops and throws what it carries whole the way it looks. |
| `look.pitch` | reads it when carried | its own object | Throws as far up or down as it looks. |
