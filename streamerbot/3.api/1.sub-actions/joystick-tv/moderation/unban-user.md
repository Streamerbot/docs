---
title: Unban User
description: Unban a Joystick.tv user
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
variables:
  - name: unbanResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvUnbanUser
---
