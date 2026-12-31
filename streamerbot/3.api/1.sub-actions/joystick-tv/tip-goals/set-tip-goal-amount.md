---
title: Set Tip Goal Amount
description: Change how many tokens a Joystick.tv tip goal needs
version: 1.1.0
parameters:
  - name: Tip Goal
    type: Select
    required: true
    description: Title or id of the tip goal. Supports `%variables%`
  - name: Amount
    type: Text
    required: true
    description: Amount of tokens, at least `1`. Supports `%variables%`
variables:
  - name: setTipGoalAmountResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipGoalSetAmount
---
