---
name: UnsetKickUserVarById
title: UnsetKickUserVarById
description: Permanently deletes the value of a specific Kick user variable by the user's ID
version: 1.0.0
parameters:
  - name: userId
    import: core/users/id
  - name: varName
    import: core/globals/name
  - name: persisted
    import: core/globals/persisted
---