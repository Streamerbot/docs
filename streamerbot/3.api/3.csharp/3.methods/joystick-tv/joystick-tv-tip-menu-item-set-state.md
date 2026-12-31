---
name: JoystickTvTipMenuItemSetState
title: JoystickTvTipMenuItemSetState
description: Enables or disables a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: tipMenuItem
    import: joystick-tv/tip-menu-item
  - name: enabled
    type: boolean
    description: The new state
  - name: tipMenu
    description: The title or ID of the tip menu. Leave out to search every menu
---
