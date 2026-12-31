---
title: Set Tip Menu Item Amount
description: Change the price of a Joystick.tv tip menu item
version: 1.1.0
parameters:
  - name: Tip Menu
    type: Select
    description: Title or id of the tip menu. Supports `%variables%`. Leave empty to search every menu
  - name: Item
    type: Select
    required: true
    description: Title or id of the tip menu item. Supports `%variables%`
  - name: Amount
    type: Text
    required: true
    description: Amount of tokens, at least `1`. Supports `%variables%`
variables:
  - name: setTipMenuItemAmountResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvTipMenuItemSetAmount
---
