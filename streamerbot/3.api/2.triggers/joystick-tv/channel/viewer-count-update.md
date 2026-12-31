---
title: Viewer Count Update
description: Trigger for when your Joystick.tv viewer count changes
version: 1.1.0
parameters:
  - name: Range
    import: common/range
variables:
  - name: viewerCount
    type: number
    description: Current number of viewers
    value: 69
  - name: viewerCountPrevious
    type: number
    description: Number of viewers before the update
    value: 65
  - name: viewerCountChange
    type: number
    description: The difference between the two
    value: 4
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvEvent
---
