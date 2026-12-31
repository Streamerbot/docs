---
title: Subathon Extended
description: Trigger for when a Joystick.tv subathon is extended
version: 1.1.0
variables:
  - name: subathonExpiresAt
    type: string
    description: When the subathon ends, as sent by Joystick.tv
  - name: subathonExpiresAtDate
    type: DateTime
    description: When the subathon ends, in your local time
    value: 12/31/2026 2:00:00 AM
commonVariables:
  - JoystickTvBroadcaster
  - JoystickTvEvent
---
