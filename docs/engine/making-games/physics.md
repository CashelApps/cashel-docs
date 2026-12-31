---
title: "Physics"
description: "This guide covers physics: pushes, joints, anchors, gravity and how hard things hit."
part: "making-games"
slug: "making-games/physics"
order: 98
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Physics

This guide covers physics: pushes, joints, anchors, gravity and how hard things hit. Read it before making anything that should fall, roll, swing or crash by itself.

Physics from scripts: use impulses for physical movement rather than moving a dynamic body as if it were scenery; an impulse at a point can also turn it. A heavier body needs a larger impulse for the same change of speed. A world's gravity (Earth's is 9.81) sets how quickly bodies fall. Put joints that hold from the start in the scene, and use scripts for joints that change during play. A joint made by a script takes effect on the next tick. Cars, seated riders, terrain and pieces in the middle of breaking are moved by the engine. A walking character (one `character.move` moves) has no body to push: `game.velocity_xyz` reads its speed and `game.set_velocity_xyz` sets it, in metres a second, as a Luau part's `AssemblyLinearVelocity` does; it keeps it in millimetres a second in its `character.vx`, `character.vy` and `character.vz` (1500 is 1.5 metres a second), and walks and falls on from there. To steer one through the air, each tick set its `x` and `z` and pass back the `y` that `velocity_xyz` read, so it keeps falling at full speed and still lands on the ground and stops at walls: `local _, vy = game.velocity_xyz(p)` then `game.set_velocity_xyz(p, 3, vy, 0)`. `game.set_position_xyz` puts one exactly there and that tick's walk and fall are lost, so moving one there each tick holds it in the air: use it to put a character somewhere at once, never to steer one. To tell a smash from a tap, read `game.touch_hit()` in `on_touch`: how fast the two things met along the line they met on, tiles a second (metres in 3D), and where, or nil for a sensor's touch or a 3D character's own walk into something. A two-metre drop meets at about 6 and a body set down at under 1, so compare it with a threshold for a crate that cracks when thrown or a glass that breaks when dropped, and scale damage from a thrown thing, a knock's volume or sparks by it, rather than guessing from velocities. A held weapon's swing touches nothing: hear it as the weapon's `hit` with `game.event_hit`. Changes are saved and replayed; in a big world the server carries changes to each player, and a joint between two things that are both one player's own (the same `player`), or between one of them and something fixed in place, answers that player at once, such as a ball tied to their crate; one tied to anything else may follow a moment later. Prove a push, joint or gravity change with playtest_game over enough ticks to see it land, then run_game_sync_test. Read the `api` guide for the generated script API and its exact types and errors. For ropes, cloth, jellies and balloons that bend, swing and tear in play, read the `soft things` guide.

In a 2D game, `game.join` and Roblox's constraints (`WeldConstraint`, `HingeConstraint`, `RopeConstraint`, `SpringConstraint` and `PrismaticConstraint`) join two bodies in the plane: a swinging sign, a drawbridge, a chain of planks, a see-saw, a cart's wheels, a lift on a slider. Give points and a slider's axis by x and y with z 0. A hinge turns about its point with no axis, counterclockwise as angles grow, and does a ball joint's job too. Its limits, motor, servo, `game.set_joint_target` and the point where a joint breaks work as they do in 3D. `game.cast_ray` and the other casts and overlaps look through a 2D game as well, as do `workspace:Raycast`, `Spherecast` (a circle) and `Blockcast` (a rectangle): use them for a ground check, a line of sight, a laser or a grappling hook.

Which things bump into which: put things in named collision groups with Roblox's PhysicsService and say which pairs pass through each other. `local PhysicsService = game:GetService("PhysicsService")`, then in `on_start` `PhysicsService:RegisterCollisionGroup("Players")`, `part.CollisionGroup = "Players"` and `PhysicsService:CollisionGroupSetCollidable("Players", "Players", false)` so teammates walk through each other. Every body starts in `Default`, a new group bumps into every group until told otherwise, and a game has at most 31 groups. Groups set apart neither block nor touch, so `Touched` stays quiet between them. A walking character passes what its own body's group passes. A ray, sweep or overlap looks as `Default` unless its params name a group: `params.CollisionGroup = "Bullets"`. Every group meets the game's terrain, near and far, and far roads and buildings made from a lot, so nothing set apart falls out of the world; the terrain itself can't be put in a group. It is 3D only for now, and saved and replayed like other physics changes. Prove it with playtest_game: walk one thing through another and check where both end up.

Launch, knock back or blow a character: a walking character takes a new speed, not a push on a body. Set part.AssemblyLinearVelocity = Vector3.new(0, 12, 0) for a jump pad (metres a second; it rises v * v / (2 * gravity), 7.3 m for 12), add to it for a knockback (read it, add, write it back), or call part:ApplyImpulse(impulse), which adds impulse / part:GetMass(). The character keeps steering and slows by its own braking afterwards. A seated character must leave its seat first (humanoid.Sit = false).

Joints that bend like a body's, and muscles: a ball joint's `joint_limits` is its twist about `joint_axis` (degrees), and `joint_swing_1` and `joint_swing_2` its lean about its own Y and Z, so a hip leans further forward than sideways; each way is held by itself, so a lean between the two can go further than either: set smaller swings for a tight corner. `joint_motor` `servo` on a hinge, slider or ball pushes it towards `joint_motor_target` (degrees, metres on a slider, a ball's turn about its own X, Y and Z) with `joint_motor_stiffness`, `joint_motor_damping` and at most `joint_motor_force`. Scripts change them with `game.set_joint_twist`, `game.set_joint_swing` and `game.set_joint_motor`, move a servo's target every tick with `game.set_joint_target`, which keeps the joint's push, and read them with `game.joint_motor`. A door closer: a hinge with a servo, target 0, stiffness 40, damping 12. A desk lamp arm: two balls with swings of -60 to 60 and servos whose targets a script sets to where the player leaves the arm, so it stays put.

Machines that turn, lift and slide (a barrier, a turntable, a lift, a crane, a digger's arm): put the joint on the part that moves, with `joint_to` naming what it is fixed to. `joint_motor` `servo` with a `joint_motor_speed` goes to its target at that speed (degrees a second, metres a second on a slider) and holds it there; `motor` runs at that speed for ever, and brakes at 0. Set `joint_motor_model` to `acceleration`, so the usual stiffness and damping hold a light bar and a loaded arm alike and a stopped `motor` doesn't sink under its load, and set `joint_motor_force` for the load: on a hinge 20 times the kilograms it carries times how far out they are in metres, on a slider 20 times the kilograms. The rules drive it through a declared `joint` state on the same part, with the number fields it needs: a script, an input or an AI writes `target` and `speed`, and `at` (degrees or metres) and `load` (0 to 1, 1 when it is stalled) show where it is and how hard it pushes. A declared `target` or `speed` is what the machine follows every tick, so write it there rather than with `game.set_joint_target`. The part turns or slides against its `joint_axis` for a positive number, so a bar lying along -Z lifts with `joint_axis` (-1, 0, 0), and a lift rises with (0, -1, 0). Give a long move a speed: a servo with none jumps as fast as its force lets it. `game.set_joint_motor` changes how strong a machine is while it moves, but a number left out goes back to a muscle's 100, 5 or 200, so read them with `game.joint_motor` first and pass all three. A boom carrying a load it can only just hold runs past where it was told to stop on the way down, so give it more force or a lower speed.

Inside the physics step: a rule's `on_before_step(dt)` runs every tick just before the physics step and `on_after_step(dt)` just after it, before touches are heard; an object script's `on_before_step(bodies, dt)` and `on_after_step(bodies, dt)` run once for the script with every object using it in `bodies`, so one bulk call reaches them all. Use them for forces the step needs every tick: a vehicle's own tyre grip (read `game.velocities` and push every wheel with `game.push_many` before the step), a rope or tow bar between two bodies (read where they are in `on_after_step` and push them back together), or a ragdoll kept upright (`game.spins` and `game.set_spins`). `game.resting_on(bodies)` says what each rests on after the step: an object's handle, -1 for the ground or -2 for nothing, so a wheel in the air grips nothing. A joint's drive, target or on/off set in `on_before_step` lands in this tick's step. These hooks may only read, push and spin bodies, set speeds, set joints' drives and switches, set values and send events; making, moving or removing objects is refused there, so do it in `on_tick`. Their work counts against the script's budget for the tick; when it runs out the step still goes on and the game's report says so. A game without them pays nothing. Prove one with playtest_game, then run_game_sync_test, as rollbacks and online play replay them.

```luau
-- scripts/jump_pad.luau
local Players = game:GetService("Players")
local pad = script.Parent
local bumper = workspace.Bumper
pad.Touched:Connect(function(other)
    if Players:GetPlayerFromCharacter(other) then
        other.AssemblyLinearVelocity = Vector3.new(0, 12, 0)
    end
end)
bumper.Touched:Connect(function(other)
    if Players:GetPlayerFromCharacter(other) then
        other.AssemblyLinearVelocity += bumper.CFrame.LookVector * 6
    end
end)
```

## Pushing and joining bodies

The functions that push, anchor and join bodies and set the world's gravity, and the classes only they give.

- `SoftPoints`: points: Vec3[], speeds: Vec3[]
- `PhysicalProperties`: density: f64, friction: f64, elasticity: f64
- `GravityTowards`: x: f64, y: f64, z: f64, surface: f64
- `Joint`: kind: string, a: u32, b: u32, enabled: bool, current: f64
- `JointSettings`: lower: f64, upper: f64, length: f64, stiffness: f64, damping: f64
- `JointPoints`: x: f64, y: f64, z: f64, axis_x: f64, axis_y: f64, axis_z: f64, other_x: f64, other_y: f64, other_z: f64
- `JointMotor`: stiffness: f64, damping: f64, force: f64, a: f64, b: f64, c: f64, lower_1: f64, upper_1: f64, lower_2: f64, upper_2: f64
- `CollisionGroups`: names: string[], masks: f64[]

Each is `game.` and its name, called the same way in Luau unless Luau's call follows it.

- `push(object: u32, x: f64, y: f64, z: f64): void`
- `push_at(object: u32, x: f64, y: f64, z: f64, at_x: f64, at_y: f64, at_z: f64): void`
- `push_spin(object: u32, x: f64, y: f64, z: f64): void`
- `drag(object: u32, x: f64, y: f64, z: f64, stiffness: f64 = NaN, strength: f64 = NaN, at_x: f64 = NaN, at_y: f64 = NaN, at_z: f64 = NaN): void`
- `let_go(object: u32): void`
- `make_soft(object: u32, kind: string, settings: string | null = null, holders: u32[] | null = null, points: f64[] | null = null, links: f64[] | null = null, faces: f64[] | null = null): void`
- `make_solid(object: u32): void`
- `soft_points(object: u32): SoftPoints`
- `push_soft(object: u32, point: i32, x: f64, y: f64, z: f64): void`
- `push_soft_near(object: u32, x: f64, y: f64, z: f64, reach: f64, push_x: f64, push_y: f64, push_z: f64): void`
- `hold_soft_point(object: u32, point: i32, holder: u32 = NONE): void`
- `let_go_soft_point(object: u32, point: i32): void`
- `cut_soft(object: u32, x1: f64, y1: f64, z1: f64, x2: f64, y2: f64, z2: f64, reach: f64 = NaN): void`
- `soft_stretch(object: u32): f64`
- `spin(object: u32): Vec3`
- `set_spin(object: u32, x: f64, y: f64, z: f64): void`
- `mass(object: u32): f64`
- `load_on(object: u32): f64`
- `anchored(object: u32): bool`
- `set_anchored(object: f64, anchored: bool): void`
- `collides(object: u32): bool`
- `set_collides(object: f64, collides: bool): void`
- `add_collision_group(name: string): void`
- `remove_collision_group(name: string): void`
- `rename_collision_group(from: string, to: string): void`
- `set_groups_collide(a: string, b: string, collide: bool): void`
- `groups_collide(a: string, b: string): bool`
- `collision_groups(): CollisionGroups`
- `collision_group(object: u32): string`
- `set_collision_group(object: f64, group: string): void`
- `physical_properties(object: u32): PhysicalProperties | null`
- `set_physical_properties(object: f64, density: f64 = NaN, friction: f64 = NaN, elasticity: f64 = NaN): void`
- `massless(object: u32): bool`
- `set_massless(object: f64, massless: bool): void`
- `gravity(): Vec3`
- `gravity_at(x: f64, y: f64, z: f64): Vec3`
- `gravity_towards(): GravityTowards | null`
- `set_gravity_towards(x: f64, y: f64, z: f64, strength: f64, surface: f64 = NaN): void`
- `set_gravity(x: f64, y: f64, z: f64): void`
- `join(kind: string, a: f64, b: f64, x: f64 = NaN, y: f64 = NaN, z: f64 = NaN, axis_x: f64 = NaN, axis_y: f64 = NaN, axis_z: f64 = NaN, other_x: f64 = NaN, other_y: f64 = NaN, other_z: f64 = NaN): f64`
- `unjoin(id: f64): void`
- `joints(object: u32): f64[]`
- `joint(id: f64): Joint | null`
- `joint_settings(id: f64): JointSettings | null`
- `joint_points(id: f64): JointPoints | null`
- `set_joint_enabled(id: f64, enabled: bool): void`
- `set_joint_limits(id: f64, lower: f64 = NaN, upper: f64 = NaN): void`
- `set_joint_length(id: f64, length: f64): void`
- `set_joint_spring(id: f64, stiffness: f64, damping: f64): void`
- `set_joint_twist(id: f64, lower: f64 = NaN, upper: f64 = NaN): void`
- `set_joint_swing(id: f64, way: f64, lower: f64 = NaN, upper: f64 = NaN): void`
- `set_joint_motor(id: f64, stiffness: f64 = NaN, damping: f64 = NaN, force: f64 = NaN): void`
- `set_joint_target(id: f64, a: f64, b: f64 = NaN, c: f64 = NaN): void`
- `joint_motor(id: f64): JointMotor | null`
