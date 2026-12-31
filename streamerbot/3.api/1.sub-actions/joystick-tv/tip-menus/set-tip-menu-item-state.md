---
title: Set Tip Menu Item State
description: Enable or disable a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: Tip Menu
    type: Select
    description: Title or id of the tip menu. Supports `%variables%`. Leave empty to search every menu
  - name: Item
    type: Select
    required: true
    description: Title or id of the tip menu item. Supports `%variables%`
  - name: State
    type: Select
    required: true
    default: Enabled
    description: |
      State
      Options: `Enabled`, `Disabled`, `Toggle`
variables:
  - name: setTipMenuItemStateResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipMenuItemSetState
---
