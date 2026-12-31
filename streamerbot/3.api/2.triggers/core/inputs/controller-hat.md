---
title: Controller Hat
description: Trigger for a hat (D-pad) on a game controller or joystick
version: 1.1.0
parameters:
  - name: Controller
    type: Select
    required: true
    description: Select the controller to listen to
  - name: Hat
    type: Select
    required: true
    description: Select the hat to listen to
  - name: Direction
    type: Select
    required: true
    description: The direction to listen for. Select `Any` for every direction, or `Center` for when the hat is released
variables:
  - name: controller.id
    type: string
    description: Unique identifier of the controller
  - name: controller.playerIndex
    type: number
    description: Player index of the controller
    value: 0
  - name: controller.deviceName
    type: string
    description: Name of the controller
    value: Xbox Wireless Controller
  - name: controller.type
    type: string
    description: Type of the controller
  - name: controller.isRawJoystick
    type: bool
    description: Whether the device is read as a raw joystick instead of a gamepad
    value: False
  - name: hat.index
    type: number
    description: Index of the hat
    value: 0
  - name: hat.value
    type: number
    description: Position of the hat, see the table below
    value: 1
---

## Hat Values

| Value | Position |
| ----- | -------- |
| `0` | Center |
| `1` | Up |
| `2` | Right |
| `3` | Up + Right |
| `4` | Down |
| `6` | Down + Right |
| `8` | Left |
| `9` | Up + Left |
| `12` | Down + Left |
