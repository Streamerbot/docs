---
title: Unmute User
description: Unmute a Joystick.tv user
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
variables:
  - name: unmuteResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvUnmuteUser
---

::note
Requires the Joystick.tv gateway to be connected
::
