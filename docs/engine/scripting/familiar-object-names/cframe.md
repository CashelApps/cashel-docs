---
title: "CFrame"
description: "A position with a rotation."
part: "scripting"
slug: "scripting/familiar-object-names/cframe"
order: 33
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CFrame

A position with a rotation. `a * b` puts `b` in `a`'s space, `cf * v` moves a point, and `cf + v` and `cf - v` move the position.

- `CFrame.new(...any)`: From nothing, a position, a position and a point to face, 3 numbers, 7 numbers (a position and a quaternion) or 12 numbers.
- `CFrame.lookAt(at: Vector3, target: Vector3, up: Vector3?)`: At `at`, facing `target`.
- `CFrame.Angles(rx: number, ry: number, rz: number)`: A rotation in radians about X, then Y, then Z. `fromEulerAnglesXYZ` is the same.
- `CFrame.fromEulerAnglesYXZ(rx: number, ry: number, rz: number)`: A rotation about Y, then X, then Z. `fromOrientation` is the same.
- `CFrame.fromAxisAngle(axis: Vector3, angle: number)`: A rotation of `angle` radians about `axis`.
- `CFrame.fromMatrix(pos: Vector3, right: Vector3, up: Vector3, back: Vector3?)`: From a position and the rotation's columns.
- `CFrame.identity` (CFrame): No move and no rotation.
- `.Position` (Vector3): The position; `p` works too.
- `.X` (number): The position's x. Likewise `Y` and `Z`.
- `.LookVector` (Vector3): The way it faces. Also `RightVector`, `UpVector`, `XVector`, `YVector` and `ZVector`.
- `.Rotation` (CFrame): The rotation alone, at the origin.
- `:Inverse()`: The opposite move.
- `:ToWorldSpace(other: CFrame)`: `self * other`. `ToObjectSpace` is the reverse.
- `:PointToWorldSpace(v: Vector3)`: A point in this space moved to the world's. `PointToObjectSpace` is the reverse.
- `:VectorToWorldSpace(v: Vector3)`: A direction turned into the world's. `VectorToObjectSpace` is the reverse.
- `:GetComponents()`: The 12 numbers. `components` is the same.
- `:ToEulerAnglesXYZ()`: The angles `Angles` would take. `ToEulerAnglesYXZ` and `ToOrientation` give `fromEulerAnglesYXZ`'s.
- `:ToAxisAngle()`: The rotation as an axis and an angle.
- `:Lerp(goal: CFrame, alpha: number)`: The move `alpha` of the way to `goal`, turning smoothly.
