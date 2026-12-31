---
title: Reset Tip Goal
description: Reset the progress of a Joystick.tv tip goal
version: 1.1.0
parameters:
  - name: Tip Goal
    type: Select
    required: true
    description: Title or id of the tip goal. Supports `%variables%`
variables:
  - name: resetTipGoalResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipGoalReset
---
