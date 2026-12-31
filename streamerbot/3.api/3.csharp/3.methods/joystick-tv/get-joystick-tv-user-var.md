---
name: GetJoystickTvUserVar
title: GetJoystickTvUserVar
description: Gets the value of a specific Joystick.tv user variable by the user's login name
version: 1.1.0
parameters:
  - name: userName
    import: core/users/username
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
---
