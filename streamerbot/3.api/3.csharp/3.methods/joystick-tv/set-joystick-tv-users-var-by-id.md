---
name: SetJoystickTvUsersVarById
title: SetJoystickTvUsersVarById
description: Sets the value of a Joystick.tv user variable for a list of user IDs
version: 1.1.0
parameters:
  - name: userIds
    description: List of user IDs
  - name: varName
    import: core/globals/name
  - name: value
    description: The value to store
  - name: persisted
    import: core/globals/persisted
---
