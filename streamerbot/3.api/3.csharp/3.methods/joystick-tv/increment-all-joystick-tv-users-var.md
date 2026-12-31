---
name: IncrementAllJoystickTvUsersVar
title: IncrementAllJoystickTvUsersVar
description: Increments the values of a Joystick.tv user variable for all users who have it
version: 1.1.0
parameters:
  - name: varName
    import: core/globals/name
  - name: value
    description: The amount to increment by
  - name: persisted
    import: core/globals/persisted
---
