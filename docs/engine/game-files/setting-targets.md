---
title: "Setting targets"
description: "The set_setting edit changes one value in a game, and its on field says where that value lives."
part: "game-files"
slug: "game-files/setting-targets"
order: 117
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Setting targets

The set_setting edit changes one value in a game, and its on field says where that value lives. It can point at an object's setting, a setting of an attached behaviour or a shared-state field's starting value, for one object or for many. This page lists each kind of target and its fields.

`set_setting` and `set_axis` name what they change with `on`.

## `on: object`

An object setting from the catalogue, such as `position`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key` | `Key` | yes | The setting. |
| `object` | `ObjectId` | yes | The object. |

## `on: behaviour`

A setting of one attached behaviour.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `behaviour` | `BehaviourId` | yes | The attached behaviour. |
| `key` | `Key` | yes | The setting. |
| `object` | `ObjectId` | yes | The object. |

## `on: state`

The starting value of a shared-state field the object carries.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `component` | `Key` | yes | The component. |
| `field` | `Key` | yes | The field. |
| `object` | `ObjectId` | yes | The object. |

## `on: objects`

An object setting from the catalogue on every object `objects` picks.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key` | `Key` | yes | The setting. |
| `objects` | `Selection` | yes | The objects. |

## `on: behaviours`

A setting of every behaviour of one kind attached to the objects `objects` picks. Picked objects without one are left alone; at least one must have it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key` | `Key` | yes | The setting. |
| `kind` | `BehaviourKind` | yes | Which behaviour, such as `character.move`. |
| `objects` | `Selection` | yes | The objects. |

## `on: states`

The starting value of a shared-state field on every object `objects` picks that carries its component. Picked objects without it are left alone; at least one must carry it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `component` | `Key` | yes | The component. |
| `field` | `Key` | yes | The field. |
| `objects` | `Selection` | yes | The objects. |
