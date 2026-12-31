---
title: Remove Moderator
description: Remove a Joystick.tv user from your moderators
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
variables:
  - name: removeModeratorResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvRemoveModerator
---
