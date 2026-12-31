---
name: IncrementJoystickTvUsersVarById
title: IncrementJoystickTvUsersVarById
description: |
  Increments the values of a Joystick.tv user variable for a list of user IDs.
  Will only increment if the variable exists
version: 1.1.0
parameters:
  - name: userIds
    description: List of user IDs
  - name: varName
    import: core/globals/name
  - name: value
    description: The amount to increment by
  - name: persisted
    import: core/globals/persisted
---
