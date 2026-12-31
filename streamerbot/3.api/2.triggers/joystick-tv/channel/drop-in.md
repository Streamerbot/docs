---
title: Drop-in
description: Trigger for when another streamer drops in on your Joystick.tv stream with their viewers
version: 1.1.0
parameters:
  - name: Range
    import: common/range
variables:
  - name: numberOfViewers
    type: number
    description: Number of viewers that came along
    value: 25
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvUser
  - JoystickTvEvent
---
