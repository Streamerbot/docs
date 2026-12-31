---
title: Tipped
description: Trigger for a Joystick.tv tip
version: 1.1.0
parameters:
  - name: Range
    import: common/range
variables:
  - name: tipAmount
    type: number
    description: Number of tokens tipped
    value: 25
  - name: tipMenuItem
    type: string
    description: Title of the tip menu item, empty for a normal tip
    value: Hydrate
  - name: isTipMenuItem
    type: boolean
    description: Is the tip for a tip menu item?
    value: True
  - name: totalTipped
    type: number
    description: Total number of tokens the user has tipped, as seen by Streamer.bot
    value: 250
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvUser
  - JoystickTvEvent
---

::note
A tip for a tip menu item triggers both this and [Tip Menu Item Tipped](/api/triggers/joystick-tv/tips/tip-menu-item-tipped)
::
