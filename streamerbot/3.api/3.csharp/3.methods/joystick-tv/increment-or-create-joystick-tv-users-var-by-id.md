---
name: IncrementOrCreateJoystickTvUsersVarById
title: IncrementOrCreateJoystickTvUsersVarById
description: |
  Increments the values of a Joystick.tv user variable for a list of user IDs.
  Will create the variable if it does not exist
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
