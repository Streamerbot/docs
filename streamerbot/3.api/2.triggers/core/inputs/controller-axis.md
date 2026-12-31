---
title: Controller Axis
description: Trigger for a stick, trigger or other axis on a game controller or joystick
version: 1.1.0
parameters:
  - name: Controller
    type: Select
    required: true
    description: Select the controller to listen to
  - name: Axis
    type: Select
    required: true
    description: Select the axis to listen to
  - name: Direction
    type: Select
    required: true
    description: |
      The direction the axis has to move in
      Options: `Negative`, `Positive`, `Any`
  - name: Threshold
    type: Number
    required: true
    default: 16384
    description: How far the axis has to move, from `1000` to `32767`. The default is about 50%
  - name: Activation Mode
    type: Select
    required: true
    description: When to trigger
    options:
      - value: Threshold Crossed
        description: Once, when the axis moves past the threshold
      - value: Continuous While Active
        description: On every change while the axis is past the threshold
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
  - name: axis.index
    type: number
    description: Index of the axis
    value: 0
  - name: axis.name
    type: string
    description: Name of the axis
  - name: axis.isTrigger
    type: bool
    description: Whether the axis is a trigger
    value: False
  - name: axis.rawValue
    type: number
    description: Raw value of the axis
    value: 24000
  - name: axis.percent
    type: number
    description: Value of the axis as a percentage
    value: 73
  - name: axis.direction
    type: string
    description: Direction of the axis
    value: Positive
---

::warning
`Continuous While Active` can run your action many times per second
::

::note
Turn on `Controller Handling` on the **Inputs** page of Streamer.bot to use this trigger
::
