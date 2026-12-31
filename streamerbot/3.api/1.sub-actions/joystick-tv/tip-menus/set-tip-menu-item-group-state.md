---
title: Set Tip Menu Item Group State
description: Enable or disable every Joystick.tv tip menu item in a group
version: 1.1.0
parameters:
  - name: Group
    type: Select
    required: true
    description: The Streamer.bot group of the items
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
variables:
  - name: setTipMenuItemGroupStateResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipMenuItemGroupEnable
  - JoystickTvTipMenuItemGroupDisable
  - JoystickTvTipMenuItemGroupToggleEnable
---
