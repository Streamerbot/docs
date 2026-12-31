---
name: SetKickUserVar
title: SetKickUserVar
description: Sets the value of a specific Kick user variable by the user's name
version: 1.0.0
parameters:
  - name: userName
    import: core/users/username
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
---