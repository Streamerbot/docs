---
title: Reset Tip Menu Item User Counters
description: Reset all user counters of a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: Tip Menu
    type: Select
    description: Title or id of the tip menu. Supports `%variables%`. Leave empty to search every menu
  - name: Item
    type: Select
    required: true
    description: Title or id of the tip menu item. Supports `%variables%`
variables:
  - name: resetTipMenuItemUserCountersResult
    type: bool
    description: Whether the counters were reset
    value: True
csharpMethods:
  - JoystickTvResetTipMenuItemUserCounters
---
