---
title: "Finding, making and removing objects"
description: "These calls find objects by name, kind or distance, make new ones from a template and remove them."
part: "scripting"
slug: "scripting/finding-making-and-removing-objects"
order: 7
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Finding, making and removing objects

These calls find objects by name, kind or distance, make new ones from a template and remove them. They also cast rays and shapes, which means asking "what would a line or a ball hit if it went from here to there?". Use them for spawning, picking targets, line of sight and finding a free spot.

## `game.spawn(kind, x, y)`

Makes a copy of a document object at a position and returns it. The copy comes into play at the end of the tick with its starting values, so it first runs its own script on the next tick. Until then the same call can give it other starting values, a colour and a size with `set_copy`, `set_copy_colour`, `set_copy_transparency` and `set_copy_size`. From API 185, in Luau, the same call can also hand it to `set`, `set_value`, `set_size`, `set_rotation`, `set_velocity` and `set_velocity_xyz`, which set it up in call order before it enters play, so a dynamic copy starts already moving, and from API 200 to `set_colour`, `set_light`, `set_glow`, `set_shader_parameter`, `tween` and `tween_stop`, so it enters play already tinted, glowing or on its way. Keep no copy's number past the call: a later call or tick may find it names another copy, or none. A copy of a template brings everything the template holds, each a copy of its own placed as the template holds it, or none of it when the game has no room for all of it. From API 228, in Luau, `set_tint` takes a 3D copy too, so it enters play painted.

Takes:

- `kind` (kind): the document object to copy
- `x` (number): across
- `y` (number): up

Returns `copy` (copy): the copy, until it enters play.

Stops with an error when it is called outside a hook, while the script loads; or the scene has no such object; or a coordinate is not a finite number; or the tick already made its most copies; or the object is a template holding more than 1024 objects, which a copy can't bring.

Added in script API 1.

This form since script API 12.

## `game.despawn(object)`

Takes an object out of play at the end of the tick. Until then it can still be read, but `exists`, `nearby` and `objects` leave it out and its own hooks are not called again. The parts it holds in the scene go with it, a sword and a hat on an enemy, with what those hold. A part stays when it has a behaviour, a script, a body, a camera, a player or somebody riding it, when it is a screen object, or when it was let go or hung on another object. A copy of a template takes everything it brought.

Takes:

- `object` (object): the object

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

## `game.nearby(x, y, radius, [component])`

The objects within a distance of a point, nearest first (ties by handle), optionally only those carrying a component. It costs about 5 ns of work for each object it looks at, and 60 ns for each one it finds. With a component it looks only at the objects carrying it. A radius taking in most of the world looks at every object. An object the scene puts inside another, such as a lamp on a cart, is found where it is drawn, not by its place on its holder, and each one that this tick's calls moved costs a look too.

Takes:

- `x` (number): across
- `y` (number): up
- `radius` (number): the distance, 0 or more
- `component` (component, optional): only objects carrying this

Returns `objects` (objects): the objects found.

Stops with an error when it is called outside a hook, while the script loads; or the point or radius is not a finite number, or the radius is negative; or the game declares no such component.

## `game.objects([component])`

Every object in play, in handle order, optionally only those carrying a component. Without one it costs about 5 ns of work for each object in the world. With one it looks only at the objects carrying it, 5 ns each, so a component ten objects carry costs the same in a scene of 100 objects as in one of 10,000. Each object it lists costs 40 ns more.

Takes:

- `component` (component, optional): only objects carrying this

Returns `objects` (objects): the objects.

Stops with an error when it is called outside a hook, while the script loads; or the game declares no such component.

## `game.first_object([component])`

The first live handle in the same order as `objects(component)`, or nil when there is no match. Give a component to search just its members. The search stops at the first live match and returns a single object.

Takes:

- `component` (component, optional): only objects carrying this

Returns `object` (object or nil): the first one in play, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the game declares no such component.

Added in script API 150.

## `game.find(kind)`

The first object in play made from a document object (its kind: what `kind` answers and `spawn` copies), in handle order, or nil when none is in play: the one match or scoreboard object a game has, say. It looks only at the objects of that kind, so it costs the same however many other objects are in play, and 5 ns of work for each one of that kind leaving play that it passes over.

Takes:

- `kind` (kind): the document object

Returns `object` (object or nil): the first one in play, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the scene has no such object.

Added in script API 91.

## `game.find_all(kind)`

Every object in play made from a document object, in handle order: every copy of it made in play, and the original while it is in play. It looks only at the objects of that kind, so a kind with ten objects costs the same in a scene of 100 objects as in one of 10,000: 5 ns of work for each object of the kind, and 40 ns for each it lists.

Takes:

- `kind` (kind): the document object

Returns `objects` (objects): the objects.

Stops with an error when it is called outside a hook, while the script loads; or the scene has no such object.

Added in script API 91.

## `game.children(object, [all])`

The objects an object holds in the scene that are in play, such as the blade a sword holds or a foe's health bar, in the scene's order. A copy answers its own parts, the ones that came into play with it. With `all`, everything it holds through every level, each after what holds it. A part that a script or a hand hung on something else, or that was let go, is held no more, and what a character only picked up is in `game.carried`. It is as of the start of this batch of scripts, so a copy's parts are found from the tick it is in play. In Luau, `obj:FindFirstChild("Blade")` finds one by its name.

Takes:

- `object` (object): the object
- `all` (boolean, optional): whether to list everything through every level; only what it holds itself when left out

Returns `objects` (objects): the objects it holds.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 252.

## `game.parent(object)`

The object that holds an object in the scene, or nil for one that nothing holds, and for a part that hangs on something else now or whose holder left play. A copy's part answers the copy it came into play with. What a held thing hangs on, whoever picked it up, is `game.holder`. It is as of the start of this batch of scripts.

Takes:

- `object` (object): the object

Returns `holder` (object or nil): what holds it.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 252.

## `game.spawn_xyz(kind, x, y, z, [qx], [qy], [qz], [qw])`

Makes a copy of a document object at a 3D position, turned, and returns it, the way `spawn` does, and from API 185 the same call can set it up as `spawn` says: a projectile can be given its speed with `set_velocity_xyz` and its values with `set` before it enters play. A flat object keeps only `x` and `y`.

Takes:

- `kind` (kind): the document object to copy
- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer
- `qx` (number, optional): the rotation quaternion's x; when left out, a template's own rotation, or none for any other object
- `qy` (number, optional): the rotation quaternion's y
- `qz` (number, optional): the rotation quaternion's z
- `qw` (number, optional): the rotation quaternion's w

Returns `copy` (copy): the copy, until it enters play.

Stops with an error when it is called outside a hook, while the script loads; or the scene has no such object; or a coordinate or rotation part is not a finite number; or the rotation is all zeros; or the tick already made its most copies; or the object is a template holding more than 1024 objects, which a copy can't bring.

Added in script API 3.

This form since script API 12.

## `game.set_copy(copy, field, value, [y])`

Gives a copy this call made a starting value in place of the one its document object starts with, before it enters play. The value is kept as `set` keeps it, and goes with the copy, so every machine makes the same object. Setting it again keeps the last. Since script API 250 a field that points at another object takes one as `set` does, or another copy this call made.

Takes:

- `copy` (copy): a copy from `spawn` or `spawn_xyz` this call made
- `field` (field): the field, as `component.field`
- `value` (value): the value (for a vector, its x)
- `y` (number, optional): for a vector, its y

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the copy is not one this call made with `spawn` or `spawn_xyz`; or the game declares no such field; or a copy of the document object does not start with the field; or the value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or the tick already set 4,096 things on copies, the most it can; or the value points at an object that is not in play.

Added in script API 12.

## `game.set_copy_value(copy, field, value, [b], [c], [d])`

Gives a copy this call made a starting value of any kind: what `set_copy` sets, and a 3D vector, a colour or text as `set_value` takes them. Text costs 40 ns of work, and 1.6 ns more for each byte. Finding the object a value points at costs 50 ns (since script API 250).

Takes:

- `copy` (copy): a copy from `spawn` or `spawn_xyz` this call made
- `field` (field): the field, as `component.field`
- `value` (value): the value (a vector's x, a colour's red, or text)
- `b` (number, optional): a vector's y, or a colour's green
- `c` (number, optional): a 3D vector's z, or a colour's blue
- `d` (number, optional): a colour's opacity, 1 when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the copy is not one this call made with `spawn` or `spawn_xyz`; or the game declares no such field; or a copy of the document object does not start with the field; or the value is the wrong kind, not finite, not whole for a whole-number field, or not one of a choice's options; or the text is not UTF-8, or is longer than its field holds; or the copy's text would come to more than 384 bytes; or the tick's scripts already wrote 1 MiB of text; or the tick already set 4,096 things on copies, the most it can; or the value points at an object that is not in play.

Added in script API 146.

## `game.set_copy_colour(copy, red, green, blue, [transparency])`

Gives a copy this call made the colour it enters play with, as `set_colour` would once it is in play.

Takes:

- `copy` (copy): a copy from `spawn` or `spawn_xyz` this call made
- `red` (number): from 0 to 1
- `green` (number): from 0 to 1
- `blue` (number): from 0 to 1
- `transparency` (number, optional): from 0 (solid) to 1; its document object's when left out

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the copy is not one this call made with `spawn` or `spawn_xyz`; or a part is not a number; or the tick already set 4,096 things on copies, the most it can.

Added in script API 12.

## `game.set_copy_transparency(copy, transparency)`

Gives a copy this call made the transparency it enters play with, keeping its colour.

Takes:

- `copy` (copy): a copy from `spawn` or `spawn_xyz` this call made
- `transparency` (number): from 0 (solid) to 1

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the copy is not one this call made with `spawn` or `spawn_xyz`; or it is not a number; or the tick already set 4,096 things on copies, the most it can.

Added in script API 12.

## `game.set_copy_size(copy, x, y, [z])`

Gives a copy this call made the size it enters play with, as `set_size` would once it is in play; what it touches follows.

Takes:

- `copy` (copy): a copy from `spawn` or `spawn_xyz` this call made
- `x` (number): the width, or the scale across
- `y` (number): the height, or the scale up
- `z` (number, optional): the scale towards the viewer; a flat object has none

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the copy is not one this call made with `spawn` or `spawn_xyz`; or a part is not a number from 0.001 to 1,000,000; or the tick already set 4,096 things on copies, the most it can.

Added in script API 12.

## `game.kind_carries(kind, field)`

Whether a copy of a document object starts with a field, so `set_copy` can give it a value. It can be asked while the script loads.

Takes:

- `kind` (kind): the document object
- `field` (field): the field, as `component.field`

Returns `carries` (boolean): whether its copies start with it.

Stops with an error when the scene has no such object; or the game declares no such field.

Added in script API 12.

## `game.plain_kind(shape)`

The document object the engine copies for a plain part of a shape: a solid, anchored block or ball, grey, one unit across, with no script. `Instance.new("Part")` copies it. It can be asked while the script loads.

Takes:

- `shape` (text): `"block"` or `"ball"`

Returns `kind` (kind or nil): the plain part's kind, or nil when the game has none.

Stops with an error when the shape is not `"block"` or `"ball"`.

Added in script API 12.

## `game.nearby_xyz(x, y, z, radius, [component])`

The objects within a distance of a 3D point, nearest first (ties by handle), optionally only those carrying a component. It costs about 5 ns of work for each object it looks at, and 60 ns for each one it finds. With a component it looks only at the objects carrying it. A radius taking in most of the world looks at every object. An object the scene puts inside another, such as a lamp on a cart, is found where it is drawn, not by its place on its holder, and each one that this tick's calls moved costs a look too.

Takes:

- `x` (number): across
- `y` (number): up
- `z` (number): towards the viewer
- `radius` (number): the distance, 0 or more
- `component` (component, optional): only objects carrying this

Returns `objects` (objects): the objects found.

Stops with an error when it is called outside a hook, while the script loads; or the point or radius is not a finite number, or the radius is negative; or the game declares no such component.

Added in script API 3.

## `game.cast_ray(x, y, z, dx, dy, dz, [filter], [only])`

The first solid object a ray meets, or nil: from a point, along a direction whose length is how far it looks (up to 10,000). It sees objects where physics last left them, at the start of this tick's scripts, and passes through triggers. In a flat game it goes along its x and y alone and answers with z 0. A ray that meets the ground answers with its terrain, and one that meets a block of a world made of blocks with the World object. It also pays for what it may pass: the terrain under its path, more for finer terrain, and the objects along it. Low over the most detailed terrain, a ray 50 metres long costs about as much work as 9 rays that pass nothing, and one across a 1 km terrain about 160; passing 100 objects adds about one more.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `dx` (number): the direction and distance, across
- `dy` (number): the direction and distance, up
- `dz` (number): the direction and distance, towards the viewer
- `filter` (objects, optional): up to 32 objects the ray passes through
- `only` (boolean, optional): when true, the ray sees only the filter's objects instead

Returns `object` (object or nil): the object met; `x` (number or nil): where, across; `y` (number or nil): where, up; `z` (number or nil): where, towards the viewer; `nx` (number or nil): the way the surface faces, across; `ny` (number or nil): the way the surface faces, up; `nz` (number or nil): the way the surface faces, towards the viewer; `distance` (number or nil): how far along the ray.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the filter has more than 32 objects, or something that is not an object; or the scripts cast more than 1,024 rays in one batch of scripts.

Added in script API 4.

## `game.cast_ray_water(x, y, z, dx, dy, dz, [filter], [only])`

The same as `cast_ray`, except that the ray also meets the surface of water, as the waves have it at the start of this tick's scripts, and returns the water's object with the surface's normal. The filter applies to water's objects as to any other. `workspace:Raycast` uses it unless its `RaycastParams.IgnoreWater` is true. It pays more for the water it may cross: straight down through a sea, about as much work as 2 rays that ignore water; level for 100 metres across one, about 13. A ray that can't reach any water costs as a plain ray.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `dx` (number): the direction and distance, across
- `dy` (number): the direction and distance, up
- `dz` (number): the direction and distance, towards the viewer
- `filter` (objects, optional): up to 32 objects the ray passes through
- `only` (boolean, optional): when true, the ray sees only the filter's objects instead

Returns `object` (object or nil): the object or water met; `x` (number or nil): where, across; `y` (number or nil): where, up; `z` (number or nil): where, towards the viewer; `nx` (number or nil): the way the surface faces, across; `ny` (number or nil): the way the surface faces, up; `nz` (number or nil): the way the surface faces, towards the viewer; `distance` (number or nil): how far along the ray.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the filter has more than 32 objects, or something that is not an object; or the scripts cast more than 1,024 rays in one batch of scripts.

Added in script API 18.

## `game.put_back([kind])`

Puts the scene back as this tick ends, as each new round of the world's `match` does: a game's own rounds, a room tried again, a puzzle started over. With no kind, every object marked `resets` goes back as the scene starts it, and the copies of marked objects made in play leave, carrying what they hold with them, unless something that stays holds them, such as a grenade in a player's hand; copies the start-up step made stay. With a kind, that one object of the scene goes back on its own, marked or not, and its copies stay. An object still in play keeps its handle, so what names it names it still; one that left play comes back with a new one. Each comes back whole: its place, body, look, values, pack and the scene's joints and couplings, even a joint a script cut, with the parts that go with it when it is despawned; one of those in play that sets `resets` to false stays as it is. The world object, players' and AI players' objects, a template and what a player plays as the tick ends never go back: a template or a player's object named is a fault. A marked part that left play with what holds it waits for its holder: one whose holder isn't marked, or was a player's, stays gone. It is refused in the start-up step; a replay of the tick puts back the same.

Takes:

- `kind` (kind, optional): the scene's object to put back on its own; nil for every marked one

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step; or the scene has no such object; or this tick already made as many changes as it may.

Added in script API 154.

## `game.find_spot([anchor], [x], [y], [z], [thing], [width], [height], [depth], [side], [gap], [reach], [facing], [yaw], [needs], [steepest])`

Finds a clear spot for a thing near an object or a point: standing on still ground, touching nothing solid, in the anchor's sight, and as near the place wanted as it can be: a car beside the player, loot dropped clear of the walls, a player coming back. It gives the same answers as the Studio's `find_spot` and spawners' `clear_spot`, in 3D and 2D. It answers `"found"`, where the thing's own position goes, its turn as a unit quaternion (in 2D, the cosine and sine of its angle and two zeros) and the object it stands on; or a short sentence saying why nothing fits, and nothing more. Give the anchor as an object, or nil and a point; the thing as an object, or nil and its width, height and depth in metres (its bottom middle goes at the answer). `side` is `front`, `behind`, `left`, `right` or `any` in the anchor's own terms; `facing` is `anchor`, `towards`, `away`, `road` or `keep`, or `yaw` turns it a number of degrees; `needs` is words among `walkable` (on the walking map), `road` (on a lane's middle, as a car), `floats` (on water), `lean` (tilted with sloping ground) and `copy` (a copy goes there, so the thing itself stays in the way). It reads the world as this batch of scripts began, as a ray does, so every machine finds the same spot and a rollback finds it again: objects moved this call are where they were. It costs about 5 µs of work, 3 ns for each object in play for each object it names, and 4 µs for each place it tries, as many as the call's work can pay for: a search that runs out says so. From API 243 `needs` also takes `unseen`: out of every player's sight, behind something solid or, in 3D, behind their backs, so nobody sees a thing appear with all it brings. Anything solid hides it, glass and railings too. Each look through a player's eyes costs as a place tried does, and finding the players 3 ns more for each object in play. It also takes `off_road`: clear of every road and crossing, as on a pavement.

Takes:

- `anchor` (object, optional): what it goes near; nil to give a point instead
- `x` (number, optional): the point, across, with no anchor
- `y` (number, optional): the point, up (down the screen in 2D)
- `z` (number, optional): the point, towards the viewer; 0 when left out
- `thing` (object, optional): what goes there; nil to give a size instead
- `width` (number, optional): the thing's width, metres
- `height` (number, optional): the thing's height, metres
- `depth` (number, optional): the thing's depth, metres; its width when left out
- `side` (text, optional): `front`, `behind`, `left`, `right` or `any`; `any` when left out
- `gap` (number, optional): metres between the anchor's edge and the thing's, up to 200; 0 when left out
- `reach` (number, optional): how far from the place wanted it looks, up to 200 metres; 20 when left out
- `facing` (text, optional): `anchor`, `towards`, `away`, `road` or `keep`; `anchor` when left out
- `yaw` (number, optional): degrees turned left from facing -z (+x in 2D), in place of `facing`
- `needs` (text, optional): words among `walkable`, `road`, `floats`, `lean` and `copy`; from API 243 also `unseen` and `off_road`
- `steepest` (number, optional): the steepest ground it stands on, 0 to 80 degrees; 30 when left out

Returns `found` (text): `"found"`, or why nothing fits; `x` (number or nil): where its position goes, across; `y` (number or nil): up; `z` (number or nil): towards the viewer; `qx` (number or nil): its turn; `qy` (number or nil): its turn; `qz` (number or nil): its turn; `qw` (number or nil): its turn; `on` (object or nil): the object it stands on, if any.

Stops with an error when it is called outside a hook, while the script loads; or an object does not exist; or a number is not finite; or neither or both of the anchor and a point, or the thing and a size, are given; or the size is not more than 0 and at most 1,000 metres each way; or the side, the facing or a word of the needs is not one of its words; or both a facing and a yaw are given; or a point's x, y or z is more than 1,000,000 metres from the world's middle; or the gap is not 0 to 200 metres, the reach not more than 0 and at most 200 metres, or the steepest not 0 to 80 degrees.

Added in script API 67.

## `game.stage(director, situation, near)`

Has a director stage one of the game's situations near an object now, whatever its `every` and `off` say: an ambush when a door opens, a rescue when the radio is used. `director` is an object with the `director` behaviour, and the situation is one of the game's `situations/<id>.json`, whether or not that director's own list names it. The director's rules hold: no more than its `most_running` are out at once; the first of the cast stands about `reach_least` to `reach_most` metres (tiles in 2D) from `near`, up to 20 more to find a clear place, and never nearer than `reach_least` to a player; the rest stand round it; with the director's `unseen` on, as it is unless set off, every one appears out of every player's sight; and either the whole cast fits or nothing is staged. It answers `"started"`, or a short sentence saying why nothing was, so a script can try again a second later. A staging that starts enters play later this tick, and the director's object hears `situation_started` from `near` with the situation's id as its note, then `situation_over` when it is over; the director clears it up as it does its own. It reads the world as this batch of scripts began, as `find_spot` does, so every machine stages the same thing and a rollback stages it again. It costs about 5 µs of work, 9 ns for each object in play, and 4 µs for each place it tries and each look through a player's eyes. It never spends the last quarter of the work the call has left, so your script always goes on: a search that stops there says so, and the next try looks somewhere else.

Takes:

- `director` (object): the object with the `director` behaviour
- `situation` (text): the situation's id
- `near` (object): what it is staged near, usually a player's character

Returns `answer` (text): `"started"`, or why nothing was staged.

Stops with an error when it is called outside a hook, while the script loads; or it is called in the start-up step, which builds the world before play, and a staging is part of play; or an object does not exist; or the situation is not text, or not 1 to 32 lower-case letters, digits and _; or the tick's scripts already raised all 64 events a tick can raise, and a staging is heard as one; or this tick already made as many changes as it may.

Added in script API 243.

## `game.cast_ray_material(x, y, z, dx, dy, dz, [filter], [only], [water])`

The same as `cast_ray`, and `cast_ray_water` when `water` is true, and also says what material the ray met: a terrain's material where it met a terrain, `Water` for water's surface, and any other object's `Material` (`Plastic` unless a script made it of another), as Roblox's `RaycastResult.Material` says. `workspace:Raycast` uses it.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `dx` (number): the direction and distance, across
- `dy` (number): the direction and distance, up
- `dz` (number): the direction and distance, towards the viewer
- `filter` (objects, optional): up to 32 objects the ray passes through
- `only` (boolean, optional): when true, the ray sees only the filter's objects instead
- `water` (boolean, optional): when true, the ray also meets water's surface

Returns `object` (object or nil): the object or water met; `x` (number or nil): where, across; `y` (number or nil): where, up; `z` (number or nil): where, towards the viewer; `nx` (number or nil): the way the surface faces, across; `ny` (number or nil): the way the surface faces, up; `nz` (number or nil): the way the surface faces, towards the viewer; `distance` (number or nil): how far along the ray; `material` (text or nil): the material met, such as `Grass` or `Plastic`.

Stops with an error when it is called outside a hook, while the script loads; or a number is not finite; or the filter has more than 32 objects, or something that is not an object; or the scripts cast more than 1,024 rays in one batch of scripts.

Added in script API 26.

## `game.cast_ray_group(x, y, z, dx, dy, dz, [filter], [only], [water], [group])`

The same as `cast_ray_material`, cast as a body of a collision group: it passes what that group passes, as Roblox's `RaycastParams.CollisionGroup` says. The other ray functions look as `Default` once a game has groups.

Takes:

- `x` (number): the start, across
- `y` (number): the start, up
- `z` (number): the start, towards the viewer
- `dx` (number): the direction and distance, across
- `dy` (number): the direction and distance, up
- `dz` (number): the direction and distance, towards the viewer
- `filter` (objects, optional): up to 32 objects the ray passes through
- `only` (boolean, optional): when true, the ray sees only the filter's objects instead
- `water` (boolean, optional): when true, the ray also meets water's surface
- `group` (text, optional): the collision group it looks as; `Default` when left out

Returns `object` (object or nil): the object or water met; `x` (number or nil): where, across; `y` (number or nil): where, up; `z` (number or nil): where, towards the viewer; `nx` (number or nil): the way the surface faces, across; `ny` (number or nil): the way the surface faces, up; `nz` (number or nil): the way the surface faces, towards the viewer; `distance` (number or nil): how far along the ray; `material` (text or nil): the material met, such as `Grass` or `Plastic`.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or a number is not finite; or the filter has more than 32 objects, or something that is not an object; or the scripts cast more than 1,024 rays in one batch of scripts.

Added in script API 257.

## `game.user_data(object, offset, [model])`

A part of the object's immutable JSON data. Start at byte offset 0 and continue with the next offset until `more` is false. With model on, reads the bound model's glTF extras and their locations; otherwise reads the object's own data. Absent data returns nil. It is game configuration, not shared state.

Takes:

- `object` (object): the object
- `offset` (integer): the next byte offset, starting at zero
- `model` (boolean, optional): read the bound model's node data instead

Returns `part` (text or nil): one UTF-8-safe part of the JSON, or nil; `next` (integer or nil): the next byte offset; `more` (boolean or nil): whether more parts remain.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the offset is outside the data or inside a UTF-8 character.

Added in script API 72.

## `game.setting(object, key, [behaviour])`

What one of the object's settings is now: as a script changed it with `set_setting`, else the object's own value in the scene, else the setting's default. `behaviour` says whose setting it is: a behaviour the object carries, by its kind or its id on the object, or `object` for the object's own, such as its `material`. Left out, it reads the behaviour the calling script carries out, so a game's own behaviour (`game.<name>`) or a plugin's reads its settings as `game.setting(self, "speed")`, and then the one setting by that name a script may change, a behaviour's before the object's own. The key may be the familiar name a setting answers to, such as `WalkSpeed`. A number, yes or no and text read as themselves, a choice as its word, a vector as a list of its two or three numbers, a colour as `#rrggbbaa` text and an object, asset or material as its id. Nil when the object has no such setting, nothing gives it a value, or it is one read another way, such as where the object is (`position`) or its colour (`colour`). In Luau, a copy this call made with `spawn` or `spawn_xyz` reads as it will enter play.

Takes:

- `object` (object): the object
- `key` (text): the setting's key, such as `speed`
- `behaviour` (text, optional): the behaviour's kind, such as `game.bob`, its id on the object, or `object` for the object's own settings; when left out, the calling script's own is looked at first

Returns `value` (json or nil): the setting's value (JSON text in compiled languages), or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the key or the behaviour's kind isn't text, or isn't 1 to 128 bytes of it.

Added in script API 145.

This form since script API 230.

## `game.set_setting(object, key, [value], [behaviour])`

Changes one of the object's settings while the game plays, as a Roblox script sets a property: a speed-boost pickup, a slow swamp, zombies that get faster each wave, a sword that swaps to a better model, a lamp that reaches further at night. `behaviour` says whose setting it is: a behaviour the object carries, by its kind or its id on the object, or `object` for the object's own, such as its `model` or its light's `range`. Left out, it is found by its key, a behaviour's before the object's own; name one when two behaviours have that key. The key may be the familiar name a setting answers to, such as `WalkSpeed`. Give it what the setting holds: a number, true or false, or text, which is a choice's word, a colour as `#rrggbb`, a vector as a list such as `[0, 1, 0]`, or the id or the name of an object, asset or material of the game. Luau also takes a `Vector3`, a `Vector2`, a list of numbers, a `Color3` and an object. Nil gives the setting back to the game's own value. Most settings may change. One that can't says so, with why or what to use in its place: some are built as the game opens, and some have their own function, such as `set_position`. The change reaches the object as the tick ends, and `setting` reads it back as set at once. It is game state: every player's copy, a save, a replay and a rollback carry it, and a restart undoes it. The object keeps its place, its speed, its joints and its rider. A tick may change 512 of the objects' own settings, 64 of them ones that make the object's body or model again, such as `model`, and any number of the behaviours'; an object keeps up to 64 changed settings at once. Changes cost a little, so make them when the game changes, not every tick. In Luau, a copy this call made with `spawn` or `spawn_xyz` takes them too and enters play with them, and a `Clone` keeps its original's; any other copy starts from the game's own values.

Takes:

- `object` (object): the object
- `key` (text): the setting's key, such as `walk_speed`, or the name it answers to, such as `WalkSpeed`
- `value` (value, optional): the new value, as the setting holds it; nil gives back the game's own
- `behaviour` (text, optional): the behaviour's kind, such as `character.move`, its id on the object, or `object` for the object's own settings; left out, a behaviour's setting by that key, else the object's own

Returns nothing.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the key or the behaviour's kind isn't text, or isn't 1 to 128 bytes of it; or the value isn't a finite number, true or false, text of at most 4,096 bytes or nil; or the object has no such setting, it is fixed while the game plays or has its own way to change, or two of its behaviours have it and none is named; or the setting doesn't take the value: it is outside its range, not one of its choices, or names nothing in the game; or this tick already changed as many as it may, or the object keeps 64 already.

Added in script API 177.

This form since script API 230.

## `game.walker_state(object)`

What a walking character was doing as the tick began, as Roblox's `Humanoid:GetState()` names it: the first of `Seated`, `Dead` (it has health and none left), `Physics` (it lies limp), `Swimming`, `Climbing`, `Jumping` (in the air and rising), `Freefall` (in the air and not rising) and `Running` (on the ground, standing still too) that holds. It works for every walking behaviour, in 3D and 2D. Nil for an object no behaviour walks. Every machine reads the same.

Takes:

- `object` (object): the object

Returns `state` (text or nil): the state's name, or nil.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`).

Added in script API 177.

## `game.overlap(mode, [object], [x], [y], [z], [qx], [qy], [qz], [qw], [sx], [sy], [sz])`

Finds objects by collider bounds, collider shape or contact. Mode 1 is an oriented box, 2 a sphere, 3 the object's exact shape, and 4 its contacts. Results are in uid order. Area questions share the batch's ray limit of 1,024 and pay for the colliders they may inspect; an exact shape question also pays for each shape it tests and may test at most 4,096: a big mesh, terrain or compound uses more of that, and a question past it stops with an error. They read the physics as this batch of scripts began.

Takes:

- `mode` (integer): 1 box, 2 sphere, 3 object shape, 4 touching
- `object` (object, optional): the object for modes 3 or 4
- `x` (number, optional): the area's middle, across
- `y` (number, optional): the area's middle, up
- `z` (number, optional): the area's middle, depth
- `qx` (number, optional): the box's rotation
- `qy` (number, optional): the box's rotation
- `qz` (number, optional): the box's rotation
- `qw` (number, optional): the box's rotation
- `sx` (number, optional): box width, or sphere radius
- `sy` (number, optional): box height
- `sz` (number, optional): box depth

Returns `objects` (objects): the objects found.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the area is invalid; or the batch's ray limit was reached; or the question would test more than 4,096 shapes.

Added in script API 73.

## `game.overlap_group(mode, [object], [x], [y], [z], [qx], [qy], [qz], [qw], [sx], [sy], [sz], [group])`

The same as `overlap`, looking as a body of a collision group: it finds only what that group bumps into, as Roblox's `OverlapParams.CollisionGroup` says. Mode 4, what touches the object, follows the object's own group. `overlap` looks as `Default` once a game has groups.

Takes:

- `mode` (integer): 1 box, 2 sphere, 3 object shape, 4 touching
- `object` (object, optional): the object for modes 3 or 4
- `x` (number, optional): the area's middle, across
- `y` (number, optional): the area's middle, up
- `z` (number, optional): the area's middle, depth
- `qx` (number, optional): the box's rotation
- `qy` (number, optional): the box's rotation
- `qz` (number, optional): the box's rotation
- `qw` (number, optional): the box's rotation
- `sx` (number, optional): box width, or sphere radius
- `sy` (number, optional): box height
- `sz` (number, optional): box depth
- `group` (text, optional): the collision group it looks as; `Default` when left out

Returns `objects` (objects): the objects found.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or the object does not exist (see `exists`); or the area is invalid; or the batch's ray limit was reached; or the question would test more than 4,096 shapes.

Added in script API 257.

## `game.cast_shape(mode, [object], [x], [y], [z], [qx], [qy], [qz], [qw], [sx], [sy], [sz], [dx], [dy], [dz], [filter])`

The first solid object a box, a ball or an object's own solid shapes meets when moved along `dx, dy, dz`, laid out as `overlap` lays out its shape: mode 1 is a box (its middle, unit rotation and full size), 2 a ball (its middle and radius in `sx`) and 3 the object's own shapes where they are, never meeting itself; 11, 12 and 13 are the same meeting only the filter's objects. The travel's length is how far it moves, up to 10,000. A shape that starts touching or inside something meets it at distance 0. In a flat game a ball is a circle, a box the rectangle of its width and height turned about z, and all z is left out. It never meets water. It answers as `cast_ray_material` does, the distance how far the shape moved before touching, and counts against the 1,024 rays of a batch. `workspace:Spherecast`, `Blockcast` and `Shapecast` use it.

Takes:

- `mode` (integer): 1 box, 2 ball, 3 object's shapes; 10 more to meet only the filter's
- `object` (object, optional): the object for mode 3
- `x` (number, optional): the shape's middle, across
- `y` (number, optional): the shape's middle, up
- `z` (number, optional): the shape's middle, depth
- `qx` (number, optional): the box's rotation
- `qy` (number, optional): the box's rotation
- `qz` (number, optional): the box's rotation
- `qw` (number, optional): the box's rotation
- `sx` (number, optional): box width, or ball radius
- `sy` (number, optional): box height
- `sz` (number, optional): box depth
- `dx` (number, optional): the direction and distance, across
- `dy` (number, optional): the direction and distance, up
- `dz` (number, optional): the direction and distance, depth
- `filter` (objects, optional): up to 32 objects the shape passes through, or the only ones it meets

Returns `object` (object or nil): the object met; `x` (number or nil): where it touched, across; `y` (number or nil): where it touched, up; `z` (number or nil): where it touched, depth; `nx` (number or nil): the way the face it met looks, across; `ny` (number or nil): the way the face it met looks, up; `nz` (number or nil): the way the face it met looks, depth; `distance` (number or nil): how far the shape moved before touching; `material` (text or nil): what it met is made of.

Stops with an error when it is called outside a hook, while the script loads; or the object does not exist (see `exists`); or the shape or travel is invalid; or the batch's ray limit was reached; or the object's shape is a mesh, terrain or more than 8 pieces.

Added in script API 130.

## `game.cast_shape_group(mode, [group], [x], [y], [z], [qx], [qy], [qz], [qw], [sx], [sy], [sz], [dx], [dy], [dz], [filter])`

The same as `cast_shape`, cast as a body of a collision group: it passes what that group passes. The group stands where the object does in `cast_shape`, and mode 3 (and 13) takes its object in `x`. `cast_shape` looks as `Default` once a game has groups.

Takes:

- `mode` (integer): 1 box, 2 ball, 3 object's shapes; 10 more to meet only the filter's
- `group` (text, optional): the collision group it looks as; `Default` when left out
- `x` (number, optional): the shape's middle, across; the object itself for mode 3
- `y` (number, optional): the shape's middle, up
- `z` (number, optional): the shape's middle, depth
- `qx` (number, optional): the box's rotation
- `qy` (number, optional): the box's rotation
- `qz` (number, optional): the box's rotation
- `qw` (number, optional): the box's rotation
- `sx` (number, optional): box width, or ball radius
- `sy` (number, optional): box height
- `sz` (number, optional): box depth
- `dx` (number, optional): the direction and distance, across
- `dy` (number, optional): the direction and distance, up
- `dz` (number, optional): the direction and distance, depth
- `filter` (objects, optional): up to 32 objects the shape passes through, or the only ones it meets

Returns `object` (object or nil): the object met; `x` (number or nil): where it touched, across; `y` (number or nil): where it touched, up; `z` (number or nil): where it touched, depth; `nx` (number or nil): the way the face it met looks, across; `ny` (number or nil): the way the face it met looks, up; `nz` (number or nil): the way the face it met looks, depth; `distance` (number or nil): how far the shape moved before touching; `material` (text or nil): what it met is made of.

Stops with an error when it is called outside a hook, while the script loads; or a name is not 1 to 32 letters, digits, spaces or signs, or has a space first or last; or there is no collision group of that name (see `add_collision_group`); or the object does not exist (see `exists`); or the shape or travel is invalid; or the batch's ray limit was reached; or the object's shape is a mesh, terrain or more than 8 pieces.

Added in script API 257.
