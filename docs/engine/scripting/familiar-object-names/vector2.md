---
title: "Vector2"
description: "A pair of numbers, such as a texture coordinate."
part: "scripting"
slug: "scripting/familiar-object-names/vector2"
order: 96
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Vector2

A pair of numbers, such as a texture coordinate. `+`, `-`, `*`, `/` and `==` work. `typeof` gives `"Vector2"`.

- `Vector2.new(x: number?, y: number?)`: A pair; a missing number is 0.
- `Vector2.zero` (Vector2): (0, 0).
- `Vector2.one` (Vector2): (1, 1).
- `Vector2.xAxis` (Vector2): (1, 0).
- `Vector2.yAxis` (Vector2): (0, 1).
- `.X` (number): The first number.
- `.Y` (number): The second number.
- `.Magnitude` (number): The length.
- `.Unit` (Vector2): The same direction, one long.
- `:Dot(other: Vector2)`: The dot product.
- `:Cross(other: Vector2)`: The cross product's one number: `X * other.Y - Y * other.X`.
- `:Lerp(goal: Vector2, alpha: number)`: The pair `alpha` of the way to `goal`.
