---
name: JoystickTvGetTipMenuItemCounter
title: JoystickTvGetTipMenuItemCounter
description: Returns the counter of a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: tipMenuItem
    import: joystick-tv/tip-menu-item
  - name: persisted
    type: boolean
    description: '`true` for the persisted counter, `false` for the temporary counter'
    default: true
---
