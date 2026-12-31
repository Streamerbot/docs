---
name: SetJoystickTvUserVarById
title: SetJoystickTvUserVarById
description: Sets the value of a specific Joystick.tv user variable by the user's ID
version: 1.1.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: value
    description: The value to store
  - name: persisted
    import: core/globals/persisted
---
