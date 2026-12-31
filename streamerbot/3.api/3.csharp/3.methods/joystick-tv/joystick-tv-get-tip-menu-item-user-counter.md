---
name: JoystickTvGetTipMenuItemUserCounter
title: JoystickTvGetTipMenuItemUserCounter
description: Returns the counter of a Joystick.tv tip menu item for a specific user
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: tipMenuItem
    import: joystick-tv/tip-menu-item
  - name: persisted
    type: boolean
    description: '`true` for the persisted counter, `false` for the temporary counter'
    default: true
---
