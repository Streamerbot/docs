---
title: Controller Button
description: Trigger for a button on a game controller or joystick
version: 1.1.0
parameters:
  - name: Controller
    type: Select
    required: true
    description: Select the controller to listen to
  - name: Button
    type: Select
    required: true
    description: Select the button to listen to
  - name: Activation Mode
    type: Select
    required: true
    default: Pressed
    description: When to trigger
    options:
      - value: Pressed
        description: When the button is pressed
      - value: Released
        description: When the button is released
      - value: Hold
        description: Currently the same as `Pressed`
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
  - name: button.index
    type: number
    description: Index of the button
    value: 0
  - name: button.name
    type: string
    description: Name of the button
  - name: button.state
    type: number
    description: '`1` when the button is pressed, `0` when it is released'
    value: 1
---

::note
Turn on `Controller Handling` on the **Inputs** page of Streamer.bot to use this trigger
::

::tip
Buttons of your controller not recognized, or named wrong? Download the community `gamecontrollerdb.txt` from [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB){target=\_blank}, and select it as the `GameControllerDB File` on the **Inputs** page. Most controllers don't need this
::
