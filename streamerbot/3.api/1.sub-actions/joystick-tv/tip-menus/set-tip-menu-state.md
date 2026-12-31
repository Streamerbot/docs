---
title: Set Tip Menu State
description: Enable or disable a Joystick.tv tip menu
version: 1.1.0
parameters:
  - name: Tip Menu
    type: Select
    required: true
    description: Title or id of the tip menu. Supports `%variables%`
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
variables:
  - name: setTipMenuStateResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipMenuSetState
---
