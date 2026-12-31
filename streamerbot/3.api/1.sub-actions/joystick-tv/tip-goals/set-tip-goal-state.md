---
title: Set Tip Goal State
description: Enable or disable a Joystick.tv tip goal
version: 1.1.0
parameters:
  - name: Tip Goal
    type: Select
    required: true
    description: Title or id of the tip goal. Supports `%variables%`
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
variables:
  - name: setTipGoalStateResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipGoalSetState
---
