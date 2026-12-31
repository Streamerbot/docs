---
name: JoystickTvTipMenuItemSetAmount
title: JoystickTvTipMenuItemSetAmount
description: Sets the price of a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: tipMenuItem
    import: joystick-tv/tip-menu-item
  - name: amount
    type: number
    description: Price in tokens, at least `1`
  - name: tipMenu
    description: The title or ID of the tip menu. Leave out to search every menu
---
