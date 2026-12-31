---
name: SetKickUserVarById
title: SetKickUserVarById
description: Sets the value of a specific Kick user variable by the user's ID
version: 1.0.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: value
    description: The new value
  - name: persisted
    import: core/globals/persisted
---
