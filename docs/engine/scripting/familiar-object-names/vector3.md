---
title: "Vector3"
description: "A position, direction or size in 3D."
part: "scripting"
slug: "scripting/familiar-object-names/vector3"
order: 32
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Vector3

A position, direction or size in 3D. It is Luau's own vector, so `+`, `-`, `*`, `/` and `==` work, and so does the `vector` library. Its numbers are 32-bit, the same on every machine.

- `Vector3.new(x: number?, y: number?, z: number?)`: A vector; a missing number is 0.
- `Vector3.zero` (Vector3): (0, 0, 0).
- `Vector3.one` (Vector3): (1, 1, 1).
- `Vector3.xAxis` (Vector3): (1, 0, 0).
- `Vector3.yAxis` (Vector3): (0, 1, 0).
- `Vector3.zAxis` (Vector3): (0, 0, 1).
- `.X` (number): The x number; `x` works too. Likewise `Y` and `Z`.
- `.Magnitude` (number): The length.
- `.Unit` (Vector3): The same direction with length 1.
- `:Dot(other: Vector3)`: The dot product.
- `:Cross(other: Vector3)`: The cross product.
- `:Lerp(goal: Vector3, alpha: number)`: The point `alpha` of the way to `goal`.
- `:Angle(other: Vector3, axis: Vector3?)`: The angle between the two, in radians. Given an `axis`, it is negative when turning from this vector to `other` turns the other way about the axis, so `forward:Angle(toTarget, Vector3.yAxis)` tells left from right.
- `:FuzzyEq(other: Vector3, epsilon: number?)`: Whether each number is within `epsilon` (0.00001 if left out).
- `:Abs()`: Each number made positive.
- `:Floor()`: Each number rounded down.
- `:Ceil()`: Each number rounded up.
- `:Sign()`: Each number's sign: -1, 0 or 1.
- `:Min(other: Vector3)`: The smaller of each pair.
- `:Max(other: Vector3)`: The larger of each pair.
