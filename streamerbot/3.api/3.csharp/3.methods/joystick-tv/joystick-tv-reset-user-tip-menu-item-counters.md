---
name: JoystickTvResetUserTipMenuItemCounters
title: JoystickTvResetUserTipMenuItemCounters
description: Resets the counters of all Joystick.tv tip menu items for a specific user
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: persisted
    type: boolean
    description: '`true` for the persisted counter, `false` for the temporary counter'
---
