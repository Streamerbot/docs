---
title: Follower Count Update
description: Trigger for when your Joystick.tv follower count changes
version: 1.1.0
parameters:
  - name: Range
    import: common/range
variables:
  - name: followerCount
    type: number
    description: Current number of followers
    value: 69
  - name: followerCountPrevious
    type: number
    description: Number of followers before the update
    value: 65
  - name: followerCountChange
    type: number
    description: The difference between the two
    value: 4
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvEvent
---
