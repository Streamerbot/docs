---
title: Subscriber Count Update
description: Trigger for when your Joystick.tv subscriber count changes
version: 1.1.0
parameters:
  - name: Range
    import: common/range
variables:
  - name: subscriberCount
    type: number
    description: Current number of subscribers
    value: 69
  - name: subscriberCountPrevious
    type: number
    description: Number of subscribers before the update
    value: 65
  - name: subscriberCountChange
    type: number
    description: The difference between the two
    value: 4
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvEvent
---
