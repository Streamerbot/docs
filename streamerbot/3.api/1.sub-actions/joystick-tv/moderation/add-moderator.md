---
title: Add Moderator
description: Make a Joystick.tv user a moderator
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
variables:
  - name: addModeratorResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvAddModerator
---
